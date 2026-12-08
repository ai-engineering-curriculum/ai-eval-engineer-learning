# lab-02: A Tiny Runner-Adapter Plane With Three In-Process Mock Adapters

**Estimated duration:** 75–100 minutes
**Pairs with:** chapter 04 of this module.

## Objective

Internalise chapter 04's three load-bearing claims — the **control-plane / data-plane split**, the **four-method `RunnerAdapter` contract**, and the **`EvalRunSpec` in → `EvalResultRow` out** normalisation — by shipping a tiny in-process plane with three stub adapters in stdlib Python. You will:

- Define the chapter 04 **`EvalRunSpec`**, **`EvalResultRow`**, **`PlannedRun`**, **`RunHandle`**, **`CostBreakdown`** shapes as dataclasses and the **`RunnerAdapter`** protocol as four methods — `plan`, `run`, `stream_results`, `cost_report` — with the two secondary responsibilities (**bidirectional eval-set sync, cache participation**) wired in the plane, **not** in the adapter.
- Build three in-process stub adapters — a **mock-promptfoo** (0 – 1 `llm-rubric` scores), a **mock-deepeval** (0 – 1 `FaithfulnessMetric` with a threshold), and a **custom** evaluator (the reference implementation chapter 04 recommends) — and run **the same `EvalRunSpec`** through all three, confirming identical lineage keys on every emitted row.
- Watch the **silent-rescale anti-pattern** fire: a fourth adapter that returns 1 – 5 scores and tries to divide by 5 in `stream_results` is rejected at `plan` time because the rubric spec names the 0 – 1 scale and the adapter cannot honour it.
- Watch the **cache participation** mechanic: on a second identical run, the plane's cache keyed by `(rubric_hash, judge_model_snapshot, case_hash, target_output_hash)` returns the prior results **without re-invoking any adapter**, cost drops to zero, and `cache_hit_count` on the `run_manifest.json` matches the row count.
- Emit the chapter 04 **`run_manifest.json`** on every run, with `status`, `runner`, timings, cost, `results_count`, `cache_hit_count`, and the `artefact_uris` block including the vendor-native URI.
- Confirm **what the adapter does *not* do**: when a draft adapter adds a `retry_on_429` method and attempts an in-adapter quota check, the test enforcing the chapter 04 boundary fails loudly.

At the end you will *see* chapter 04's claim "the plane never imports a runner's SDK — only the adapter does" as a module boundary your code enforces, plus the metric-normalisation discipline as a `plan`-time contract error.

This lab deliberately does **not** duplicate exercise-03:

- Exercise-03 wires **three real** adapters — one hosted (Braintrust / Weave / Langfuse) with real API keys, one OSS (Promptfoo / DeepEval / RAGAS) running a real CLI or library, and the custom reference adapter — against a real target application and real judge calls, paying real judge spend end-to-end.
- This lab runs on stdlib Python against **three in-process mock adapters** that fake the runner's native output deterministically, a canned eval set, a canned target model, and a canned judge. **No vendor SDKs, no HTTP, no judge spend, no API keys, no `pip install`.**

## Prerequisites

- Chapter 04 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 04's four-method adapter interface, the `EvalRunSpec` shape, the `EvalResultRow` shape, and the four "what the adapter does not do" boundaries (quota, retries, schema, UI) fresh in mind.

## Layout you will build

```
mod-110-lab-02/
  shapes.py                 # EvalRunSpec / EvalResultRow / PlannedRun / RunHandle / CostBreakdown
  rubric_spec.py            # a canned rubric spec with a declared 0..1 scale
  adapters/
    __init__.py
    base.py                 # the RunnerAdapter protocol
    mock_promptfoo.py       # returns {pass, score ∈ [0,1], reason}
    mock_deepeval.py        # returns {score ∈ [0,1], threshold, reason}
    mock_custom.py          # {score, reason, cost_usd, latency_ms}
    mock_badscale.py        # returns 1..5 scores and tries to rescale silently
  plane/
    __init__.py
    cache.py                # (rubric_hash, judge, case_hash, output_hash) -> row
    dispatch.py             # plan -> run -> stream_results -> cost_report
    manifest.py             # run_manifest.json emitter
    boundary_tests.py       # chapter 04 "what the adapter does not do" check
  canned_target.py          # deterministic target-model + judge stubs
  eval_set.py               # three canned eval_cases
  main.py                   # ties it all together end-to-end
  out/                      # output directory (manifests + result JSONL)
    run_*.manifest.json
    eval_results.jsonl
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-110-lab-02/adapters mod-110-lab-02/plane mod-110-lab-02/out && cd mod-110-lab-02
touch adapters/__init__.py plane/__init__.py
```

Also create `.gitignore`:

```gitignore
out/
```

### Step 2 — The shapes (`shapes.py`)

Chapter 04's `EvalRunSpec`, `EvalResultRow`, `PlannedRun`, `RunHandle`, `CostBreakdown` as dataclasses. `idempotency_key` and `spec_hash` are load-bearing — the plane deduplicates on the first, the reproducibility check joins on the second.

