# lab-01: Lineage-Key Content Hashes and the Reproducibility Check, in Stdlib Python

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 02 of this module.

## Objective

Internalise chapter 02's three load-bearing claims — the **nine-key lineage set** on every result row, the **content-hash-not-version-tag** rule with canonicalisation, and the **`reproducibility_check`** as the schema's headline SLI — by building a tiny plane-side hashing facade and reproducibility check against a canned run store in stdlib Python. You will:

- Implement the **canonicalisation + SHA-256 facade** for the four hashable artefacts chapter 02 names (`prompt`, `decoding_config`, `rubric`, `eval_set`) and watch two human-equivalent inputs land on the same hash while two human-different inputs do not.
- Build a tiny `eval_runs` + `eval_results` JSONL store with **every lineage key populated** on every row, and watch a row whose `prompt_hash` is `null` get rejected at write time by the chapter 02 invariant "every column is populated on every result row."
- Watch chapter 02's three failure modes from the opening motivation fire as diffs: **silent vendor alias roll** (the stored `model_snapshot` no longer matches the vendor's current snapshot), **comment-only prompt edit** (the content hash does *not* move; the schema correctly recognises the edit as a no-op), **rebased-branch rollback** (the content hash equals an earlier run's — reproducibility is preserved).
- Ship the **`reproducibility_check`** as a function the plane runs on a scheduled sample; watch it alert on a **schema regression** (a lineage column silently dropped) and on a **vendor drift** (a snapshot alias moved).

At the end you will *see* chapter 02's claim "**missing a key silently degrades the reproducibility check; every column is required**" as a code path you watched trip for a specific reason.

This lab deliberately does **not** duplicate exercise-01:

- Exercise-01 materialises the chapter-02 schema in a real Postgres hot store plus a DuckDB / ClickHouse / BigQuery warm tier, back-fills from your mod-102 trace store and mod-107 scored-row store, wires OpenLineage emission, and ships the reproducibility check as part of a production platform.
- This lab runs on stdlib Python against a **canned JSONL store** of six synthetic `eval_runs`, a **tiny hashing facade** (SHA-256 only), and a **scripted** reproducibility check. No Postgres, no columnar warehouse, no OpenLineage, no back-fill, no SDKs, no API keys.

## Prerequisites

- Chapter 02 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 02's nine lineage keys, the two rules (every hash is a content hash; every column is populated on every result row), and the four canonicalisation targets (prompt, decoding config, rubric, eval set) fresh in mind.

## Layout you will build

```
mod-110-lab-01/
  canonicalisation.py     # canonicalise(prompt | decoding | rubric | eval_set)
  hashing.py              # sha256_hex + the small facade over canonicalisation
  schema.py               # dataclasses for EvalRun and EvalResultRow + REQUIRED_LINEAGE
  store.py                # JSONL-backed eval_runs / eval_results with "every column required" invariant
  seed_runs.py            # writes six canned runs (one rollback, one vendor drift, one schema regression)
  reproducibility.py      # the chapter 02 reproducibility_check
  main.py                 # ties it all together end-to-end
  store/                  # output directory
    eval_runs.jsonl
    eval_results.jsonl
    vendor_snapshot_registry.jsonl
    reproducibility_report.json
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-110-lab-01/store && cd mod-110-lab-01
```

Also create `.gitignore`:

```gitignore
store/
```

The store is runtime-only; every run rebuilds it.

### Step 2 — Canonicalisation (`canonicalisation.py`)

Chapter 02 names four canonicalisation targets: prompt template, decoding config, rubric spec, eval set. The canonicalisation contract: two inputs a human would call equivalent produce the same bytes; two that a human would call different do not. Comment-only edits and whitespace-only edits are **invisible to the hash by design**.

```python
# canonicalisation.py
"""Canonicalisation per chapter 02.

Every hashable artefact becomes canonical bytes a human would call "the same
content, formatted differently." The sha256 lives in hashing.py; this module
does only the normalisation."""

from __future__ import annotations

import json
import re
from typing import Any


# ----- Prompt template -------------------------------------------------------
# Chapter 02: normalise line endings; strip trailing whitespace on each line;
# strip a leading/trailing blank line; JSON-encode {template, variables} with
# sorted keys. Comment lines (starting with "#") stripped — the "comment-only
# edit does not bump the hash" invariant.

_COMMENT_RE = re.compile(r"^\s*#.*$", re.MULTILINE)


def canonicalise_prompt(template: str, variables: list[str]) -> bytes:
    body = template.replace("\r\n", "\n").replace("\r", "\n")
    body = _COMMENT_RE.sub("", body)                    # strip comments
    body = "\n".join(line.rstrip() for line in body.split("\n"))
    body = body.strip("\n")                             # leading/trailing blank lines
    payload = {"template": body, "variables": sorted(variables)}
    return json.dumps(payload, sort_keys=True, ensure_ascii=False, separators=(",", ":")).encode("utf-8")


# ----- Decoding config -------------------------------------------------------
# Chapter 02: JSON-encode the sorted {temperature, top_p, top_k, max_tokens,
# stop, response_format, ...} object.

def canonicalise_decoding_config(cfg: dict[str, Any]) -> bytes:
    # Numeric normalisation: 0 == 0.0 at JSON level; force floats for the
    # numeric knobs so the same value typed int vs float produces one hash.
    normalised: dict[str, Any] = {}
    for k, v in cfg.items():
        if k in ("temperature", "top_p") and v is not None:
            normalised[k] = float(v)
        elif k == "stop" and v is not None:
            normalised[k] = sorted(v) if isinstance(v, list) else v
        else:
            normalised[k] = v
    return json.dumps(normalised, sort_keys=True, ensure_ascii=False, separators=(",", ":")).encode("utf-8")


# ----- Rubric spec -----------------------------------------------------------
# Chapter 02: JSON-encode the sorted {criteria, rating_scale,
# judge_prompt_template, tie_break_rule}. The judge prompt inside the spec is
# itself canonicalised as a prompt (comment-strip + whitespace-normalise).

def canonicalise_rubric(spec: dict[str, Any]) -> bytes:
    inner_judge_prompt = spec.get("judge_prompt_template", "")
    inner_prompt_canon = canonicalise_prompt(inner_judge_prompt, []).decode("utf-8")
    payload = {
        "criteria":              sorted(spec.get("criteria", [])),
        "rating_scale":          spec.get("rating_scale"),
        "judge_prompt_template": inner_prompt_canon,   # pre-canonicalised JSON string
        "tie_break_rule":        spec.get("tie_break_rule"),
    }
    return json.dumps(payload, sort_keys=True, ensure_ascii=False, separators=(",", ":")).encode("utf-8")


# ----- Eval set --------------------------------------------------------------
# Chapter 02/03: JSON-encode the sorted list of {case_id, case_hash} pairs.

def canonicalise_eval_set(cases: list[dict[str, str]]) -> bytes:
    rows = sorted(
        [{"case_id": c["case_id"], "case_hash": c["case_hash"]} for c in cases],
        key=lambda x: x["case_id"],
    )
    return json.dumps(rows, ensure_ascii=False, separators=(",", ":")).encode("utf-8")
```

### Step 3 — The hashing facade (`hashing.py`)

```python
# hashing.py
"""SHA-256 facade over the canonicalisation functions.

Two inputs that canonicalise to the same bytes produce the same hash — the
chapter 02 property that makes rollbacks and comment-only edits behave."""

from __future__ import annotations

import hashlib
from typing import Any

from canonicalisation import (
    canonicalise_decoding_config,
    canonicalise_eval_set,
    canonicalise_prompt,
    canonicalise_rubric,
)


def _hex(b: bytes) -> str:
    return "sha256:" + hashlib.sha256(b).hexdigest()


def prompt_hash(template: str, variables: list[str]) -> str:
    return _hex(canonicalise_prompt(template, variables))


def decoding_config_hash(cfg: dict[str, Any]) -> str:
    return _hex(canonicalise_decoding_config(cfg))


def rubric_hash(spec: dict[str, Any]) -> str:
    return _hex(canonicalise_rubric(spec))


def eval_set_hash(cases: list[dict[str, str]]) -> str:
    return _hex(canonicalise_eval_set(cases))
```

### Step 4 — The schema (`schema.py`)

Chapter 02's nine lineage keys, plus a `REQUIRED_LINEAGE` tuple the store enforces at write time. A `null` on `seed` is legal (non-deterministic sampling); a `null` on any other key is a schema violation.

```python
# schema.py
"""EvalRun and EvalResultRow matching chapter 02's shape.

Every lineage column is required on every row. A null `seed` is legal (the
chapter 02 non-deterministic-sampling carve-out); every other column is not."""

from __future__ import annotations

from dataclasses import asdict, dataclass
from typing import Any

# Chapter 02: the nine load-bearing lineage columns.
REQUIRED_LINEAGE: tuple[str, ...] = (
    "model_snapshot",
    "prompt_hash",
    "chain_hash",
    "retriever_index_hash",
    "decoding_config_hash",
    # "seed" is intentionally absent — null is legal on seed only
    "eval_set_hash",
    "rubric_hash",
    "judge_model_snapshot",
)


@dataclass
class EvalRun:
    run_id:               str
    spec_hash:            str
    runner:               str
    cost_centre:          str
    triggered_by:         str
    status:               str
    started_at:           str
    ended_at:             str
    # lineage keys (also denormalised onto eval_results)
    model_snapshot:       str
    prompt_hash:          str
    chain_hash:           str
    retriever_index_hash: str
    decoding_config_hash: str
    seed:                 int | None
    eval_set_hash:        str
    rubric_hash:          str
    judge_model_snapshot: str

    def to_json(self) -> dict:
        return asdict(self)


@dataclass
class EvalResultRow:
    result_id:            int
    run_id:               str
    case_id:              str
    metric:               str
    score:                float | None
    verdict:              str | None
    model_snapshot:       str
    prompt_hash:          str
    chain_hash:           str
    retriever_index_hash: str
    decoding_config_hash: str
    seed:                 int | None
    eval_set_hash:        str
    rubric_hash:          str
    judge_model_snapshot: str
    source:               str
    scored_at:            str

    def to_json(self) -> dict:
        return asdict(self)


class LineageColumnMissing(Exception):
    """Raised by the store when a row would be written with a null lineage
    column. Chapter 02: 'every column is populated on every result row.' A
    null is legal only on `seed`."""
```

### Step 5 — The store (`store.py`)

A JSONL-backed `eval_runs` / `eval_results` with the chapter 02 invariant enforced at write time.

```python
# store.py
"""Stdlib-only JSONL store for eval_runs and eval_results.

The store enforces chapter 02's 'every lineage column is populated on every
row' invariant at write time. A row that violates it never lands. The store
also exposes a vendor_snapshot_registry — a canned mirror of the vendor's
current snapshot alias so the reproducibility check can detect the 'silent
vendor drift' failure mode without calling the vendor."""

from __future__ import annotations

import json
from pathlib import Path

from schema import REQUIRED_LINEAGE, EvalResultRow, EvalRun, LineageColumnMissing


class JsonlStore:
    def __init__(self, root: Path) -> None:
        self.root = root
        self.root.mkdir(exist_ok=True, parents=True)
        self.runs_path    = root / "eval_runs.jsonl"
        self.results_path = root / "eval_results.jsonl"
        self.vendor_path  = root / "vendor_snapshot_registry.jsonl"

    # ------------------------------------------------------------------
    # Writes
    # ------------------------------------------------------------------

    @staticmethod
    def _validate_lineage(obj: dict) -> None:
        for col in REQUIRED_LINEAGE:
            v = obj.get(col)
            if v is None or v == "":
                raise LineageColumnMissing(
                    f"row missing required lineage column '{col}' "
                    f"(chapter 02 invariant: null allowed only on `seed`)"
                )

    def append_run(self, run: EvalRun) -> None:
        payload = run.to_json()
        self._validate_lineage(payload)
        with self.runs_path.open("a") as f:
            f.write(json.dumps(payload, sort_keys=True) + "\n")

    def append_result(self, row: EvalResultRow) -> None:
        payload = row.to_json()
        self._validate_lineage(payload)
        with self.results_path.open("a") as f:
            f.write(json.dumps(payload, sort_keys=True) + "\n")

    def set_vendor_snapshot(self, alias: str, resolves_to: str) -> None:
        with self.vendor_path.open("a") as f:
            f.write(json.dumps({"alias": alias, "resolves_to": resolves_to}, sort_keys=True) + "\n")

    # ------------------------------------------------------------------
    # Reads
    # ------------------------------------------------------------------

    def runs(self) -> list[dict]:
        if not self.runs_path.exists():
            return []
        return [json.loads(l) for l in self.runs_path.read_text().splitlines() if l.strip()]

    def results(self) -> list[dict]:
        if not self.results_path.exists():
            return []
        return [json.loads(l) for l in self.results_path.read_text().splitlines() if l.strip()]

    def vendor_registry(self) -> dict[str, str]:
        # The *current* mapping — last-write-wins per alias.
        out: dict[str, str] = {}
        if self.vendor_path.exists():
            for line in self.vendor_path.read_text().splitlines():
                if not line.strip():
                    continue
                d = json.loads(line)
                out[d["alias"]] = d["resolves_to"]
        return out
```

### Step 6 — Seed the canned runs (`seed_runs.py`)

Six synthetic runs that together exercise chapter 02's three opening-motivation failure modes plus two happy-path controls. The seeded state deliberately contains the three diffs the reproducibility check will later surface.

```python
# seed_runs.py
"""Six canned eval_runs + their result rows, seeded to exercise the chapter
02 failure modes:

  run_01 — baseline. Everything green.
  run_02 — same prompt body, comment-only edit added. Hash MUST NOT move.
  run_03 — real template rename (customer_name -> customer). Hash MUST move.
  run_04 — identical to run_01 except a different vendor alias name for the
           judge model. The alias resolves_to the same concrete snapshot;
           the reproducibility check is tolerant only if the registry says so.
  run_05 — rebased rollback. Prompt template body matches run_01 exactly;
           hash MUST equal run_01's.
  run_06 — a 'schema regression' run: the judge_model_snapshot was silently
           empty-stringed during a migration. The store rejects it at write
           time; we capture the exception and record the rejection."""

from __future__ import annotations

import json
from datetime import datetime, timezone
from pathlib import Path

from hashing import (
    decoding_config_hash,
    eval_set_hash,
    prompt_hash,
    rubric_hash,
)
from schema import EvalResultRow, EvalRun, LineageColumnMissing
from store import JsonlStore


BASE_PROMPT = """You are a careful support assistant. Answer the user's
question using only the retrieved context. If the context does not cover the
question, say so plainly.

Retrieved context:
{{retrieved_context}}

User question:
{{user_input}}
"""

COMMENTED_PROMPT = """# Updated 2026-12-01 by alice: clarify grounding intent
You are a careful support assistant. Answer the user's
question using only the retrieved context. If the context does not cover the
question, say so plainly.

Retrieved context:
{{retrieved_context}}

User question:
{{user_input}}
"""

RENAMED_VAR_PROMPT = """You are a careful support assistant. Answer the user's
question using only the retrieved context. If the context does not cover the
question, say so plainly.

Retrieved context:
{{retrieved_context}}

User question:
{{customer_input}}
"""

DECODING = {"temperature": 0.2, "top_p": 1.0, "max_tokens": 512, "stop": None, "response_format": "json"}

RUBRIC_SPEC = {
    "criteria":              ["faithfulness"],
    "rating_scale":          "0.0_to_1.0",
    "tie_break_rule":        "prefer_lower_on_ambiguity",
    "judge_prompt_template": "Score faithfulness strictly against the retrieved_context.",
}

CASES = [
    {"case_id": "CASE-billing-refund-001", "case_hash": "sha256:aaa1"},
    {"case_id": "CASE-billing-refund-002", "case_hash": "sha256:aaa2"},
    {"case_id": "CASE-onboarding-signup-001", "case_hash": "sha256:bbb1"},
]


def _iso(ts: datetime) -> str:
    return ts.astimezone(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


def _mk_run(
    *,
    run_id: str,
    prompt_template: str,
    prompt_variables: list[str],
    model_snapshot: str,
    judge_snapshot: str,
    seed: int | None,
    started_at: datetime,
    status: str = "succeeded",
) -> EvalRun:
    return EvalRun(
        run_id=run_id,
        spec_hash="sha256:" + run_id,      # synthetic; real plane derives from spec
        runner="custom",
        cost_centre="team-support/project-bot",
        triggered_by="pr_gate",
        status=status,
        started_at=_iso(started_at),
        ended_at=_iso(started_at),
        model_snapshot=model_snapshot,
        prompt_hash=prompt_hash(prompt_template, prompt_variables),
        chain_hash="sha256:chain-v1",
        retriever_index_hash="sha256:retriever-build-2026-11-20",
        decoding_config_hash=decoding_config_hash(DECODING),
        seed=seed,
        eval_set_hash=eval_set_hash(CASES),
        rubric_hash=rubric_hash(RUBRIC_SPEC),
        judge_model_snapshot=judge_snapshot,
    )


def _mk_results_for(run: EvalRun) -> list[EvalResultRow]:
    rows: list[EvalResultRow] = []
    for i, case in enumerate(CASES):
        rows.append(EvalResultRow(
            result_id=0,       # store assigns in practice; left for clarity
            run_id=run.run_id,
            case_id=case["case_id"],
            metric="faithfulness",
            score=0.85 + 0.02 * i,
            verdict=None,
            model_snapshot=run.model_snapshot,
            prompt_hash=run.prompt_hash,
            chain_hash=run.chain_hash,
            retriever_index_hash=run.retriever_index_hash,
            decoding_config_hash=run.decoding_config_hash,
            seed=run.seed,
            eval_set_hash=run.eval_set_hash,
            rubric_hash=run.rubric_hash,
            judge_model_snapshot=run.judge_model_snapshot,
            source="offline_gate",
            scored_at=run.ended_at,
        ))
    return rows


def seed(store: JsonlStore) -> list[str]:
    """Write the six runs and return a list of events (seeded or rejected)."""
    events: list[str] = []
    # Vendor registry — the "current" state of the alias.
    store.set_vendor_snapshot("claude-3-5-sonnet-latest", "claude-3-5-sonnet-20241022")
    store.set_vendor_snapshot("gpt-4o", "gpt-4o-2024-08-06")

    base_time = datetime(2026, 12, 1, 9, 0, 0, tzinfo=timezone.utc)

    runs: list[EvalRun] = [
        _mk_run(
            run_id="run_01_baseline",
            prompt_template=BASE_PROMPT,
            prompt_variables=["retrieved_context", "user_input"],
            model_snapshot="gpt-4o-2024-08-06",
            judge_snapshot="claude-3-5-sonnet-20241022",
            seed=42,
            started_at=base_time,
        ),
        _mk_run(
            run_id="run_02_comment_only_edit",
            prompt_template=COMMENTED_PROMPT,
            prompt_variables=["retrieved_context", "user_input"],
            model_snapshot="gpt-4o-2024-08-06",
            judge_snapshot="claude-3-5-sonnet-20241022",
            seed=42,
            started_at=base_time,
        ),
        _mk_run(
            run_id="run_03_renamed_variable",
            prompt_template=RENAMED_VAR_PROMPT,
            prompt_variables=["retrieved_context", "customer_input"],
            model_snapshot="gpt-4o-2024-08-06",
            judge_snapshot="claude-3-5-sonnet-20241022",
            seed=42,
            started_at=base_time,
        ),
        _mk_run(
            run_id="run_04_vendor_alias_name",
            prompt_template=BASE_PROMPT,
            prompt_variables=["retrieved_context", "user_input"],
            model_snapshot="gpt-4o-2024-08-06",
            # Alias label; registry resolves it to the same concrete snapshot.
            judge_snapshot="claude-3-5-sonnet-latest",
            seed=42,
            started_at=base_time,
        ),
        _mk_run(
            run_id="run_05_rebased_rollback",
            prompt_template=BASE_PROMPT,     # identical body to run_01
            prompt_variables=["retrieved_context", "user_input"],
            model_snapshot="gpt-4o-2024-08-06",
            judge_snapshot="claude-3-5-sonnet-20241022",
            seed=42,
            started_at=base_time,
        ),
    ]
    # run_06 — the schema-regression row: build it with judge_model_snapshot=""
    # and let the store reject it.
    broken = _mk_run(
        run_id="run_06_schema_regression",
        prompt_template=BASE_PROMPT,
        prompt_variables=["retrieved_context", "user_input"],
        model_snapshot="gpt-4o-2024-08-06",
        judge_snapshot="claude-3-5-sonnet-20241022",
        seed=42,
        started_at=base_time,
    )
    broken.judge_model_snapshot = ""      # drop the column; simulate migration drift

    for r in runs:
        try:
            store.append_run(r)
            for row in _mk_results_for(r):
                store.append_result(row)
            events.append(f"seeded {r.run_id} (prompt_hash={r.prompt_hash[:20]}..., judge={r.judge_model_snapshot})")
        except LineageColumnMissing as e:
            events.append(f"REJECTED {r.run_id}: {e}")

    try:
        store.append_run(broken)
        events.append(f"seeded {broken.run_id}  (!) — should have been rejected")
    except LineageColumnMissing as e:
        events.append(f"REJECTED run_06_schema_regression: {e}")

    return events
```

### Step 7 — The reproducibility check (`reproducibility.py`)

Chapter 02's headline SLI. The check reads a historic run, recomputes the lineage hashes for the current content (prompt / decoding / rubric / eval set), resolves the current vendor alias for the model and judge snapshots, and reports any divergence.

```python
# reproducibility.py
"""The chapter 02 reproducibility_check.

For each run in the store, re-derive the lineage hashes from the current
content and resolve the current vendor registry entries. Emit a per-run
verdict: 'reproducible' | 'drift:<column>' | 'vendor_drift:<column>' |
'schema_regression'. The check is the chapter 06 platform SLI."""

from __future__ import annotations

import json
from pathlib import Path
from typing import Any

from hashing import (
    decoding_config_hash,
    eval_set_hash,
    prompt_hash,
    rubric_hash,
)


def _current_content_hashes(
    prompt_template: str,
    prompt_variables: list[str],
    decoding_cfg: dict[str, Any],
    rubric_spec: dict[str, Any],
    cases: list[dict[str, str]],
) -> dict[str, str]:
    return {
        "prompt_hash":          prompt_hash(prompt_template, prompt_variables),
        "decoding_config_hash": decoding_config_hash(decoding_cfg),
        "rubric_hash":          rubric_hash(rubric_spec),
        "eval_set_hash":        eval_set_hash(cases),
    }


def check(
    runs: list[dict],
    vendor_registry: dict[str, str],
    current_content_sources: dict[str, dict],
) -> list[dict]:
    """Return a list of per-run verdicts.

    current_content_sources is keyed by `spec_hash` or `run_id` — maps to the
    'what we say is the current content' for the run. In a real plane this
    comes from Git; here it is a dict built in main.py."""

    verdicts: list[dict] = []
    for run in runs:
        key = run["run_id"]
        current = current_content_sources.get(key)
        if current is None:
            verdicts.append({
                "run_id": key,
                "status": "skipped:no_current_content",
            })
            continue

        rederived = _current_content_hashes(
            prompt_template=current["prompt_template"],
            prompt_variables=current["prompt_variables"],
            decoding_cfg=current["decoding_config"],
            rubric_spec=current["rubric_spec"],
            cases=current["cases"],
        )

        drifts: list[str] = []
        for col, rederived_value in rederived.items():
            if run[col] != rederived_value:
                drifts.append(col)

        # Vendor-alias check: the stored judge_model_snapshot may be an alias.
        # If the registry says the alias resolves to something different today
        # than the value on the row, flag vendor_drift.
        vendor_drifts: list[str] = []
        for col in ("model_snapshot", "judge_model_snapshot"):
            stored = run[col]
            resolves_to_now = vendor_registry.get(stored, stored)
            # Row stores a concrete snapshot (e.g., "claude-3-5-sonnet-20241022").
            # Registry may map an alias ("claude-3-5-sonnet-latest") to the
            # same concrete value — that is "alias tolerant". But if the row
            # itself names the alias and the alias now resolves to a different
            # concrete, that is vendor drift.
            if stored in vendor_registry and resolves_to_now != current.get(f"current_{col}", stored):
                vendor_drifts.append(col)

        if drifts:
            verdicts.append({
                "run_id":     key,
                "status":     "drift",
                "columns":    drifts,
                "rederived":  rederived,
            })
        elif vendor_drifts:
            verdicts.append({
                "run_id":     key,
                "status":     "vendor_drift",
                "columns":    vendor_drifts,
                "registry":   {k: vendor_registry[k] for k in vendor_drifts if k in vendor_registry},
            })
        else:
            verdicts.append({
                "run_id":     key,
                "status":     "reproducible",
            })

    return verdicts
```

### Step 8 — Wire it together (`main.py`)

```python
# main.py
"""Lab-01 entrypoint.

- Build the store.
- Seed the six canned runs; capture the schema-regression rejection.
- Show that run_01 and run_02 share a prompt_hash (comment-only edit).
- Show that run_01 and run_05 share a prompt_hash (rebased rollback).
- Show that run_03 does not share a prompt_hash with run_01 (var rename).
- Introduce a vendor drift: the alias 'claude-3-5-sonnet-latest' now resolves
  to '20250201'. Re-run the reproducibility check against run_04 and see the
  'vendor_drift' verdict.
- Write the reproducibility report as JSON to store/reproducibility_report.json."""

from __future__ import annotations

import json
import sys
from pathlib import Path

from reproducibility import check as reproducibility_check
from seed_runs import BASE_PROMPT, CASES, COMMENTED_PROMPT, DECODING, RENAMED_VAR_PROMPT, RUBRIC_SPEC, seed
from store import JsonlStore


def _pp_header(title: str) -> None:
    print(f"\n-- {title} --")


def main() -> int:
    store = JsonlStore(Path("store"))

    _pp_header("seed")
    for event in seed(store):
        print(f"  {event}")

    runs = store.runs()
    by_id = {r["run_id"]: r for r in runs}

    _pp_header("comment-only edit does not bump the hash")
    r1, r2 = by_id["run_01_baseline"], by_id["run_02_comment_only_edit"]
    print(f"  run_01 prompt_hash = {r1['prompt_hash']}")
    print(f"  run_02 prompt_hash = {r2['prompt_hash']}")
    print(f"  equal              = {r1['prompt_hash'] == r2['prompt_hash']}  (chapter 02: comment / whitespace invisible)")

    _pp_header("rebased rollback restores the hash")
    r5 = by_id["run_05_rebased_rollback"]
    print(f"  run_01 prompt_hash = {r1['prompt_hash']}")
    print(f"  run_05 prompt_hash = {r5['prompt_hash']}")
    print(f"  equal              = {r1['prompt_hash'] == r5['prompt_hash']}  (chapter 02: 'rollback bumps the version; hash does not')")

    _pp_header("variable rename IS a real change")
    r3 = by_id["run_03_renamed_variable"]
    print(f"  run_01 prompt_hash = {r1['prompt_hash']}")
    print(f"  run_03 prompt_hash = {r3['prompt_hash']}")
    print(f"  equal              = {r1['prompt_hash'] == r3['prompt_hash']}  (chapter 02: variable names are semantic, not incidental)")

    # Current content for the reproducibility check.
    current_sources: dict[str, dict] = {
        r["run_id"]: {
            "prompt_template":   {
                "run_01_baseline":            BASE_PROMPT,
                "run_02_comment_only_edit":   COMMENTED_PROMPT,
                "run_03_renamed_variable":    RENAMED_VAR_PROMPT,
                "run_04_vendor_alias_name":   BASE_PROMPT,
                "run_05_rebased_rollback":    BASE_PROMPT,
            }[r["run_id"]],
            "prompt_variables":  {
                "run_01_baseline":            ["retrieved_context", "user_input"],
                "run_02_comment_only_edit":   ["retrieved_context", "user_input"],
                "run_03_renamed_variable":    ["retrieved_context", "customer_input"],
                "run_04_vendor_alias_name":   ["retrieved_context", "user_input"],
                "run_05_rebased_rollback":    ["retrieved_context", "user_input"],
            }[r["run_id"]],
            "decoding_config":   DECODING,
            "rubric_spec":       RUBRIC_SPEC,
            "cases":             CASES,
            # Vendor concrete snapshot "now" — the baseline still resolves to
            # the same concrete value as it did at run time.
            "current_model_snapshot":        "gpt-4o-2024-08-06",
            "current_judge_model_snapshot":  "claude-3-5-sonnet-20241022",
        } for r in runs
    }

    _pp_header("reproducibility_check — baseline registry")
    verdicts = reproducibility_check(runs, store.vendor_registry(), current_sources)
    for v in verdicts:
        print(f"  {v['run_id']:34s} status={v['status']}" +
              (f"  columns={v.get('columns')}" if v.get('columns') else ""))

    # Simulate the vendor drift: rotate the alias to a new concrete snapshot.
    _pp_header("inject vendor drift")
    store.set_vendor_snapshot("claude-3-5-sonnet-latest", "claude-3-5-sonnet-20250201")
    print("  claude-3-5-sonnet-latest now resolves to claude-3-5-sonnet-20250201")

    # run_04 recorded the alias as its judge; the alias has moved.
    current_sources["run_04_vendor_alias_name"]["current_judge_model_snapshot"] = "claude-3-5-sonnet-20241022"

    _pp_header("reproducibility_check — after vendor drift")
    verdicts = reproducibility_check(runs, store.vendor_registry(), current_sources)
    for v in verdicts:
        print(f"  {v['run_id']:34s} status={v['status']}" +
              (f"  columns={v.get('columns')}" if v.get('columns') else "") +
              (f"  registry={v.get('registry')}" if v.get('registry') else ""))

    out = Path("store/reproducibility_report.json")
    out.write_text(json.dumps(verdicts, indent=2, sort_keys=True))
    print(f"\n  wrote {out}")

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- The `-- seed --` block ends with the `run_06_schema_regression` row rejected by the store with a `LineageColumnMissing: row missing required lineage column 'judge_model_snapshot'` message — chapter 02's **"every column is populated on every result row"** invariant live.
- The `-- comment-only edit does not bump the hash --` block prints `equal = True` — chapter 02's canonicalisation strips comments; the hash does not move.
- The `-- rebased rollback restores the hash --` block prints `equal = True` — chapter 02's **"a rollback bumps the version; a content hash is the same hash as v2"** invariant live.
- The `-- variable rename IS a real change --` block prints `equal = False` — chapter 02 is explicit that variable names are semantic (the `{{customer_name}}` → `{{customer}}` example in the "canonicalisation contract" subsection).
- The first `reproducibility_check` run reports every `succeeded` run as `reproducible` (the only exception is `run_06_schema_regression`, which was rejected at write time and never entered the store).
- The second `reproducibility_check` run, after the vendor alias is rotated, reports `run_04_vendor_alias_name` as `vendor_drift` with `columns=['judge_model_snapshot']` — chapter 02's silent-vendor-drift failure mode is the alert you watched fire.
- `store/reproducibility_report.json` persists the verdicts.

### Step 9 — Prove canonicalisation on a decoding-config edge case

Chapter 02 says canonicalisation must make two inputs a human would call equivalent produce the same hash. Append a short probe to `main.py` (or run as a one-liner):

```python
# At the end of main() — a quick canonicalisation probe.

_pp_header("canonicalisation probe — decoding config")
from hashing import decoding_config_hash
a = decoding_config_hash({"temperature": 0.2, "top_p": 1.0, "max_tokens": 512, "stop": None, "response_format": "json"})
b = decoding_config_hash({"response_format": "json", "stop": None, "top_p": 1.0, "max_tokens": 512, "temperature": 0.2})
c = decoding_config_hash({"temperature": 0.2, "top_p": 1,   "max_tokens": 512, "stop": None, "response_format": "json"})
d = decoding_config_hash({"temperature": 0.7, "top_p": 1.0, "max_tokens": 512, "stop": None, "response_format": "json"})
print(f"  a == b  {a == b}   (key reorder is a no-op)")
print(f"  a == c  {a == c}   (int 1 / float 1.0 is a no-op after normalisation)")
print(f"  a == d  {a == d}   (canary temperature change is a real diff)")
```

Re-run `python3 main.py`. Expect `a == b` and `a == c` both `True`, `a == d` `False`. The chapter 02 "canary decoding config" motivation ("`temperature=0.7` for a canary and never reverted") produces a different hash the moment the config lands — the plane catches the regression at reproducibility-check time, not at invoice-review time a month later.

### Step 10 — Watch a schema regression against the current code

Chapter 02 names two reproducibility-check failure modes: schema regression (a migration dropped a lineage column) and vendor drift (the vendor alias moved). You saw vendor drift at step 8. To see schema regression, edit `schema.py` to drop `judge_model_snapshot` from `REQUIRED_LINEAGE` temporarily:

```python
# schema.py (temporary edit for step 10 only)
REQUIRED_LINEAGE: tuple[str, ...] = (
    "model_snapshot",
    "prompt_hash",
    "chain_hash",
    "retriever_index_hash",
    "decoding_config_hash",
    "eval_set_hash",
    "rubric_hash",
    # "judge_model_snapshot",  <-- migration drift: silently dropped
)
```

Delete `store/` and re-run `python3 main.py`. Observe:

- The `run_06_schema_regression` row now **succeeds** at write time (the store's invariant no longer covers the missing column).
- The reproducibility check does not flag it either — because the lineage set it reads from is the same lineage set with the gap.

This is the chapter 02 failure mode by name: "*A migration silently dropped `judge_prompt_hash` from the `judgements` table. The re-run 'reproduces' but the check no longer knows which judge prompt was used.*" The schema invariant and the reproducibility check *together* are the SLI — neither alone is enough. Revert the edit before continuing.

### Step 11 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `store/eval_runs.jsonl` contains five succeeded runs (run_01 .. run_05). `run_06_schema_regression` is **not present** — the store rejected it with a `LineageColumnMissing` message naming the missing column.
- [ ] `run_01`'s `prompt_hash` equals `run_02`'s — comment-only edit does not move the hash. You can state in one sentence why (`_COMMENT_RE` + whitespace normalisation canonicalise both templates to the same bytes).
- [ ] `run_01`'s `prompt_hash` equals `run_05`'s — a rebased rollback restores the earlier hash. Chapter 02's "a rollback bumps the version; a content hash is the same hash as v2" invariant is now the thing you watched hold.
- [ ] `run_01`'s `prompt_hash` does **not** equal `run_03`'s — renaming `user_input` → `customer_input` is a real diff. Chapter 02's "variable names are semantic, not incidental" invariant held.
- [ ] The first reproducibility report shows every seeded run as `reproducible`. The second, after rotating the vendor alias, shows `run_04_vendor_alias_name` as `vendor_drift` with `columns=['judge_model_snapshot']`.
- [ ] The decoding-config probe confirms key reorder and int-vs-float-normalisation are no-ops; a canary temperature change is a real diff.
- [ ] You produced the schema-regression failure mode (step 10) and reverted the edit. You can state in one sentence why "the invariant plus the reproducibility check *together* are the SLI."
- [ ] You can name all nine chapter-02 lineage keys from memory and say which one is allowed to be `null` and why.

## Where this hands off

- The canonicalisation + hashing facade is the exact shape exercise-01 productionises against a Postgres hot store: swap `JsonlStore` for a `psycopg` client, swap `seed_runs` for the back-fill from your mod-102 trace store, and the hashes stay. The nine lineage columns appear in the exercise-01 DDL with the same required-not-null constraint the store enforces here.
- The `reproducibility_check` is the chapter 06 SLI tile under **"Reproducibility check"**; its output ("reproducible / drift / vendor_drift / schema_regression") is what feeds the green / yellow / red dashboard state. Exercise-04 lights it up against Prometheus.
- The vendor-snapshot registry is the lightest possible form of the chapter 06 **pricing-snapshot** mechanism (chapter 05 names it as `pricing_snapshots(snapshot_id, effective_from, effective_to, ...)`); the exercise promotes it to a full `effective_from` / `effective_to` pointer with reconciliation.
- Chapter 03's `eval_set_hash` is the same hash you compute in `canonicalise_eval_set`; the test-case-management surface exercise-02 builds reads it on every suite bump. Chapter 04's `EvalRunSpec` carries the hash forward; chapter 05's `gate_result.json` cites it.

## Stretch goals (optional)

- **Chain-hash canonicalisation.** Add a `canonicalise_chain(nodes, edges)` that serialises a topologically-sorted node list with parent references, matching chapter 02's "Serialise the graph as a topologically-sorted list of nodes with edges expressed as parent references; sort node children by node id." Hash two chains that differ only in insertion order; confirm they land on the same hash. Hash two chains that differ in one tool-binding; confirm they do not.
- **Retriever-index Merkle root.** Replace the literal `retriever_index_hash` constant with a Merkle-root computation over a canned corpus (a dict of `{doc_id: body}`), plus the chunker config and the embedder snapshot. Rebuild the index without changing the content; confirm the hash does not move. Add a document; confirm it does.
- **Append-only warm tier.** Add a `warm_tier.py` that copies rows from `store/eval_results.jsonl` into a second file every 30 seconds, keeping the hot store append-only and the warm tier append-only. Wire a query that answers "how many runs on `eval_set_hash = sha256:...` scored above 0.80?" against the warm file.
- **OpenLineage RunEvent emission.** For each seeded run, emit a `RunEvent`-shaped dict (chapter 02 "OpenLineage as the interchange format") to `store/openlineage.jsonl` with `inputDatasets = [eval_set_hash]`, `outputDatasets = [eval_results_run_id]`, and `job.name = runner`. Verify the mod-106 PR gate could join the OpenLineage event back to the `run_id`.
- **Reproducibility-check CLI.** Wrap `reproducibility.check` in an `argparse`-driven CLI (`python3 -m reproducibility --runs store/eval_runs.jsonl --report store/reproducibility_report.json`) matching the shape exercise-04's scheduled job will invoke.
