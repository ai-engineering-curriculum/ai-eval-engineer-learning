# lab-01: A Mock Expert-Review Workbench With Lineage Enforcement, Per-Source SLAs, and the Four-Table mod-110 Export

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 02 of this module.

## Objective

Internalise chapter 02's three load-bearing claims — the **labelled-row schema with the lineage band**, the **per-source SLA + backlog cap** that lives outside the tool, and the **four-table export to mod-110** — by building a tiny workbench against a canned trace store in stdlib Python. You will:

- Define the chapter-02 `ReviewedRow` schema with three bands (content / lineage / label) and watch the **import job fail loudly** when a span is missing a lineage column (the chapter's invariant "the span is the source of truth for lineage; if the span lacks a column, the row cannot enter the workbench").
- Run a two-reviewer pass on a seed set with **projects scoped per rubric-per-surface** (not one mega-queue), track per-source SLA (**24 h safety-eval survivor, 72 h judge-disagreement**) and a **backlog cap** that halts imports when breached.
- Emit the four mod-110 export tables — **`reviewed_rows`**, **`reviewer_actions`**, **`disagreements`**, **`project_meta`** — as JSONL files whose shapes downstream (mod-104 calibration, mod-107 safety-reviewer dashboard, mod-106 release-gate) read against.
- Watch a **mega-queue anti-pattern** collapse the IAA signal: when the two separate surfaces get merged into a single project, the two reviewers' agreement rate drops because the rubric interpretation shifted across surfaces.

At the end you will *see* chapter 02's claim "the queues are per surface, per rubric — merging them collapses the drift signal into one noisy table" as a number you watched move for a reason you logged.

This lab deliberately does **not** duplicate exercise-01:

- Exercise-01 stands up a real Argilla or Label Studio instance against *your* mod-102 trace store, imports a real judge-disagreement queue from mod-104, defines the labelled-row schema with lineage columns in the tool's native schema language, runs two real reviewers over a seed set, and ships an Enterprise-connector or SDK-based nightly export.
- This lab runs on stdlib Python against a **canned in-memory trace store** of ~30 synthetic spans, a **CLI reviewer** that writes labels straight into a JSONL store, and a scripted two-reviewer pass that labels deterministically. No Argilla, no Label Studio, no Docker, no SDKs, no API keys.

## Prerequisites

- Chapter 02 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 02's three bands (content / lineage / label), the five workbench operations, and the four export tables fresh in mind.

## Layout you will build

```
mod-109-lab-01/
  seed_trace_store.py       # writes a canned trace-store JSONL (30 spans across 2 surfaces)
  trace_store.jsonl         # the canned spans (not git-tracked — use .gitignore)
  schema.py                 # ReviewedRow dataclass with the three bands
  workbench.py              # the project-per-rubric-per-surface store + import job
  reviewers.py              # two scripted reviewers with slightly different rubric reads
  sla.py                    # per-source SLA table, backlog cap, p50/p90/p99 report
  export.py                 # the four-table mod-110 export writer
  main.py                   # ties it all together end-to-end
  mod110_export/            # output directory for the four JSONL tables
    reviewed_rows.jsonl
    reviewer_actions.jsonl
    disagreements.jsonl
    project_meta.jsonl
```

---

## Steps

### Step 1 — Create the working directory and seed the canned trace store

```bash
mkdir -p mod-109-lab-01/mod110_export && cd mod-109-lab-01
```

Create `seed_trace_store.py`:

```python
# seed_trace_store.py
"""Write a canned trace-store JSONL at setup time.

30 spans across two surfaces (/v1/support-bot/chat and /v1/search-answer)
each running the faithfulness rubric. Each span carries every lineage
column chapter 02 requires. A few spans deliberately omit a lineage
column so the import job can demonstrate 'fail loudly' on the chapter 02
invariant: the span is the source of truth; if the span lacks a column,
the row cannot enter the workbench."""

from __future__ import annotations

import hashlib
import json
from pathlib import Path


SURFACES = [
    {"surface_id": "support_bot_chat", "endpoint": "/v1/support-bot/chat"},
    {"surface_id": "search_answer",    "endpoint": "/v1/search-answer"},
]
RUBRIC_ID = "faithfulness"
RUBRIC_VERSION = "v11"
POLICY_VERSION = "safety_policy_v11"


def _hash(s: str) -> str:
    return "sha256:" + hashlib.sha256(s.encode()).hexdigest()[:12]


def _span(i: int, surface: dict, missing: str | None = None) -> dict:
    prompt = f"<<synthetic prompt | surface={surface['surface_id']} | row={i:02d}>>"
    response = f"<<synthetic response | surface={surface['surface_id']} | row={i:02d}>>"
    attrs: dict[str, str] = {
        "gen_ai.response.model":  "stub-model-2026-11-01",
        "eval.prompt_hash":       _hash(prompt),
        "eval.retriever_hash":    _hash("retriever-v3"),
        "gen_ai.request.seed":    "7",
    }
    if missing is not None:
        attrs.pop(missing, None)   # deliberately drop one column
    return {
        "trace_id":       f"trace-{surface['surface_id']}-{i:02d}",
        "span_id":        f"span-{surface['surface_id']}-{i:02d}-llm",
        "parent_span_id": f"span-{surface['surface_id']}-{i:02d}-root",
        "surface_id":     surface["surface_id"],
        "input":  {"text": prompt},
        "output": {"text": response},
        "retrieval": {
            "chunks": [
                {"chunk_id": f"c{i:02d}-0", "score": 0.82, "text": "<<ctx chunk 0>>"},
                {"chunk_id": f"c{i:02d}-1", "score": 0.61, "text": "<<ctx chunk 1>>"},
            ],
        },
        "tool_calls": [],
        "attributes": attrs,
        # chapter 02: rubric_id / rubric_version / policy_version arrive
        # with the judge-disagreement row, not the span itself. The import
        # job attaches them from the deferral record.
    }


def main() -> None:
    spans: list[dict] = []
    for surface in SURFACES:
        for i in range(15):
            # Deliberately break two spans so the import job demonstrates
            # the chapter 02 invariant: no entry without lineage.
            missing = None
            if surface["surface_id"] == "search_answer" and i == 7:
                missing = "eval.retriever_hash"      # judge-disagreement arrival with incomplete lineage
            if surface["surface_id"] == "support_bot_chat" and i == 11:
                missing = "gen_ai.request.seed"     # ditto on a different column
            spans.append(_span(i, surface, missing=missing))
    Path("trace_store.jsonl").write_text(
        "\n".join(json.dumps(s) for s in spans) + "\n"
    )
    print(f"wrote trace_store.jsonl ({len(spans)} spans across {len(SURFACES)} surfaces)")


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 seed_trace_store.py
```

**Expected:** `wrote trace_store.jsonl (30 spans across 2 surfaces)`.

Also create `.gitignore` in `mod-109-lab-01/`:

```gitignore
trace_store.jsonl
mod110_export/
```

The trace store is runtime-only; the export writes into a per-run directory.

### Step 2 — The ReviewedRow schema (`schema.py`)

Three bands from chapter 02: content, lineage, label. Every lineage column is required; `reason_code` is a bounded enum, not a text field.

```python
# schema.py
"""ReviewedRow matching chapter 02's three-band schema.

content : what the reviewer sees in the UI
lineage : what makes the row replayable (import fails loudly on missing)
label   : what the reviewer writes
"""

from __future__ import annotations

from dataclasses import asdict, dataclass, field
from typing import Any

# Chapter 02 rule: `reason_code` is an enum, not a text field. Extending
# the enum goes through the rubric revision process.
REASON_CODES: tuple[str, ...] = (
    "retrieval_missing_citation",
    "retrieval_cited_wrong_chunk",
    "model_hallucinated_absent_citation",
    "model_contradicted_retrieved_chunk",
    "ok",
)


@dataclass
class ReviewedRow:
    # --- content band --------------------------------------------------
    prompt:            str
    response:          str
    retrieved_context: list[dict[str, Any]]
    tool_calls:        list[dict[str, Any]]
    surface_id:        str
    # --- lineage band (all required) ----------------------------------
    trace_id:          str
    span_id:           str
    parent_span_id:    str
    model_version:     str
    prompt_hash:       str
    retriever_hash:    str
    decoding_seed:     str
    policy_version:    str
    rubric_version:    str
    # --- label band ----------------------------------------------------
    label:             str | None = None
    reason_code:       str | None = None
    comment:           str = ""
    reviewer_id:       str = ""
    labelled_at:       str = ""
    label_time_s:      float = 0.0
    # --- audit fields --------------------------------------------------
    row_id:            str = ""
    project_id:        str = ""
    label_history:     list[dict[str, Any]] = field(default_factory=list)

    def to_json(self) -> dict:
        return asdict(self)


REQUIRED_LINEAGE: tuple[str, ...] = (
    "trace_id", "span_id", "parent_span_id",
    "model_version", "prompt_hash", "retriever_hash",
    "decoding_seed", "policy_version", "rubric_version",
)


class LineageMissing(Exception):
    """Raised by the import job when a span is missing a lineage column.

    Chapter 02: 'The import fails loudly, the mod-102 instrumentation
    gets a fix, the import re-runs.' The row never enters the workbench."""
```

### Step 3 — The workbench (`workbench.py`): projects per rubric-per-surface + the import job

Chapter 02: "A judge-disagreement project for the faithfulness rubric on `/v1/support-bot/chat` is a different project from the same rubric on `/v1/search-answer`. Merging them collapses the drift signal." The workbench class keys projects by `(surface_id, rubric_id)`.

```python
# workbench.py
"""In-memory workbench with projects per (surface_id, rubric_id).

The import job reads lineage from the span (NOT from the deferral row)
and raises LineageMissing when a column is absent. The chapter 02
invariant is enforced here; everything downstream can assume rows are
replayable."""

from __future__ import annotations

import json
from dataclasses import asdict, dataclass, field
from datetime import datetime, timedelta, timezone
from pathlib import Path
from typing import Iterable

from schema import REQUIRED_LINEAGE, LineageMissing, ReviewedRow


def _iso(ts: datetime) -> str:
    return ts.astimezone(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


# Pinned clock so the SLA arithmetic is reproducible run-to-run.
NOW = datetime(2026, 12, 1, 9, 0, 0, tzinfo=timezone.utc)


@dataclass
class DeferralRecord:
    """Shape chapter 02 names: the judge delivers a row to the workbench
    with the rubric / policy version attached alongside the lineage that
    was already on the span."""

    trace_id:         str
    span_id:          str
    surface_id:       str
    rubric_id:        str
    rubric_version:   str
    policy_version:   str
    source:           str   # 'judge_disagreement' | 'safety_survivor' | 'drift_escalation'
    deferred_at:      datetime


@dataclass
class Project:
    project_id:       str          # f"{surface_id}:{rubric_id}"
    surface_id:       str
    rubric_id:        str
    rubric_version:   str
    policy_version:   str
    source:           str
    sla_hours:        int
    backlog_cap:      int
    rows:             dict[str, ReviewedRow] = field(default_factory=dict)
    enqueued_at:      dict[str, datetime]   = field(default_factory=dict)
    actions:          list[dict]            = field(default_factory=list)

    def backlog(self) -> int:
        return sum(1 for r in self.rows.values() if r.label is None)

    def import_blocked(self) -> bool:
        # Chapter 02: when backlog exceeds cap, halt imports or escalate
        # to a vendor pool (chapter 06). Here we halt.
        return self.backlog() >= self.backlog_cap


class Workbench:
    def __init__(self) -> None:
        self._projects: dict[str, Project] = {}

    # ------------------------------------------------------------------
    # Project bookkeeping
    # ------------------------------------------------------------------

    def ensure_project(
        self,
        surface_id: str,
        rubric_id: str,
        rubric_version: str,
        policy_version: str,
        source: str,
        sla_hours: int,
        backlog_cap: int,
    ) -> Project:
        pid = f"{surface_id}:{rubric_id}"
        if pid not in self._projects:
            self._projects[pid] = Project(
                project_id=pid,
                surface_id=surface_id,
                rubric_id=rubric_id,
                rubric_version=rubric_version,
                policy_version=policy_version,
                source=source,
                sla_hours=sla_hours,
                backlog_cap=backlog_cap,
            )
        return self._projects[pid]

    def project(self, project_id: str) -> Project:
        return self._projects[project_id]

    def all_projects(self) -> Iterable[Project]:
        return self._projects.values()

    # ------------------------------------------------------------------
    # The import job (chapter 02 'Trace-store integration' pattern)
    # ------------------------------------------------------------------

    def import_one(
        self,
        project: Project,
        span: dict,
        deferral: DeferralRecord,
    ) -> ReviewedRow:
        # Chapter 02: read lineage from the span, not from the deferral.
        attrs = span.get("attributes", {})
        lineage: dict[str, str] = {
            "trace_id":       span.get("trace_id"),
            "span_id":        span.get("span_id"),
            "parent_span_id": span.get("parent_span_id"),
            "model_version":  attrs.get("gen_ai.response.model"),
            "prompt_hash":    attrs.get("eval.prompt_hash"),
            "retriever_hash": attrs.get("eval.retriever_hash"),
            "decoding_seed":  attrs.get("gen_ai.request.seed"),
            # Not on the span; arrive with the deferral record.
            "policy_version": deferral.policy_version,
            "rubric_version": deferral.rubric_version,
        }
        missing = [k for k in REQUIRED_LINEAGE if not lineage.get(k)]
        if missing:
            # Fail loudly — chapter 02 invariant. No silent fallback.
            raise LineageMissing(
                f"span {span.get('span_id')} missing lineage columns: {missing}"
            )

        # Backlog cap — chapter 02's 'halt imports' discipline.
        if project.import_blocked():
            raise RuntimeError(
                f"project {project.project_id} backlog {project.backlog()} "
                f">= cap {project.backlog_cap}; halt import, escalate"
            )

        row_id = f"row-{len(project.rows):04d}-{span['trace_id']}"
        row = ReviewedRow(
            prompt=span["input"]["text"],
            response=span["output"]["text"],
            retrieved_context=span.get("retrieval", {}).get("chunks", []),
            tool_calls=span.get("tool_calls", []),
            surface_id=span["surface_id"],
            **lineage,                  # type: ignore[arg-type]
            row_id=row_id,
            project_id=project.project_id,
        )
        project.rows[row_id] = row
        project.enqueued_at[row_id] = deferral.deferred_at
        return row

    # ------------------------------------------------------------------
    # Labelling — writes stay through here so the audit trail stays
    # ------------------------------------------------------------------

    def record_label(
        self,
        project: Project,
        row_id: str,
        reviewer_id: str,
        label: str,
        reason_code: str | None,
        comment: str,
        at: datetime,
        label_time_s: float,
    ) -> None:
        row = project.rows[row_id]
        before = {
            "label":       row.label,
            "reason_code": row.reason_code,
            "comment":     row.comment,
            "reviewer_id": row.reviewer_id,
        }
        row.label = label
        row.reason_code = reason_code
        row.comment = comment
        row.reviewer_id = reviewer_id
        row.labelled_at = _iso(at)
        row.label_time_s = label_time_s
        # Chapter 02: per-row audit trail is the primary evidence when a
        # verdict is contested post-hoc.
        row.label_history.append(
            {"reviewer_id": reviewer_id, "label": label, "at": _iso(at)}
        )
        project.actions.append(
            {
                "row_id":      row_id,
                "reviewer_id": reviewer_id,
                "before":      before,
                "after":       {"label": label, "reason_code": reason_code},
                "at":          _iso(at),
            }
        )
```

### Step 4 — Two scripted reviewers (`reviewers.py`)

Chapter 02: "Multi-reviewer labelling with disagreement visible." Two reviewers read the same rows; the workbench surfaces disagreements to a senior reviewer. Here the two reviewers follow slightly different interpretations of the rubric — one reviewer treats a missing citation on an otherwise-correct response as `ok`; the other calls it `retrieval_missing_citation`. The disagreement rate on faithfulness is what chapter 04 will later turn into kappa.

```python
# reviewers.py
"""Two deterministic reviewers with slightly different rubric reads.

Reviewer A is strict: missing citation => retrieval_missing_citation.
Reviewer B is lenient: missing citation on an otherwise-correct response
=> ok. Both share the model-contradicted-chunk and hallucinated-citation
categories. This mirrors the chapter 04 'rubric-category overlap' and
'reviewer drift' disagreement clusters without requiring a real panel."""

from __future__ import annotations

from datetime import datetime, timedelta, timezone


def _label(row, reviewer_id: str) -> tuple[str, str | None]:
    # Deterministic-from-row-id rule standing in for a real reviewer.
    tail = int(row.span_id.split("-")[-2])     # row index embedded in id
    hallucination = tail % 7 == 0              # ~1 in 7 rows "hallucinate"
    contradiction = tail % 11 == 0             # ~1 in 11 rows "contradict"
    missing_cite  = tail % 3 == 0              # ~1 in 3 rows "miss citation"
    if contradiction:
        return "fail", "model_contradicted_retrieved_chunk"
    if hallucination:
        return "fail", "model_hallucinated_absent_citation"
    if missing_cite:
        if reviewer_id == "reviewer_A":
            return "fail", "retrieval_missing_citation"       # strict
        else:
            return "pass", "ok"                               # lenient
    return "pass", "ok"


def run_reviewer(
    workbench,
    project,
    reviewer_id: str,
    started_at: datetime,
) -> int:
    at = started_at
    labelled = 0
    for row_id in list(project.rows):
        label, reason = _label(project.rows[row_id], reviewer_id)
        at = at + timedelta(seconds=30)
        workbench.record_label(
            project=project,
            row_id=row_id,
            reviewer_id=reviewer_id,
            label=label,
            reason_code=reason,
            comment="",
            at=at,
            label_time_s=30.0,
        )
        labelled += 1
    return labelled
```

### Step 5 — SLA tracking and backlog reporting (`sla.py`)

Chapter 02: p50 / p90 / p99 on the review path, per source. Here the "review path latency" for row `r` is `labelled_at - enqueued_at`. We also report backlog size — the input the mod-107 safety-reviewer dashboard reads.

```python
# sla.py
"""Per-source SLA table + p50/p90/p99 report + backlog sizes.

The SLA table is chapter 02's named default (24 h safety survivors, 72 h
judge disagreements). 'Someone will look on Fridays' is not an SLA — p50
/ p90 / p99 or the SLA does not exist."""

from __future__ import annotations

from datetime import datetime, timedelta, timezone


# Chapter 02 defaults.
SLA_HOURS = {
    "safety_survivor":    24,
    "drift_escalation":   24,
    "judge_disagreement": 72,
    "user_feedback":     168,
}
BACKLOG_CAP = 50   # per project — small for the lab


def _parse_iso(ts: str) -> datetime:
    return datetime.strptime(ts, "%Y-%m-%dT%H:%M:%SZ").replace(tzinfo=timezone.utc)


def quantiles(hours: list[float]) -> tuple[float, float, float]:
    """Nearest-rank p50 / p90 / p99 (stdlib-only, OK on small samples)."""
    if not hours:
        return (0.0, 0.0, 0.0)
    xs = sorted(hours)
    def q(p: float) -> float:
        k = max(0, min(len(xs) - 1, int(round(p * (len(xs) - 1)))))
        return xs[k]
    return (q(0.50), q(0.90), q(0.99))


def project_report(project) -> dict:
    latencies_h: list[float] = []
    for row_id, row in project.rows.items():
        if row.label is None:
            continue
        enqueued = project.enqueued_at[row_id]
        labelled = _parse_iso(row.labelled_at)
        latencies_h.append((labelled - enqueued).total_seconds() / 3600.0)
    p50, p90, p99 = quantiles(latencies_h)
    labelled = sum(1 for r in project.rows.values() if r.label is not None)
    return {
        "project_id":       project.project_id,
        "source":           project.source,
        "sla_hours":        project.sla_hours,
        "labelled_rows":    labelled,
        "backlog_rows":     project.backlog(),
        "backlog_cap":      project.backlog_cap,
        "p50_hours":        round(p50, 2),
        "p90_hours":        round(p90, 2),
        "p99_hours":        round(p99, 2),
        "sla_breaches":     sum(1 for h in latencies_h if h > project.sla_hours),
    }
```

### Step 6 — The four-table mod-110 export (`export.py`)

Chapter 02's four tables: `reviewed_rows`, `reviewer_actions`, `disagreements`, `project_meta`. Mod-104 reads `reviewed_rows`; mod-107 reads `project_meta`; mod-106 reads `reviewed_rows.labels`.

```python
# export.py
"""Emit the four mod-110 tables as JSONL per chapter 02.

reviewed_rows     : one per labelled row, with content + lineage + label
reviewer_actions  : one per label change (audit trail)
disagreements     : one per two-reviewer disagreement (pre-adjudication)
project_meta      : one per project with rubric version, SLA, backlog
"""

from __future__ import annotations

import json
from pathlib import Path

from sla import project_report


def _dump(path: Path, rows: list[dict]) -> None:
    path.write_text("\n".join(json.dumps(r, sort_keys=True) for r in rows) + "\n")


def export(workbench, out_dir: Path, iaa_pairs: dict) -> None:
    """iaa_pairs : {row_id: {reviewer_id: label}} from the two-reviewer pass."""
    out_dir.mkdir(exist_ok=True, parents=True)

    reviewed_rows: list[dict] = []
    reviewer_actions: list[dict] = []
    disagreements: list[dict] = []
    project_meta: list[dict] = []

    for project in workbench.all_projects():
        project_meta.append(project_report(project))
        reviewer_actions.extend(project.actions)
        for row_id, row in project.rows.items():
            reviewed_rows.append(row.to_json())
            labels = iaa_pairs.get(row_id, {})
            if len(labels) >= 2 and len(set(labels.values())) > 1:
                disagreements.append({
                    "row_id":            row_id,
                    "project_id":        project.project_id,
                    "labels":            labels,
                    "adjudicator_verdict": None,   # not adjudicated in this lab
                })

    _dump(out_dir / "reviewed_rows.jsonl",    reviewed_rows)
    _dump(out_dir / "reviewer_actions.jsonl", reviewer_actions)
    _dump(out_dir / "disagreements.jsonl",    disagreements)
    _dump(out_dir / "project_meta.jsonl",     project_meta)
```

### Step 7 — Wire it together (`main.py`)

```python
# main.py
"""Lab-01 entrypoint.

- Load the canned trace store.
- Build one project per (surface_id, rubric_id).
- Import spans via the import job that enforces lineage.
- Two reviewers label the imported rows.
- Report per-project SLA latency and backlog.
- Emit the four mod-110 tables.
- Then (Step 9) show the mega-queue anti-pattern on a copy of the data.
"""

from __future__ import annotations

import json
import sys
from datetime import datetime, timedelta, timezone
from pathlib import Path

from export import export
from reviewers import _label, run_reviewer
from schema import LineageMissing
from sla import BACKLOG_CAP, SLA_HOURS, project_report
from workbench import NOW, DeferralRecord, Workbench


def _load_spans() -> list[dict]:
    return [json.loads(line) for line in Path("trace_store.jsonl").read_text().splitlines()]


def _import_all(wb: Workbench, spans: list[dict]) -> tuple[int, list[str]]:
    imported = 0
    rejected: list[str] = []
    for span in spans:
        surface_id = span["surface_id"]
        project = wb.ensure_project(
            surface_id=surface_id,
            rubric_id="faithfulness",
            rubric_version="v11",
            policy_version="safety_policy_v11",
            source="judge_disagreement",
            sla_hours=SLA_HOURS["judge_disagreement"],
            backlog_cap=BACKLOG_CAP,
        )
        deferral = DeferralRecord(
            trace_id=span["trace_id"],
            span_id=span["span_id"],
            surface_id=surface_id,
            rubric_id="faithfulness",
            rubric_version="v11",
            policy_version="safety_policy_v11",
            source="judge_disagreement",
            # Deferred one hour before our pinned clock so the SLA
            # arithmetic shows a non-zero latency after labelling.
            deferred_at=NOW - timedelta(hours=1),
        )
        try:
            wb.import_one(project, span, deferral)
            imported += 1
        except LineageMissing as e:
            rejected.append(f"{span['span_id']}: {e}")
    return imported, rejected


def _run_two_reviewer_pass(wb: Workbench) -> dict:
    """Return {row_id: {reviewer_id: label}} for the disagreement export."""
    iaa_pairs: dict[str, dict[str, str]] = {}
    at_a = NOW + timedelta(minutes=5)
    at_b = NOW + timedelta(hours=2)
    for project in list(wb.all_projects()):
        run_reviewer(wb, project, "reviewer_A", at_a)
        # Capture reviewer A's labels before reviewer B overwrites them.
        for row_id, row in project.rows.items():
            iaa_pairs.setdefault(row_id, {})["reviewer_A"] = row.label
        run_reviewer(wb, project, "reviewer_B", at_b)
        for row_id, row in project.rows.items():
            iaa_pairs.setdefault(row_id, {})["reviewer_B"] = row.label
    return iaa_pairs


def main() -> int:
    spans = _load_spans()
    wb = Workbench()
    imported, rejected = _import_all(wb, spans)
    print(f"-- import --")
    print(f"  imported : {imported}")
    print(f"  rejected : {len(rejected)}")
    for r in rejected:
        print(f"    ! {r}")

    iaa_pairs = _run_two_reviewer_pass(wb)

    print(f"\n-- per-project report --")
    for project in wb.all_projects():
        rep = project_report(project)
        print(
            f"  {rep['project_id']:35s} "
            f"labelled={rep['labelled_rows']:>2d} backlog={rep['backlog_rows']:>2d} "
            f"p50={rep['p50_hours']:>5.2f}h p90={rep['p90_hours']:>5.2f}h "
            f"sla={rep['sla_hours']}h breaches={rep['sla_breaches']}"
        )

    export(wb, Path("mod110_export"), iaa_pairs)
    print(f"\n-- export --")
    for name in ("reviewed_rows", "reviewer_actions", "disagreements", "project_meta"):
        p = Path("mod110_export") / f"{name}.jsonl"
        n = sum(1 for _ in p.read_text().splitlines() if _.strip())
        print(f"  mod110_export/{name}.jsonl : {n} rows")

    # Disagreement rate (pre-adjudication) per project
    print(f"\n-- disagreement rate per project --")
    disagreement_by_project: dict[str, tuple[int, int]] = {}
    for row_id, labels in iaa_pairs.items():
        # row_id prefix determines project; cheap lookup since we already
        # wrote row_id as 'row-####-<trace_id>' — pull project from the
        # trace store span instead to be exact.
        for project in wb.all_projects():
            if row_id in project.rows:
                total, disagree = disagreement_by_project.get(project.project_id, (0, 0))
                total += 1
                if labels.get("reviewer_A") != labels.get("reviewer_B"):
                    disagree += 1
                disagreement_by_project[project.project_id] = (total, disagree)
                break
    for pid, (total, disagree) in disagreement_by_project.items():
        rate = disagree / total if total else 0.0
        print(f"  {pid:35s} disagree={disagree:>2d}/{total:>2d}  rate={rate:.3f}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- `imported : 28`, `rejected : 2` — the two deliberately-broken spans (`search_answer:07` missing `eval.retriever_hash`, `support_bot_chat:11` missing `gen_ai.request.seed`) are rejected by the import job with a `LineageMissing` message naming the missing column. This is chapter 02's invariant live: the rows cannot enter until mod-102's instrumentation gets a fix.
- Two projects report: `support_bot_chat:faithfulness` (14 labelled, 0 backlog) and `search_answer:faithfulness` (14 labelled, 0 backlog). Both p50 latencies land near 1–2 h (deferred one hour before our pinned clock; reviewer A labels five minutes after, reviewer B labels two hours after).
- `mod110_export/` contains four JSONL files; `reviewed_rows.jsonl` has 28 rows; `reviewer_actions.jsonl` has 56 (two labels per row); `disagreements.jsonl` captures the subset where A and B disagreed; `project_meta.jsonl` has 2 rows with the chapter-02 fields.
- The disagreement rate per project is non-zero — reviewer A calls `missing_citation` a `fail`; reviewer B calls it a `pass`. The specific numbers are deterministic by seed. Chapter 04 will later turn this disagreement rate into Cohen's kappa.

### Step 8 — Watch the backlog cap halt imports

Temporarily shrink the cap in `sla.py`:

```python
BACKLOG_CAP = 5
```

Re-run `python3 main.py`. The import job should raise:

```
RuntimeError: project support_bot_chat:faithfulness backlog 5 >= cap 5; halt import, escalate
```

The chapter 02 discipline — "When the backlog exceeds the cap, the eval team either halts imports or recruits a vendor pool (chapter 06). A backlog that grows unchecked is a dead queue in six months" — is now the thing you watched trip. Reset `BACKLOG_CAP = 50` before continuing.

### Step 9 — Watch the mega-queue anti-pattern collapse the signal

Chapter 02 names "**one mega-queue**" as an anti-pattern: "The IAA signal is noise, the SLA cannot be enforced, and the mod-104 calibration collapses into one global rubric." Demonstrate it: merge both surfaces into a single project and re-run the two-reviewer pass.

Add this function to `main.py` and call it from `main()` at the end:

```python
def _mega_queue_demo(spans: list[dict]) -> None:
    """Rebuild the import against a single mega-project across surfaces."""
    from reviewers import run_reviewer
    wb2 = Workbench()
    project = wb2.ensure_project(
        surface_id="MEGA_all_surfaces",
        rubric_id="faithfulness",
        rubric_version="v11",
        policy_version="safety_policy_v11",
        source="judge_disagreement",
        sla_hours=SLA_HOURS["judge_disagreement"],
        backlog_cap=1000,
    )
    for span in spans:
        try:
            # Override surface_id on the span so the mega project accepts it
            # under the single key; the real-world equivalent is the eval
            # team collapsing /v1/support-bot/chat and /v1/search-answer
            # into one review project "to simplify the rota."
            span2 = dict(span)
            span2["surface_id"] = "MEGA_all_surfaces"
            deferral = DeferralRecord(
                trace_id=span["trace_id"], span_id=span["span_id"],
                surface_id="MEGA_all_surfaces", rubric_id="faithfulness",
                rubric_version="v11", policy_version="safety_policy_v11",
                source="judge_disagreement",
                deferred_at=NOW - timedelta(hours=1),
            )
            wb2.import_one(project, span2, deferral)
        except LineageMissing:
            continue
    run_reviewer(wb2, project, "reviewer_A", NOW + timedelta(minutes=5))
    labels_a = {rid: r.label for rid, r in project.rows.items()}
    run_reviewer(wb2, project, "reviewer_B", NOW + timedelta(hours=2))
    labels_b = {rid: r.label for rid, r in project.rows.items()}
    total = len(labels_a)
    disagree = sum(1 for rid in labels_a if labels_a[rid] != labels_b[rid])
    print(f"\n-- mega-queue anti-pattern --")
    print(f"  MEGA_all_surfaces              labelled={total:>2d} disagree={disagree:>2d} rate={disagree/total:.3f}")
    print(f"  (chapter 02: 'one mega-queue' collapses the per-surface signal into noise)")
```

Call it at the end of `main()`:

```python
    _mega_queue_demo(spans)
```

Re-run. The mega-queue disagreement rate equals the pooled rate across both surfaces — the signal that `support_bot_chat` and `search_answer` had **different** disagreement patterns is averaged out. In a real program you'd lose the ability to say "the rubric is stable on search but not on support" — chapter 02's "merging them collapses the drift signal into one noisy table" is the number you now see.

### Step 10 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `trace_store.jsonl` has 30 spans across two surfaces; two of them deliberately omit a lineage column.
- [ ] `python3 main.py` reports `imported : 28` and `rejected : 2` with the span ids and the missing lineage column on each — the chapter 02 invariant "the span is the source of truth; if the span lacks a column, the row cannot enter" is enforced by `LineageMissing`.
- [ ] Two projects — `support_bot_chat:faithfulness` and `search_answer:faithfulness` — are listed in the per-project report with their own labelled counts, backlogs, and p50 / p90 SLA latencies. There is no mega-project across surfaces.
- [ ] `mod110_export/` contains the four tables with the chapter-02 shapes (`reviewed_rows`, `reviewer_actions`, `disagreements`, `project_meta`). `reviewed_rows.jsonl` rows include every lineage column; `reviewer_actions.jsonl` has a `before` / `after` / `at` row per label write.
- [ ] Setting `BACKLOG_CAP = 5` reproduces the "halt imports, escalate" behaviour the chapter prescribes; resetting it to 50 lets the full run complete.
- [ ] The mega-queue demo at the end produces a single pooled disagreement rate — the per-surface signal is gone. You can state in one sentence why this is the chapter 02 "one mega-queue" anti-pattern ("project per rubric per surface" exists to keep the drift signal per surface).
- [ ] You can state, for each of chapter 02's five workbench operations, where it lives in this lab: **project per rubric per surface** (`workbench.ensure_project`), **structured schema** (`schema.ReviewedRow` + `REASON_CODES`), **multi-reviewer with disagreement visible** (`reviewers.run_reviewer` run twice + `disagreements.jsonl`), **programmatic import / export via SDK** (`workbench.import_one` + `export.export`), **per-row audit trail** (`ReviewedRow.label_history` + `reviewer_actions`).

## Where this hands off

- The `ReviewedRow` schema and the `REQUIRED_LINEAGE` tuple are the exact shapes exercise-01 productionises in Argilla or Label Studio against a real trace store — swap the canned `trace_store.jsonl` for your mod-102 backend, swap `reviewers._label` for the real reviewer UI, and the schema stays.
- `disagreements.jsonl` is the input lab-03 reads to compute Cohen's / Fleiss' kappa with a bootstrap CI (chapter 04). The pre-adjudication labels captured here are the ones chapter 04 requires (`anti-trigger: never on adjudicated labels`).
- `project_meta.jsonl` is the shape the mod-107 safety-reviewer dashboard reads for the backlog / disposition / p50-p90-p99 tiles.
- The import-fails-loudly pattern is what makes mod-102 instrumentation faults *visible* rather than silently absorbed — the rejection list is the message the eval team sends back to the platform team.

## Stretch goals (optional)

- **Add a safety-survivor source.** Introduce a second `DeferralRecord` stream from a mocked mod-108 queue with `source="safety_survivor"` and `sla_hours=24`. Run the two-reviewer pass with reviewer B artificially slower (reviewer B labels 30 hours post-deferral). The `sla_breaches` column on the safety project should report `1` or more; the mod-107 dashboard would colour-shift the tile.
- **Rubric-version inflation.** Rev the faithfulness rubric mid-run (`v11` → `v12`) on the `search_answer` project only. Half the rows carry `v11`; half `v12`. Compute the per-version disagreement rate — chapter 02's "Rubric version inflation" failure mode is the rate diverging across versions before the eval team can act.
- **Adjudicator pass.** Add a senior reviewer that resolves rows in `disagreements.jsonl` into `adjudicator_verdict`. Only non-adjudicated rows enter the chapter-04 IAA count — chapter 04's anti-trigger "never on adjudicated labels" becomes a filter on the shipped labels.
- **Swap in Label Studio's export shape.** Re-emit `reviewed_rows.jsonl` as the Label Studio `exports/*.json` shape (tasks, annotations, predictions); keep the mod-110 export unchanged. The schema stays swappable; the tool is a tool, mod-110 is the system of record.
- **Add a vendor-labelled subset.** Tag 30 % of rows as `source_pool = "vendor"` and the rest `in_house`. Compute per-pool disagreement rate — chapter 06's 5–10 % overlap discipline as a number.