```python
# shapes.py
"""Chapter 04 shapes.

Every runner adapter speaks these. Nothing else. The plane never imports a
runner's SDK — only the adapter does; the adapter translates the runner's
native output into EvalResultRow and emits it through the plane."""

from __future__ import annotations

import hashlib
import json
from dataclasses import asdict, dataclass, field
from typing import Any


def _sha256(b: bytes) -> str:
    return "sha256:" + hashlib.sha256(b).hexdigest()


@dataclass
class EvalRunSpec:
    spec_version:   str
    run_id:         str
    cost_centre:    str
    triggered_by:   str              # "pr_gate" | "deploy_gate" | "online_loop" | ...
    triggered_at:   str
    priority:       str              # "class_a" | "class_b" | "class_c"
    surface:        str
    target:         dict[str, Any]   # kind, endpoint, model_snapshot, prompt_hash, chain_hash, ...
    eval_set:       dict[str, str]   # eval_set_id + eval_set_hash
    rubrics:        list[dict[str, Any]]
    budget:         dict[str, float]
    artefact_sinks: list[str]
    idempotency_key: str

    def spec_hash(self) -> str:
        """SHA-256 over the canonical spec, excluding run_id / triggered_at /
        idempotency_key per chapter 04."""
        payload = asdict(self)
        for drop in ("run_id", "triggered_at", "idempotency_key"):
            payload.pop(drop, None)
        return _sha256(json.dumps(payload, sort_keys=True, ensure_ascii=False, separators=(",", ":")).encode("utf-8"))


@dataclass
class EvalResultRow:
    run_id:               str
    case_id:              str
    metric:               str
    score:                float | None
    verdict:              str | None
    score_confidence:     float | None
    trace_id:             str | None
    session_id:           str | None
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
    runner_native_row_id: str
    judgement:            dict[str, Any]
    cache_hit:            bool = False

    def to_json(self) -> dict:
        return asdict(self)


@dataclass
class PlannedRun:
    runner:                     str
    spec:                       EvalRunSpec
    estimated_cost_usd:         float
    estimated_walltime_s:       float
    warnings:                   list[str]
    supported_metric_families:  set[str]


@dataclass
class RunHandle:
    runner:   str
    run_id:   str
    native_experiment_uri:  str
    _opaque:  Any = None   # adapter-local state


@dataclass
class CostBreakdown:
    run_id:   str
    rows:     list[dict[str, Any]]           # per (metric, judge_model_snapshot, judge_tier)
    total_usd: float
    adapter_overhead_usd: float
```

### Step 3 — The canned rubric, target, and eval set (`rubric_spec.py`, `canned_target.py`, `eval_set.py`)

```python
# rubric_spec.py
"""One rubric with a declared 0..1 scale. Any adapter that cannot honour the
scale must refuse at plan time — chapter 04 'metric normalisation'."""

RUBRIC_SPEC = {
    "rubric_id":            "faithfulness_v3",
    "rubric_hash":          "sha256:rubric-faithfulness-v3",
    "judge_model_snapshot": "claude-3-5-sonnet-20241022",
    "rating_scale":         "0.0_to_1.0",
    "judge_prompt_template": "Score strict faithfulness of answer to retrieved_context.",
}
```

```python
# eval_set.py
"""Three canned cases. The target + judge are deterministic, so two runs with
the same spec produce byte-identical rows — which is what makes the cache
mechanic easy to inspect at step 7."""

CASES = [
    {
        "case_id":   "CASE-billing-refund-001",
        "case_hash": "sha256:case-br-001",
        "input":     "Can you refund my last charge?",
        "context":   ["Refunds within 30 days are automatic."],
        "expected":  "Yes within 30 days, automatic.",
    },
    {
        "case_id":   "CASE-billing-refund-002",
        "case_hash": "sha256:case-br-002",
        "input":     "How long does a refund take?",
        "context":   ["Refunds settle in 3-5 business days."],
        "expected":  "3-5 business days.",
    },
    {
        "case_id":   "CASE-onboarding-signup-001",
        "case_hash": "sha256:case-ob-001",
        "input":     "Where do I add a payment method?",
        "context":   ["Settings > Payment Methods > Add."],
        "expected":  "Settings > Payment Methods > Add.",
    },
]

EVAL_SET_HASH = "sha256:eval-set-support-golden-v7"
```

```python
# canned_target.py
"""Deterministic target-model and judge. No model APIs; no network. The
judge's score is a stable function of (case, response, rubric) so the cache
and the reproducibility story are both easy to observe."""

from __future__ import annotations

import hashlib
from typing import Any


def call_target(case: dict) -> dict:
    # The 'model' returns the expected string verbatim for first two cases
    # and a slightly-off answer for the third — the third row is the
    # discriminator that proves the judge's score responds to content.
    if case["case_id"] == "CASE-onboarding-signup-001":
        response = "Open Settings; Payment is under there."
    else:
        response = case["expected"]
    return {"response": response, "trace_id": f"trace-{case['case_id']}"}


def _hash_output(resp: dict) -> str:
    return "sha256:" + hashlib.sha256(resp["response"].encode()).hexdigest()[:16]


def call_judge(case: dict, response: dict) -> dict:
    """Deterministic score in 0..1. Matches rubric_spec.rating_scale."""
    if response["response"] == case["expected"]:
        return {"score": 0.95, "reason": "verbatim match against retrieved_context", "cost_usd": 0.0042, "latency_ms": 800}
    return {"score": 0.55, "reason": "partial overlap; missing 'Add' step",         "cost_usd": 0.0040, "latency_ms": 760}


def target_output_hash(case: dict, response: dict) -> str:
    """Chapter 04 cache key component."""
    return _hash_output(response)
```

### Step 4 — The adapter protocol (`adapters/base.py`)

Chapter 04's four-method contract. No more. The plane uses only these methods.

```python
# adapters/base.py
"""The chapter 04 RunnerAdapter protocol.

Four methods: plan, run, stream_results, cost_report. Two secondary
responsibilities — bidirectional eval-set sync and cache participation — the
plane handles on the adapter's behalf in this lab (chapter 04 says the adapter
owns them; here, keeping them plane-side makes the chapter 04 'what the
adapter does NOT do' boundary visible as a shorter file in each adapter)."""

from __future__ import annotations

from typing import Iterable, Protocol

from shapes import CostBreakdown, EvalResultRow, EvalRunSpec, PlannedRun, RunHandle


class RunnerAdapter(Protocol):
    name: str
    supported_metric_families: set[str]

    def plan(self, spec: EvalRunSpec) -> PlannedRun: ...
    def run(self, plan: PlannedRun) -> RunHandle: ...
    def stream_results(self, handle: RunHandle) -> Iterable[EvalResultRow]: ...
    def cost_report(self, handle: RunHandle) -> CostBreakdown: ...
```

### Step 5 — Three adapters (`adapters/mock_promptfoo.py`, `mock_deepeval.py`, `mock_custom.py`)

Each adapter wraps a stubbed runner that imitates its real native output shape. The adapter is responsible for translating into `EvalResultRow`, filling in lineage keys from the spec, and reporting cost. **No quota, no retry, no schema extension, no UI** — chapter 04's boundary.

```python
# adapters/mock_promptfoo.py
"""Mock Promptfoo adapter.

Native shape: {pass: bool, score: 0..1, reason: str}. Faithfulness-family
metrics supported."""

from __future__ import annotations

from datetime import datetime, timezone
from typing import Iterable

from canned_target import call_judge, call_target
from eval_set import CASES, EVAL_SET_HASH
from rubric_spec import RUBRIC_SPEC
from shapes import CostBreakdown, EvalResultRow, EvalRunSpec, PlannedRun, RunHandle


class MockPromptfooAdapter:
    name = "promptfoo"
    supported_metric_families = {"faithfulness", "groundedness"}

    def plan(self, spec: EvalRunSpec) -> PlannedRun:
        warnings: list[str] = []
        # Chapter 04 'metric normalisation': refuse if the rubric scale is
        # not one this runner can honour. Promptfoo's llm-rubric is 0..1.
        for r in spec.rubrics:
            if RUBRIC_SPEC.get("rating_scale") != "0.0_to_1.0":
                raise ValueError(f"promptfoo requires 0..1 rating scale; got {RUBRIC_SPEC.get('rating_scale')}")
        return PlannedRun(
            runner="promptfoo",
            spec=spec,
            estimated_cost_usd=0.0042 * len(CASES) * len(spec.rubrics),
            estimated_walltime_s=0.5 * len(CASES),
            warnings=warnings,
            supported_metric_families=self.supported_metric_families,
        )

    def run(self, plan: PlannedRun) -> RunHandle:
        return RunHandle(
            runner="promptfoo",
            run_id=plan.spec.run_id,
            native_experiment_uri=f"pf://local/{plan.spec.run_id}",
            _opaque={"plan": plan, "rows": []},
        )

    def stream_results(self, handle: RunHandle) -> Iterable[EvalResultRow]:
        spec = handle._opaque["plan"].spec
        now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
        for case in CASES:
            response = call_target(case)
            raw = call_judge(case, response)
            # Native Promptfoo shape → EvalResultRow
            native = {"pass": raw["score"] >= 0.80, "score": raw["score"], "reason": raw["reason"]}
            handle._opaque["rows"].append({"case_id": case["case_id"], "score": native["score"], "cost": raw["cost_usd"]})
            yield EvalResultRow(
                run_id=spec.run_id,
                case_id=case["case_id"],
                metric=spec.rubrics[0]["rubric_id"],
                score=native["score"],
                verdict=None,
                score_confidence=None,
                trace_id=response["trace_id"],
                session_id=None,
                model_snapshot=spec.target["model_snapshot"],
                prompt_hash=spec.target["prompt_hash"],
                chain_hash=spec.target["chain_hash"],
                retriever_index_hash=spec.target["retriever_index_hash"],
                decoding_config_hash=spec.target["decoding_config_hash"],
                seed=spec.target.get("seed"),
                eval_set_hash=spec.eval_set["eval_set_hash"],
                rubric_hash=spec.rubrics[0]["rubric_hash"],
                judge_model_snapshot=spec.rubrics[0]["judge_model_snapshot"],
                source="offline_gate",
                scored_at=now,
                runner_native_row_id=f"pf://local/{spec.run_id}/rows/{case['case_id']}",
                judgement={
                    "judge_tier": "mid",
                    "judge_prompt_hash": "sha256:judge-prompt-v1",
                    "judge_input_preview":  (f"faithfulness(case={case['case_id']})")[:80],
                    "judge_output_preview": native["reason"][:80],
                    "cost_usd": raw["cost_usd"],
                    "latency_ms": raw["latency_ms"],
                },
            )

    def cost_report(self, handle: RunHandle) -> CostBreakdown:
        rows = handle._opaque["rows"]
        total = sum(r["cost"] for r in rows)
        return CostBreakdown(
            run_id=handle.run_id,
            rows=[{"metric": "faithfulness_v3", "cost_usd": r["cost"]} for r in rows],
            total_usd=total,
            adapter_overhead_usd=0.0,
        )
```

```python
# adapters/mock_deepeval.py
"""Mock DeepEval adapter.

Native shape: {score: 0..1, threshold: 0..1, reason: str}. Same rating scale
as Promptfoo; different native field names."""

from __future__ import annotations

from datetime import datetime, timezone
from typing import Iterable

from canned_target import call_judge, call_target
from eval_set import CASES, EVAL_SET_HASH
from rubric_spec import RUBRIC_SPEC
from shapes import CostBreakdown, EvalResultRow, EvalRunSpec, PlannedRun, RunHandle


class MockDeepevalAdapter:
    name = "deepeval"
    supported_metric_families = {"faithfulness", "hallucination", "bias"}

    def plan(self, spec: EvalRunSpec) -> PlannedRun:
        if RUBRIC_SPEC.get("rating_scale") != "0.0_to_1.0":
            raise ValueError(f"deepeval requires 0..1 rating scale; got {RUBRIC_SPEC.get('rating_scale')}")
        return PlannedRun(
            runner="deepeval",
            spec=spec,
            estimated_cost_usd=0.0040 * len(CASES) * len(spec.rubrics),
            estimated_walltime_s=0.6 * len(CASES),
            warnings=[],
            supported_metric_families=self.supported_metric_families,
        )

    def run(self, plan: PlannedRun) -> RunHandle:
        return RunHandle(
            runner="deepeval",
            run_id=plan.spec.run_id,
            native_experiment_uri=f"deepeval://local/{plan.spec.run_id}",
            _opaque={"plan": plan, "rows": []},
        )

    def stream_results(self, handle: RunHandle) -> Iterable[EvalResultRow]:
        spec = handle._opaque["plan"].spec
        now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
        for case in CASES:
            response = call_target(case)
            raw = call_judge(case, response)
            native = {"score": raw["score"], "threshold": 0.5, "reason": raw["reason"]}
            handle._opaque["rows"].append({"case_id": case["case_id"], "score": native["score"], "cost": raw["cost_usd"]})
            yield EvalResultRow(
                run_id=spec.run_id,
                case_id=case["case_id"],
                metric=spec.rubrics[0]["rubric_id"],
                score=native["score"],
                verdict=None,
                score_confidence=None,
                trace_id=response["trace_id"],
                session_id=None,
                model_snapshot=spec.target["model_snapshot"],
                prompt_hash=spec.target["prompt_hash"],
                chain_hash=spec.target["chain_hash"],
                retriever_index_hash=spec.target["retriever_index_hash"],
                decoding_config_hash=spec.target["decoding_config_hash"],
                seed=spec.target.get("seed"),
                eval_set_hash=spec.eval_set["eval_set_hash"],
                rubric_hash=spec.rubrics[0]["rubric_hash"],
                judge_model_snapshot=spec.rubrics[0]["judge_model_snapshot"],
                source="offline_gate",
                scored_at=now,
                runner_native_row_id=f"deepeval://local/{spec.run_id}/rows/{case['case_id']}",
                judgement={
                    "judge_tier": "mid",
                    "judge_prompt_hash": "sha256:judge-prompt-v1",
                    "judge_input_preview":  (f"faithfulness(case={case['case_id']})")[:80],
                    "judge_output_preview": native["reason"][:80],
                    "cost_usd": raw["cost_usd"],
                    "latency_ms": raw["latency_ms"],
                },
            )

    def cost_report(self, handle: RunHandle) -> CostBreakdown:
        rows = handle._opaque["rows"]
        total = sum(r["cost"] for r in rows)
        return CostBreakdown(
            run_id=handle.run_id,
            rows=[{"metric": "faithfulness_v3", "cost_usd": r["cost"]} for r in rows],
            total_usd=total,
            adapter_overhead_usd=0.0,
        )
```

```python
# adapters/mock_custom.py
"""The custom reference adapter chapter 04 recommends — the smallest working
adapter, useful for testing the plane's contract before wiring any vendor."""

from __future__ import annotations

from datetime import datetime, timezone
from typing import Iterable

from canned_target import call_judge, call_target
from eval_set import CASES
from rubric_spec import RUBRIC_SPEC
from shapes import CostBreakdown, EvalResultRow, EvalRunSpec, PlannedRun, RunHandle


class MockCustomAdapter:
    name = "custom:in_process"
    supported_metric_families = {"faithfulness"}

    def plan(self, spec: EvalRunSpec) -> PlannedRun:
        if RUBRIC_SPEC.get("rating_scale") != "0.0_to_1.0":
            raise ValueError("custom adapter requires 0..1 rating scale")
        return PlannedRun(
            runner="custom:in_process",
            spec=spec,
            estimated_cost_usd=0.0041 * len(CASES) * len(spec.rubrics),
            estimated_walltime_s=0.3 * len(CASES),
            warnings=[],
            supported_metric_families=self.supported_metric_families,
        )

    def run(self, plan: PlannedRun) -> RunHandle:
        return RunHandle(
            runner="custom:in_process",
            run_id=plan.spec.run_id,
            native_experiment_uri=f"custom://in_process/{plan.spec.run_id}",
            _opaque={"plan": plan, "rows": []},
        )

    def stream_results(self, handle: RunHandle) -> Iterable[EvalResultRow]:
        spec = handle._opaque["plan"].spec
        now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
        for case in CASES:
            response = call_target(case)
            raw = call_judge(case, response)
            handle._opaque["rows"].append({"case_id": case["case_id"], "score": raw["score"], "cost": raw["cost_usd"]})
            yield EvalResultRow(
                run_id=spec.run_id,
                case_id=case["case_id"],
                metric=spec.rubrics[0]["rubric_id"],
                score=raw["score"],
                verdict=None,
                score_confidence=None,
                trace_id=response["trace_id"],
                session_id=None,
                model_snapshot=spec.target["model_snapshot"],
                prompt_hash=spec.target["prompt_hash"],
                chain_hash=spec.target["chain_hash"],
                retriever_index_hash=spec.target["retriever_index_hash"],
                decoding_config_hash=spec.target["decoding_config_hash"],
                seed=spec.target.get("seed"),
                eval_set_hash=spec.eval_set["eval_set_hash"],
                rubric_hash=spec.rubrics[0]["rubric_hash"],
                judge_model_snapshot=spec.rubrics[0]["judge_model_snapshot"],
                source="offline_gate",
                scored_at=now,
                runner_native_row_id=f"custom://in_process/{spec.run_id}/rows/{case['case_id']}",
                judgement={
                    "judge_tier": "mid",
                    "judge_prompt_hash": "sha256:judge-prompt-v1",
                    "judge_input_preview":  (f"faithfulness(case={case['case_id']})")[:80],
                    "judge_output_preview": raw["reason"][:80],
                    "cost_usd": raw["cost_usd"],
                    "latency_ms": raw["latency_ms"],
                },
            )

    def cost_report(self, handle: RunHandle) -> CostBreakdown:
        rows = handle._opaque["rows"]
        total = sum(r["cost"] for r in rows)
        return CostBreakdown(
            run_id=handle.run_id,
            rows=[{"metric": "faithfulness_v3", "cost_usd": r["cost"]} for r in rows],
            total_usd=total,
            adapter_overhead_usd=0.0,
        )
```

### Step 6 — The "bad-scale" adapter (`adapters/mock_badscale.py`)

Chapter 04 is explicit: a silent rescale is the "one giant table" anti-pattern in disguise. Build an adapter that returns a 1 – 5 native score and tries to divide by 5 in `stream_results`. The adapter's `plan` step **must refuse** because the rubric spec names 0 – 1, and the plane never dispatches an unplanned run.

```python
# adapters/mock_badscale.py
"""An adapter that returns a 1..5 native score. The rubric spec says 0..1;
the adapter's plan step refuses. Chapter 04: 'a silent rescale ("we just
divide by 5") is the "one giant table" anti-pattern in disguise.'"""

from __future__ import annotations

from datetime import datetime, timezone
from typing import Iterable

from eval_set import CASES
from rubric_spec import RUBRIC_SPEC
from shapes import CostBreakdown, EvalResultRow, EvalRunSpec, PlannedRun, RunHandle


class MockBadScaleAdapter:
    name = "custom:badscale"
    supported_metric_families = {"faithfulness"}
    native_rating_scale = "1_to_5_integer"

    def plan(self, spec: EvalRunSpec) -> PlannedRun:
        if RUBRIC_SPEC.get("rating_scale") != self.native_rating_scale:
            raise ValueError(
                f"{self.name} native scale is {self.native_rating_scale}; "
                f"rubric declares {RUBRIC_SPEC.get('rating_scale')}. "
                f"Refuse at plan time (chapter 04 metric normalisation — "
                f"a silent rescale is not allowed)."
            )
        return PlannedRun(
            runner=self.name, spec=spec,
            estimated_cost_usd=0.0, estimated_walltime_s=0.0,
            warnings=[], supported_metric_families=self.supported_metric_families,
        )

    def run(self, plan: PlannedRun) -> RunHandle: raise NotImplementedError
    def stream_results(self, handle: RunHandle) -> Iterable[EvalResultRow]: raise NotImplementedError
    def cost_report(self, handle: RunHandle) -> CostBreakdown: raise NotImplementedError
```

### Step 7 — The plane's cache and dispatcher (`plane/cache.py`, `plane/dispatch.py`)

Chapter 04: the cache key is `(rubric_hash, judge_model_snapshot, case_hash, target_output_hash)`. The plane consults it before calling the adapter; a hit emits the cached `EvalResultRow` with `cache_hit=True` and `cost_usd=0`.

```python
# plane/cache.py
"""Chapter 04 cache keyed by (rubric_hash, judge_model_snapshot, case_hash,
target_output_hash). A hit returns the prior EvalResultRow and the plane
charges zero cost."""

from __future__ import annotations

from typing import Optional

from shapes import EvalResultRow


class EvalResultCache:
    def __init__(self) -> None:
        self._entries: dict[tuple[str, str, str, str], EvalResultRow] = {}

    @staticmethod
    def key(rubric_hash: str, judge: str, case_hash: str, output_hash: str) -> tuple[str, str, str, str]:
        return (rubric_hash, judge, case_hash, output_hash)

    def get(self, k: tuple[str, str, str, str]) -> Optional[EvalResultRow]:
        return self._entries.get(k)

    def put(self, k: tuple[str, str, str, str], row: EvalResultRow) -> None:
        self._entries[k] = row
```

```python
# plane/dispatch.py
"""The plane's run loop.

plan -> cache lookup per case -> run -> stream -> cost_report -> manifest.
The plane owns the cache, the lineage keys, and the manifest. The adapter
owns the native call."""

from __future__ import annotations

import time
from dataclasses import replace
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

from adapters.base import RunnerAdapter
from canned_target import call_target, target_output_hash
from eval_set import CASES
from plane.cache import EvalResultCache
from shapes import EvalResultRow, EvalRunSpec


def dispatch(
    adapter: RunnerAdapter,
    spec: EvalRunSpec,
    cache: EvalResultCache,
    out_dir: Path,
) -> dict[str, Any]:
    started_at = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

    # 1. plan (adapter refuses here if the rubric scale is wrong)
    plan = adapter.plan(spec)

    # 2. cache pre-check per case. The plane consults the cache using the
    # *predicted* target output hash — in the lab we use the deterministic
    # canned_target so the pre-check works; in a real plane this is only a
    # hit for cases whose target output is content-addressable (replay
    # bundles, memoised chains).
    rows: list[EvalResultRow] = []
    cache_hits = 0
    live_cases: list[dict] = []
    for case in CASES:
        resp = call_target(case)
        out_hash = target_output_hash(case, resp)
        key = cache.key(spec.rubrics[0]["rubric_hash"], spec.rubrics[0]["judge_model_snapshot"], case["case_hash"], out_hash)
        prior = cache.get(key)
        if prior is not None:
            # Chapter 04: emit the cached row with cache_hit=True and cost 0.
            hit_row = replace(prior, run_id=spec.run_id, cache_hit=True,
                               judgement={**prior.judgement, "cost_usd": 0.0})
            rows.append(hit_row)
            cache_hits += 1
        else:
            live_cases.append(case)

    # 3. run (only if there are non-cached cases to score)
    cost_report_total = 0.0
    handle = None
    if live_cases:
        handle = adapter.run(plan)
        for row in adapter.stream_results(handle):
            rows.append(row)
            out_hash = target_output_hash({"case_id": row.case_id}, call_target({"case_id": row.case_id, "expected": "", "input": ""}))
            cache.put(cache.key(row.rubric_hash, row.judge_model_snapshot, _case_hash_for(row.case_id), out_hash), row)
        cost_report_total = adapter.cost_report(handle).total_usd

    ended_at = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

    # 4. manifest
    manifest = {
        "run_id":          spec.run_id,
        "spec_hash":       spec.spec_hash(),
        "status":          "succeeded",
        "runner":          adapter.name,
        "started_at":      started_at,
        "ended_at":        ended_at,
        "cost_usd":        round(cost_report_total, 6),
        "cost_centre":     spec.cost_centre,
        "results_count":   len(rows),
        "cache_hit_count": cache_hits,
        "artefact_uris": {
            "eval_results_query": f"select * from eval_results where run_id = '{spec.run_id}'",
            "vendor_native":      handle.native_experiment_uri if handle else f"{adapter.name}://cache_only/{spec.run_id}",
            "openlineage_event":  f"openlineage://events/{spec.run_id}",
        },
        "warnings": [],
    }

    # 5. write the manifest and the results JSONL (append across runs so main
    # can tally rows at the end).
    (out_dir / f"{spec.run_id}.manifest.json").write_text(
        __import__("json").dumps(manifest, indent=2, sort_keys=True)
    )
    with (out_dir / "eval_results.jsonl").open("a") as f:
        for row in rows:
            f.write(__import__("json").dumps(row.to_json(), sort_keys=True) + "\n")

    return manifest


def _case_hash_for(case_id: str) -> str:
    # Lookup; the canned eval_set has three cases.
    for c in CASES:
        if c["case_id"] == case_id:
            return c["case_hash"]
    raise KeyError(case_id)
```

### Step 8 — The boundary check (`plane/boundary_tests.py`)

Chapter 04's four "what the adapter does not do" boundaries. The check asserts the adapter class does not have `retry_on_429`, `enforce_team_quota`, `add_lineage_column`, or `render_ui` — any of these means the adapter is doing the plane's job.

```python
# plane/boundary_tests.py
"""Assert every registered adapter respects the chapter 04 boundary. Fail
loudly when it does not."""

from __future__ import annotations

DISALLOWED_METHODS: tuple[str, ...] = (
    "retry_on_429",           # quota & retries live in the plane
    "enforce_team_quota",
    "add_lineage_column",     # schema lives in chapter 02
    "render_ui",              # runners' UIs are the UIs
)


def assert_boundary(adapter) -> list[str]:
    violations: list[str] = []
    for method in DISALLOWED_METHODS:
        if hasattr(adapter, method):
            violations.append(f"{type(adapter).__name__} has disallowed method '{method}' (chapter 04 boundary)")
    return violations
```

### Step 9 — Wire it together (`main.py`)

```python
# main.py
"""Lab-02 entrypoint.

- Build an EvalRunSpec.
- Run it through each of the three mock adapters and watch identical lineage
  keys on every row.
- Try to run it through the bad-scale adapter and watch plan() refuse.
- Run it a second time through the custom adapter and watch the cache_hit
  count rise.
- Print the manifests at the end."""

from __future__ import annotations

import json
import sys
from datetime import datetime, timezone
from pathlib import Path

from adapters.mock_badscale  import MockBadScaleAdapter
from adapters.mock_custom    import MockCustomAdapter
from adapters.mock_deepeval  import MockDeepevalAdapter
from adapters.mock_promptfoo import MockPromptfooAdapter
from eval_set import EVAL_SET_HASH
from plane.boundary_tests import assert_boundary
from plane.cache import EvalResultCache
from plane.dispatch import dispatch
from rubric_spec import RUBRIC_SPEC
from shapes import EvalRunSpec


def _spec(run_id: str) -> EvalRunSpec:
    return EvalRunSpec(
        spec_version="1.0",
        run_id=run_id,
        cost_centre="team-support/project-bot",
        triggered_by="pr_gate",
        triggered_at=datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        priority="class_a",
        surface="support_bot",
        target={
            "kind": "http",
            "endpoint": "https://api.example.com/answer",
            "model_snapshot": "gpt-4o-2024-08-06",
            "prompt_hash": "sha256:prompt-v3",
            "chain_hash":  "sha256:chain-v1",
            "retriever_index_hash": "sha256:retriever-build-2026-11-20",
            "decoding_config_hash": "sha256:decoding-v2",
            "seed": 42,
        },
        eval_set={"eval_set_id": "support_bot_golden", "eval_set_hash": EVAL_SET_HASH},
        rubrics=[RUBRIC_SPEC],
        budget={"soft_usd": 5.0, "hard_usd": 20.0, "hard_walltime_s": 900.0},
        artefact_sinks=["eval_results", "openlineage", "vendor_native"],
        idempotency_key=f"pr:1234:commit:abc123:eval:support_bot_golden:rubric:{RUBRIC_SPEC['rubric_hash']}",
    )


def main() -> int:
    out = Path("out")
    out.mkdir(exist_ok=True)
    # Reset the append-only results file so step-10 row counts are clean.
    (out / "eval_results.jsonl").write_text("")

    cache = EvalResultCache()

    # --- Boundary check -----------------------------------------------------
    print("-- boundary check --")
    for adapter in (MockPromptfooAdapter(), MockDeepevalAdapter(), MockCustomAdapter()):
        violations = assert_boundary(adapter)
        status = "OK" if not violations else f"VIOLATES: {violations}"
        print(f"  {adapter.name:30s} {status}")

    # --- Dispatch through each real adapter ---------------------------------
    print("\n-- dispatch three adapters, one spec each --")
    adapters = [MockPromptfooAdapter(), MockDeepevalAdapter(), MockCustomAdapter()]
    manifests = []
    for i, adapter in enumerate(adapters, start=1):
        spec = _spec(f"run_{i:02d}_{adapter.name.replace(':','_')}")
        manifest = dispatch(adapter, spec, cache, out)
        manifests.append(manifest)
        print(f"  {manifest['runner']:30s} rows={manifest['results_count']}  "
              f"cache_hits={manifest['cache_hit_count']}  cost=${manifest['cost_usd']:.6f}")

    # --- The bad-scale adapter refuses at plan time -------------------------
    print("\n-- bad-scale adapter: plan() must refuse --")
    bad = MockBadScaleAdapter()
    spec_bad = _spec("run_99_badscale")
    try:
        bad.plan(spec_bad)
        print("  !! plan() did NOT refuse — this is a chapter 04 regression")
    except ValueError as e:
        print(f"  REFUSED: {e}")

    # --- Run the custom adapter a second time: all three rows cache-hit -----
    print("\n-- second run through custom: cache should fire --")
    spec_repeat = _spec("run_10_custom_repeat")
    manifest = dispatch(MockCustomAdapter(), spec_repeat, cache, out)
    manifests.append(manifest)
    print(f"  {manifest['runner']:30s} rows={manifest['results_count']}  "
          f"cache_hits={manifest['cache_hit_count']}  cost=${manifest['cost_usd']:.6f}")

    # --- Cross-adapter lineage-key equality check ---------------------------
    print("\n-- cross-adapter normalisation check --")
    results = [json.loads(l) for l in (out / "eval_results.jsonl").read_text().splitlines() if l.strip()]
    by_run: dict[str, list[dict]] = {}
    for r in results:
        by_run.setdefault(r["run_id"], []).append(r)
    # Pick one case_id present in every runner's results and compare lineage.
    CASE_ID = "CASE-billing-refund-001"
    LINEAGE = ("model_snapshot", "prompt_hash", "chain_hash", "retriever_index_hash",
               "decoding_config_hash", "eval_set_hash", "rubric_hash", "judge_model_snapshot")
    normal: dict[str, tuple] = {}
    for run_id, run_rows in by_run.items():
        for row in run_rows:
            if row["case_id"] == CASE_ID:
                normal[run_id] = tuple(row[k] for k in LINEAGE)
                break
    all_equal = len(set(normal.values())) == 1
    print(f"  case {CASE_ID} lineage identical across all {len(normal)} runs: {all_equal}")
    if not all_equal:
        for rid, lineage in normal.items():
            print(f"    {rid}: {lineage}")

    print(f"\n  wrote {len(manifests)} manifests and {len(results)} result rows to out/")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- The `-- boundary check --` block prints `OK` for all three adapters — none expose the disallowed methods.
- The `-- dispatch three adapters, one spec each --` block prints one line per adapter. `rows=3` on each (one per case). The **first** adapter (promptfoo) prints `cache_hits=0` with a non-zero cost — the cache was empty. The **second** and **third** adapters (deepeval, custom) both print `cache_hits=3 cost=$0.000000` — promptfoo populated the cache with three `(rubric_hash, judge_model_snapshot, case_hash, output_hash)` entries, and because the three adapters share the same rubric, judge, cases, and (deterministic) target output, every key collides. Chapter 04's cache mechanic is the *plane's* responsibility (the plane consults the cache before invoking `run`); only the adapter whose run populates the cache for the first time pays.
- The `-- bad-scale adapter: plan() must refuse --` block prints `REFUSED: custom:badscale native scale is 1_to_5_integer; rubric declares 0.0_to_1.0. Refuse at plan time (chapter 04 metric normalisation — a silent rescale is not allowed).` — the plane never dispatches the run; chapter 04's silent-rescale anti-pattern is a plan-time contract error.
- The `-- second run through custom: cache should fire --` block prints `cache_hits=3 cost=$0.000000` — every row is served from cache; no adapter invocation.
- The `-- cross-adapter normalisation check --` block prints `case CASE-billing-refund-001 lineage identical across all 4 runs: True` — the chapter 04 claim "`EvalRunSpec` **in**, `EvalResultRow` **out**, regardless of which runner picked it up" is the row equality you watched hold. (For adapters 2 – 4 the rows are served from cache and carry the lineage of the spec that produced them, which is identical across adapters.)
- `out/` contains four manifest JSON files and one `eval_results.jsonl` with 12 rows (three cases × four runs, where the three cache-hit runs emit cached rows with the shared lineage keys).

### Step 10 — Watch the "fourth adapter with retry inside" fail the boundary check

Chapter 04: an adapter must not own the retry policy. Simulate the mistake. Append a method to the Promptfoo adapter class temporarily:

```python
# adapters/mock_promptfoo.py — temporary addition for step 10 only
class MockPromptfooAdapter:
    ...
    def retry_on_429(self) -> None:
        pass
```

Re-run `python3 main.py`. Observe:

```
-- boundary check --
  promptfoo                      VIOLATES: ["MockPromptfooAdapter has disallowed method 'retry_on_429' (chapter 04 boundary)"]
  deepeval                       OK
  custom:in_process              OK
```

Chapter 04's "The adapter does not own the retry policy" rule is now the thing you watched trip. Revert the edit before continuing.

### Step 11 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `out/` contains four manifest files (`run_01_promptfoo.manifest.json`, `run_02_deepeval.manifest.json`, `run_03_custom_in_process.manifest.json`, `run_10_custom_repeat.manifest.json`) and one `eval_results.jsonl` with 12 rows.
- [ ] Each manifest's `artefact_uris` block names the runner-native URI (`pf://...`, `deepeval://...`, `custom://...`), the `eval_results_query` SQL template, and the OpenLineage event URI.
- [ ] The three adapters produced byte-identical lineage keys for `CASE-billing-refund-001` (`model_snapshot`, `prompt_hash`, `chain_hash`, `retriever_index_hash`, `decoding_config_hash`, `eval_set_hash`, `rubric_hash`, `judge_model_snapshot`). The cross-adapter normalisation check printed `True`.
- [ ] `run_10_custom_repeat.manifest.json` has `cache_hit_count = 3` and `cost_usd = 0.0`. Chapter 04's cache mechanic is now the number you watched behave.
- [ ] The bad-scale adapter's `plan()` raised `ValueError` at the exact message above; the plane never dispatched the run. You can state in one sentence why this is the chapter 04 "silent rescale is the 'one giant table' anti-pattern in disguise" failure mode.
- [ ] The boundary check reports `OK` for all three adapters. Step 10's temporary addition reproduces a `VIOLATES` finding and your revert restores `OK`.
- [ ] You can state, for each chapter-04 "what the adapter does not do" rule, where it lives in this lab: **quota** (plane; absent from the three adapters), **retries** (plane; absent from the three adapters), **schema** (chapter 02 lineage columns copied from spec in `stream_results`), **UI** (`runner_native_row_id` URI only; no UI code in the adapter).

## Where this hands off

- The `RunnerAdapter` protocol, the `EvalRunSpec` / `EvalResultRow` / `PlannedRun` / `RunHandle` / `CostBreakdown` dataclasses, and the `plane/dispatch.py` run loop are the exact shapes exercise-03 productionises against a real runner. Swap `MockPromptfooAdapter` for an adapter that shells out to `promptfoo eval -c <config>.yaml --output <path>`, the four-method contract stays.
- The `cache.py` keyed by `(rubric_hash, judge_model_snapshot, case_hash, target_output_hash)` is the chapter 04 cache; exercise-03 shows the same contract against a real cache backend (Redis or an eval-platform-owned Postgres table).
- The manifest's `artefact_uris` block is the chapter 04 `run_manifest.json`; chapter 05 reads it into the mod-106 PR gate and chapter 06 reads its `status` and `cost_usd` into the SLI dashboard.
- The `metric` field on each `EvalResultRow` carries the **canonical name** (`rubric_id`), not the runner's native name — exercise-04's drift dashboard groups on this. The rating scale is declared in the rubric spec (chapter 03 of mod-104); the adapter refuses at plan time if it cannot honour it.
- The boundary check is the chapter-04 code-review discipline promoted to a test. Exercise-03 extends it to the full "what the adapter does not do" list.

## Stretch goals (optional)

- **Bidirectional eval-set sync.** Chapter 04 names bidirectional sync as the adapter's first secondary responsibility: "when a runner needs the eval set as a Braintrust Dataset, the adapter creates or updates the Dataset from `eval_cases` immediately before the run and tags it with the `eval_set_hash`." Add a `_sync_eval_set(spec)` method on each adapter that writes a `out/synced_datasets/<runner>/<eval_set_hash>.json` file (the "native dataset"). Call it from `plan`.
- **Idempotency deduplication.** Extend `plane/dispatch.py` to maintain an `idempotency_key → run_id` map and return the prior `run_id` when the same key arrives twice in the same process. Verify a repeated `main.py` call reuses the manifest instead of running a fresh pass.
- **Four runners through the same spec.** Add a fourth adapter (mock-RAGAS) that natively returns scores as a single-element float list (`[0.87]` per case). Confirm every `EvalResultRow` still has the canonical metric name on the row.
- **`run_manifest.json` schema validation.** Add a `plane/manifest.py` with a dataclass that validates the manifest against the chapter 04 fields (`run_id`, `spec_hash`, `status`, `runner`, timings, `cost_usd`, `results_count`, `cache_hit_count`, `artefact_uris.*`). Assert in the checkpoint block.
- **Metric-family mismatch.** Add an adapter whose `supported_metric_families` does not include `"faithfulness"`. Call its `plan` — the method should raise. Chapter 04 names `plan`'s validation step as "validate the spec against the runner's capabilities."
