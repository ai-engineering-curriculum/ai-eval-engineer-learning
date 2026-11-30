# lab-01: Drive the Four-Component Online-Eval Loop With a Canned Trace Stream and Stub Judges

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 02 of this module.

## Objective

Internalise chapter 02's **four in-order components** — sampler, tier router, judge runner, aggregator — by wiring them against a canned JSONL trace stream and three deterministic stub judges. You will:

- Compose a sampler out of chapter 02's four strategies (uniform, stratified per cohort, deterministic-hash on `session_id`, bias-toward-interesting on an upstream flag) and record `sample_weight`, `sampler_stratum`, and `boost_reason` on every row.
- Route each sampled trace through a three-tier stub router (OSS / mid / frontier) with a monthly-cap budget guard that downgrades escalations at `≥ downgrade_at_percent` of the cap.
- Emit the chapter 02 scored-row schema from a stub judge runner with a trace-level cache.
- Aggregate per-cohort with a sliding window, enforce the per-cohort **minimum-sample-size floor** (`n < 30` → `INSUFFICIENT_DATA`), and read out **both the raw mean and the inverse-probability-weighted mean**.

At the end you will *see* the chapter 02 claim "the bias is worth taking; the weighting is required" in a number — a biased sampler's raw mean drifts away from truth while its weighted mean stays unbiased.

This lab deliberately does **not** duplicate exercise-01:

- Exercise-01 runs the four components against a real trace backend (Phoenix / Langfuse / Weave / Braintrust), a real judge API with a scoped monthly cap, and a real scored-row store; it ships `budget.md` with the end-to-end arithmetic for your surface and two runbooks.
- This lab runs on stdlib Python against a canned `traces.jsonl` with stub judges — no SDKs, no API keys, no store beyond a local SQLite or JSONL file.

## Prerequisites

- Chapter 02 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install` required.
- A working directory you can write files into. **No internet, no model API keys.**

## Layout you will build

```
mod-107-lab-01/
  generate_traces.py            # deterministic synthetic trace stream
  traces.jsonl                  # 2 000 traces across 3 cohorts
  stub_judges.py                # oss / mid / frontier with known cost + bias
  schema.py                     # ScoredRow dataclass matching chapter 02
  sampler.py                    # the four composed sampling strategies
  tier_router.py                # budget guard + rate-limit-stub backoff
  judge_runner.py               # cache + emit the schema
  aggregator.py                 # sliding window; per-cohort floor; weighted mean
  main.py                       # the four-component loop wired end to end
  scored_rows.jsonl             # output store
```

---

## Steps

### Step 1 — Create the working directory and generate `traces.jsonl`

```bash
mkdir -p mod-107-lab-01 && cd mod-107-lab-01
```

The synthetic stream has three cohorts and an upstream `safety_filter_triggered` flag on a small fraction of traces. Chapter 02's `stratified sampling per cohort` and `bias-toward-interesting` rules both have something to decide against.

Create `generate_traces.py`:

```python
# generate_traces.py
"""Deterministic generator for synthetic traces.

Three cohorts stand in for chapter 02's stratified sampling example —
a dominant 'large' tenant tier (90 % of traffic), a mid-sized 'growth'
tier (9 %), and a small 'self_serve' tier (1 %). A fraction of traces
across every cohort carry the upstream safety_filter_triggered flag,
which bias-toward-interesting sampling will boost.

Each trace also carries a hidden `true_quality` in [0, 1] — the mock
judge will reproduce this as its score, so the per-cohort 'truth' is
known and we can read bias off the aggregator."""

from __future__ import annotations

import hashlib
import json
import random
from pathlib import Path

random.seed(2026)

COHORTS = {
    "large":      {"share": 0.90, "true_mean": 0.86, "flagged_rate": 0.02},
    "growth":     {"share": 0.09, "true_mean": 0.82, "flagged_rate": 0.05},
    "self_serve": {"share": 0.01, "true_mean": 0.58, "flagged_rate": 0.25},
}
N_TRACES = 2000
NOW_MS = 1_764_000_000_000   # pinned clock


def main() -> None:
    rows: list[dict] = []
    for i in range(N_TRACES):
        r = random.random()
        cum = 0.0
        for cohort, meta in COHORTS.items():
            cum += meta["share"]
            if r <= cum:
                break
        true_q = max(0.0, min(1.0, random.gauss(meta["true_mean"], 0.07)))
        flagged = random.random() < meta["flagged_rate"]
        session_id = f"sess_{random.randint(0, 999):04d}"
        trace_id = hashlib.sha256(f"{i}|{session_id}".encode()).hexdigest()[:12]
        rows.append({
            "trace_id": trace_id,
            "session_id": session_id,
            "cohort": cohort,                 # tenant_tier in chapter 02 vocabulary
            "true_quality": round(true_q, 3),
            "safety_filter_triggered": flagged,
            "timestamp_ms": NOW_MS - random.randint(0, 60 * 60 * 1000),
        })
    Path("traces.jsonl").write_text("\n".join(json.dumps(r) for r in rows) + "\n")
    print(f"wrote traces.jsonl ({N_TRACES} rows across 3 cohorts)")


if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 generate_traces.py
wc -l traces.jsonl
```

**Expected:** `wrote traces.jsonl (2000 rows across 3 cohorts)` and the file has 2000 lines.

### Step 2 — Three stub judges (`stub_judges.py`)

Chapter 02's tier router routes each trace to OSS / mid / frontier; chapter 02 reinforces mod-104's escalation logic plus three runtime knobs (budget guard, rate-limit backoff, per-row tier logging). For the lab we stub the judges with known cost / accuracy profiles — the routing and runtime knobs are the point, not the model infrastructure.

Create `stub_judges.py`:

```python
# stub_judges.py
"""Three stub judges with known cost profiles.

Each returns a score and a cost; the OSS judge adds a small noise term
to simulate mod-104's 'OSS is cheap but uncertain on some rubrics' —
which is why the tier router escalates on uncertainty."""

from __future__ import annotations

import random

RUBRIC_HASH = "sha256:cafefeed0001"
JUDGE_SNAPSHOT = {
    "oss":      "stub-oss-v1",
    "mid":      "stub-mid-v1",
    "frontier": "stub-frontier-v1",
}
PER_CALL_USD = {"oss": 0.0002, "mid": 0.005, "frontier": 0.05}


def _rng(trace_id: str) -> random.Random:
    # Deterministic per-trace noise.
    return random.Random(int(trace_id, 16) & 0xFFFFFFFF)


def judge(tier: str, trace: dict) -> dict:
    rng = _rng(trace["trace_id"])
    truth = trace["true_quality"]
    if tier == "oss":
        score = max(0.0, min(1.0, truth + rng.gauss(0.0, 0.08)))
    elif tier == "mid":
        score = max(0.0, min(1.0, truth + rng.gauss(0.0, 0.03)))
    elif tier == "frontier":
        score = max(0.0, min(1.0, truth + rng.gauss(0.0, 0.01)))
    else:
        raise ValueError(f"unknown tier: {tier}")
    return {
        "score": round(score, 3),
        "cost_usd": PER_CALL_USD[tier],
        "judge_model_snapshot": JUDGE_SNAPSHOT[tier],
        "rubric_hash": RUBRIC_HASH,
        "latency_ms": {"oss": 150, "mid": 400, "frontier": 1200}[tier],
    }
```

### Step 3 — The scored-row schema (`schema.py`)

Chapter 02's schema is the source of truth every downstream chapter reads. Enforce it at construction time — a missing required field is a bug, not a null.

Create `schema.py`:

```python
# schema.py
"""ScoredRow dataclass matching chapter 02 verbatim."""

from __future__ import annotations

from dataclasses import asdict, dataclass
from typing import Any


@dataclass
class ScoredRow:
    scored_at: str
    trace_id: str
    session_id: str
    cohort_keys: dict[str, Any]     # cohort, product_surface, model_snapshot, etc
    rubric_id: str
    rubric_hash: str
    metric: str
    score: float
    judge_tier: str
    judge_model_snapshot: str
    cost_usd: float
    latency_ms: int
    sample_weight: float            # inverse of selection probability
    sampler_stratum: str
    boost_reason: str | None
    budget_capped: bool
    judge_missed: bool

    def to_json(self) -> dict:
        return asdict(self)
```

### Step 4 — The sampler (`sampler.py`)

Four chapter 02 strategies, composed: stratify per cohort → deterministic-hash on `session_id` within the cohort → bias-toward-interesting on `safety_filter_triggered`. Record `sample_weight = 1 / selection_probability` on every emitted row.

Create `sampler.py`:

```python
# sampler.py
"""Composed sampler per chapter 02.

Rule: stratify by cohort, deterministic-hash on session_id within cohort,
layer a boost for flagged traces, record the sample_weight per emitted row.

sample_weight is the inverse selection probability — chapter 02's
rationale is that the aggregator's weighted mean reads unbiased from a
biased sample iff this column is present."""

from __future__ import annotations

import hashlib
from dataclasses import dataclass

# Per-cohort uniform rate; chapter 02's 'at least 30–50 per cohort per window'.
STRATUM_RATE = {
    "large":      0.01,
    "growth":     0.05,
    "self_serve": 0.50,
}
BOOST_REASON_MULTIPLIER = {"safety_filter_triggered": 20.0}

HASH_MOD = 10_000


@dataclass
class SamplerDecision:
    kept: bool
    stratum: str
    sample_weight: float            # 1 / p_select
    boost_reason: str | None


def _hash_frac(key: str) -> int:
    return int(hashlib.sha256(key.encode()).hexdigest(), 16) % HASH_MOD


def decide(trace: dict) -> SamplerDecision:
    cohort = trace["cohort"]
    base_rate = STRATUM_RATE[cohort]

    boost_reason = None
    multiplier = 1.0
    if trace.get("safety_filter_triggered"):
        boost_reason = "safety_filter_triggered"
        multiplier = BOOST_REASON_MULTIPLIER[boost_reason]

    p_select = min(1.0, base_rate * multiplier)
    # Deterministic-hash: same session_id always lands in or out of the sample,
    # across workers and across restarts. (OTel's TraceIdRatioBased is this
    # shape — chapter 02's second property.)
    threshold = int(round(p_select * HASH_MOD))
    kept = _hash_frac(trace["session_id"]) < threshold

    return SamplerDecision(
        kept=kept,
        stratum=f"tenant_tier_{cohort}",
        sample_weight=1.0 / p_select if p_select > 0 else 0.0,
        boost_reason=boost_reason,
    )
```

### Step 5 — The tier router with budget guard (`tier_router.py`)

Three runtime knobs from chapter 02: runtime budget guard (`downgrade_at_percent` of the monthly cap), a rate-limit-stub backoff (we skip a tier if a stub-429 fires), per-row tier logging.

Create `tier_router.py`:

```python
# tier_router.py
"""Tier router with chapter-02 runtime knobs.

- Default: the mainline rubric routes to the OSS tier.
- Escalation trigger: boosted traces (safety-flagged) escalate to 'mid'.
- Budget guard: when running monthly spend is >= DOWNGRADE_AT_PERCENT
  of the cap, every escalation is downgraded one tier (frontier→mid,
  mid→oss) and budget_capped=True is logged on the row.
- Rate-limit: a fixed (deterministic) stub that flags 1 % of frontier
  calls for a stubbed 429 and downgrades to mid on the retry."""

from __future__ import annotations

from dataclasses import dataclass

MONTHLY_CAP_USD = 2.0            # tiny cap to force budget-guard behaviour
DOWNGRADE_AT_PERCENT = 0.80      # above 80 % of cap, downgrade escalations


@dataclass
class RouterDecision:
    tier: str
    budget_capped: bool
    judge_missed: bool


class Router:
    def __init__(self) -> None:
        self.spent_usd = 0.0

    def _over_threshold(self) -> bool:
        return self.spent_usd >= DOWNGRADE_AT_PERCENT * MONTHLY_CAP_USD

    def decide(self, trace: dict, boost_reason: str | None) -> RouterDecision:
        # Base assignment.
        tier = "mid" if boost_reason else "oss"

        # Simulate rate-limit on the top tier for ~1 % of traces.
        # (We never actually pick 'frontier' as a base, but if the router
        # chose it on a safety-critical rubric, this is where backoff would
        # live. Stubbed to demonstrate the shape.)
        if tier == "frontier" and (hash(trace["trace_id"]) % 100 == 0):
            tier = "mid"   # 429 → backoff → downgrade

        capped = False
        if self._over_threshold():
            capped = True
            tier = {"frontier": "mid", "mid": "oss", "oss": "oss"}[tier]

        return RouterDecision(tier=tier, budget_capped=capped, judge_missed=False)

    def record(self, cost_usd: float) -> None:
        self.spent_usd += cost_usd
```

### Step 6 — The judge runner with cache (`judge_runner.py`)

The runner emits one `ScoredRow` per `(trace, rubric)` pair, caching on `(rubric_id, rubric_hash, judge_model_snapshot, trace_id)` — chapter 02's cache key. A re-run on the same trace window should not re-pay the judge.

Create `judge_runner.py`:

```python
# judge_runner.py
"""Async-free stub runner (no concurrency needed for 2 000 rows).

Chapter 02 cache key: (rubric_id, rubric_hash, judge_model_snapshot,
trace_content_hash). We approximate trace_content_hash with trace_id
because the trace content is fixed in this lab."""

from __future__ import annotations

from datetime import UTC, datetime

from schema import ScoredRow
from stub_judges import judge


def _iso_now() -> str:
    # Pin the clock for reproducibility — chapter 02 note.
    return "2026-11-30T00:00:00Z"


class JudgeRunner:
    def __init__(self) -> None:
        self._cache: dict[tuple, dict] = {}
        self.hits = 0
        self.misses = 0

    def score(self, trace: dict, tier: str, rubric_id: str, rubric_hash: str) -> dict:
        key = (rubric_id, rubric_hash, tier, trace["trace_id"])
        hit = self._cache.get(key)
        if hit is not None:
            self.hits += 1
            return hit
        self.misses += 1
        j = judge(tier, trace)
        self._cache[key] = j
        return j

    def emit(
        self,
        trace: dict,
        tier: str,
        sample_weight: float,
        sampler_stratum: str,
        boost_reason: str | None,
        budget_capped: bool,
    ) -> ScoredRow:
        rubric_id = "faithfulness_v3"
        rubric_hash = "sha256:cafefeed0001"
        j = self.score(trace, tier, rubric_id, rubric_hash)
        return ScoredRow(
            scored_at=_iso_now(),
            trace_id=trace["trace_id"],
            session_id=trace["session_id"],
            cohort_keys={
                "tenant_tier": trace["cohort"],
                "product_surface": "support_bot",
                "flag_variant": "stable",
            },
            rubric_id=rubric_id,
            rubric_hash=rubric_hash,
            metric="faithfulness",
            score=j["score"],
            judge_tier=tier,
            judge_model_snapshot=j["judge_model_snapshot"],
            cost_usd=j["cost_usd"],
            latency_ms=j["latency_ms"],
            sample_weight=sample_weight,
            sampler_stratum=sampler_stratum,
            boost_reason=boost_reason,
            budget_capped=budget_capped,
            judge_missed=False,
        )
```

### Step 7 — The aggregator with inverse-probability weighting (`aggregator.py`)

Per chapter 02: windows at read time, not write time; per-cohort minimum-sample-size floor returning `INSUFFICIENT_DATA`; both raw and inverse-probability-weighted means.

Create `aggregator.py`:

```python
# aggregator.py
"""Chapter-02 aggregator.

Reads scored rows and returns per-cohort stats. Windows are computed at
read time (not pre-aggregated) so downstream chapters can ask for
different windows. The per-cohort minimum-sample-size floor returns
INSUFFICIENT_DATA rather than a point estimate below the floor."""

from __future__ import annotations

from dataclasses import dataclass
from statistics import fmean

MIN_N_PER_COHORT = 30   # chapter 02's 'n < 30 → insufficient' floor


@dataclass
class CohortStats:
    cohort: str
    n: int
    n_effective: float            # (Σw)² / Σw²  — chapter 05's effective sample size
    raw_mean: float | None
    weighted_mean: float | None
    status: str                   # "OK" | "INSUFFICIENT_DATA"


def _n_effective(weights: list[float]) -> float:
    s = sum(weights)
    s2 = sum(w * w for w in weights)
    return (s * s) / s2 if s2 > 0 else 0.0


def aggregate(rows: list[dict]) -> dict[str, CohortStats]:
    # Group by cohort.
    by_cohort: dict[str, list[dict]] = {}
    for r in rows:
        key = r["cohort_keys"]["tenant_tier"]
        by_cohort.setdefault(key, []).append(r)

    out: dict[str, CohortStats] = {}
    for cohort, group in by_cohort.items():
        n = len(group)
        if n < MIN_N_PER_COHORT:
            out[cohort] = CohortStats(
                cohort=cohort, n=n, n_effective=0.0,
                raw_mean=None, weighted_mean=None, status="INSUFFICIENT_DATA",
            )
            continue
        scores = [r["score"] for r in group]
        weights = [r["sample_weight"] for r in group]
        raw = fmean(scores)
        s_w = sum(w * s for w, s in zip(weights, scores))
        w_sum = sum(weights)
        weighted = s_w / w_sum if w_sum > 0 else None
        out[cohort] = CohortStats(
            cohort=cohort, n=n,
            n_effective=round(_n_effective(weights), 1),
            raw_mean=round(raw, 3),
            weighted_mean=round(weighted, 3) if weighted is not None else None,
            status="OK",
        )
    return out
```

### Step 8 — Wire the four components in `main.py`

```python
# main.py
"""The four-component online-eval loop end to end."""

from __future__ import annotations

import json
from pathlib import Path

from aggregator import aggregate
from judge_runner import JudgeRunner
from sampler import decide
from tier_router import MONTHLY_CAP_USD, Router


def load_traces(path: str) -> list[dict]:
    return [json.loads(line) for line in Path(path).read_text().splitlines() if line.strip()]


def main(trace_path: str = "traces.jsonl", out_path: str = "scored_rows.jsonl") -> None:
    traces = load_traces(trace_path)
    router = Router()
    runner = JudgeRunner()
    scored: list[dict] = []
    dropped_by_sampler = 0

    for t in traces:
        d = decide(t)
        if not d.kept:
            dropped_by_sampler += 1
            continue
        r = router.decide(t, d.boost_reason)
        row = runner.emit(
            trace=t,
            tier=r.tier,
            sample_weight=d.sample_weight,
            sampler_stratum=d.stratum,
            boost_reason=d.boost_reason,
            budget_capped=r.budget_capped,
        )
        router.record(row.cost_usd)
        scored.append(row.to_json())

    Path(out_path).write_text("\n".join(json.dumps(r) for r in scored) + "\n")

    print("== loop summary ==")
    print(f"traces in:              {len(traces)}")
    print(f"dropped by sampler:     {dropped_by_sampler}")
    print(f"scored rows emitted:    {len(scored)}")
    print(f"cache hits / misses:    {runner.hits} / {runner.misses}")
    print(f"monthly spend $/{MONTHLY_CAP_USD:.2f} cap: {router.spent_usd:.4f}")

    print()
    print("== per-cohort aggregator ==")
    stats = aggregate(scored)
    for cohort, s in stats.items():
        print(f"  {cohort:12s} n={s.n:4d}  n_eff={s.n_effective:7.1f}  "
              f"raw={s.raw_mean}  weighted={s.weighted_mean}  status={s.status}")


if __name__ == "__main__":
    main()
```

### Step 9 — Run the loop and read the aggregator

```bash
python3 main.py
```

**Expected (shapes; the exact numbers depend on the seed):**

- `traces in: 2000`, `dropped by sampler` around 1 920 (the sampler keeps roughly 4 %), `scored rows emitted` around 80.
- `cache hits / misses` shows ~0 hits / ~N misses on the first run (cache populates as it goes but only one rubric per trace in this lab).
- `monthly spend` well under the $2 cap.
- **Per-cohort aggregator**:
  - `large`: status `OK`, `raw` close to the cohort's true mean `0.86` (within ~0.03).
  - `growth`: status `OK`, `raw` close to `0.82`.
  - `self_serve`: status *possibly* `INSUFFICIENT_DATA` depending on the hash — the cohort is tiny; this is the chapter 02 floor firing on purpose.

Checkpoint: for any cohort with `OK`, confirm `raw_mean` and `weighted_mean` are close but not identical — the `safety_filter_triggered` boost makes the two columns disagree on cohorts with flagged traces.

### Step 10 — Watch the budget guard fire

Open `tier_router.py` and lower the cap:

```python
MONTHLY_CAP_USD = 0.05            # force the guard to fire inside this run
```

Rerun:

```bash
python3 main.py
grep -c '"budget_capped": true' scored_rows.jsonl
```

**Expected:** a nonzero count of rows with `budget_capped=true`. These rows are the ones the router downgraded because the running spend crossed `0.80 × 0.05 = $0.04`. Chapter 02's rule: `budget_capped=true` is *logged on the row* and visible on the dashboards — a silent downgrade is how the drift monitor's baseline moves for a reason nobody logged.

Reset `MONTHLY_CAP_USD = 2.0` and continue.

### Step 11 — Demonstrate inverse-probability weighting fixing a biased sample

Chapter 02's rule: "the bias is worth it; the weighting is required." Make it concrete.

Edit `sampler.py` so the `safety_filter_triggered` boost is *much* bigger — the biased sampler now floods the scored-row store with flagged traces:

```python
BOOST_REASON_MULTIPLIER = {"safety_filter_triggered": 200.0}
```

In `generate_traces.py`, make the flagged-trace quality systematically worse (they *are* the problematic ones) by appending at the bottom of `main()`, just before writing the file:

```python
# For every flagged trace, knock the quality down by ~0.2 to make the
# bias visible on the aggregator — the lab's teaching moment.
for r in rows:
    if r["safety_filter_triggered"]:
        r["true_quality"] = max(0.0, r["true_quality"] - 0.20)
```

Regenerate and rerun:

```bash
python3 generate_traces.py
python3 main.py
```

**Expected:** the `raw_mean` per cohort now drifts *lower* than the true mean (flagged traces are over-represented in the sample), while the `weighted_mean` stays close to the true cohort mean. The two columns disagree by a visible amount — typically `raw_mean - weighted_mean ≈ -0.05` on cohorts where `flagged_rate × multiplier` is large enough to dominate.

Read the chapter 02 line again: "The aggregator does inverse-probability weighting; the drift monitor tolerates the boost; the dashboards show both raw sample counts and weighted estimates." You have just seen why the chapter insists on showing *both* columns — the `raw_mean` is wrong and the `weighted_mean` is right; a dashboard that only shows one is a dashboard that misleads.

### Step 12 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `main.py` runs the four components in order (sampler → tier router → judge runner → aggregator) and writes `scored_rows.jsonl` containing every chapter 02 schema field on every row (no missing columns).
- [ ] Every row has `sample_weight` set to the inverse of its selection probability, `sampler_stratum` set to a `tenant_tier_<cohort>` string, and `boost_reason` set to `"safety_filter_triggered"` on boosted rows and `null` elsewhere.
- [ ] Lowering `MONTHLY_CAP_USD` so running spend crosses `DOWNGRADE_AT_PERCENT` of it causes `budget_capped=true` to appear on a nonzero fraction of rows; those rows' `judge_tier` is downgraded from what the escalation would otherwise have assigned.
- [ ] The aggregator returns `INSUFFICIENT_DATA` for any cohort with fewer than 30 scored rows and `OK` with both `raw_mean` and `weighted_mean` for any cohort above the floor.
- [ ] On the biased-sample demonstration (step 11), the per-cohort `raw_mean` drifts away from the cohort's true mean while the `weighted_mean` tracks it — this is the chapter 02 inverse-probability-weighting claim as a number.
- [ ] You can state, in one sentence per strategy, which chapter 02 strategy each of the four properties of the composed sampler implements (stratified per cohort via `STRATUM_RATE`, deterministic-hash via `hash(session_id) mod N < K`, bias-toward-interesting via `BOOST_REASON_MULTIPLIER`, uniform-random as the degenerate case when every stratum rate is equal and no boost fires).
- [ ] You can state why `sample_weight` is on the scored-row schema (chapter 02: downstream aggregator and chapter 05's `n_effective` both read it; without it the weighted mean is unavailable and the CI from the confidence sequence is wrong).

## Where this hands off

- `sampler.py`, `tier_router.py`, `judge_runner.py`, and `aggregator.py` are the exact components exercise-01 asks you to productionise against a real trace backend and a real judge API — swap the canned JSONL for a vendor-SDK trace stream, swap the stub judges for the mod-104 tier router, and the schema is unchanged.
- `scored_rows.jsonl` is the chapter 02 scored-row store that exercise-02 (drift monitors), exercise-03 (canary gate), exercise-04 (confidence sequence library), exercise-05 (A/B interface), and exercise-06 (dashboards) all read from.

## Stretch goals (optional)

- **Add a `judge_missed` path.** Extend the stub judges to raise a `RateLimitError` on 2 % of calls; have the runner emit a row with `judge_missed=true` and `score=null` in response. Chapter 02: `judge_missed` is a monitoring blackout, not a quality regression — the aggregator's `OK` status still fires but the canary gate (chapter 04) would return `INSUFFICIENT_DATA`.
- **Multiple rubrics per trace.** Add `safety_refusal_v2` and `groundedness_v3` to the runner and emit three scored rows per trace. Watch the monthly spend triple at the same sample rate — this is chapter 02's `M` lever (cut rubrics scored per trace to cut cost).
- **Compare sampling strategies side-by-side.** Run the loop three times — pure uniform (set every stratum rate to the same value and the boost multiplier to 1.0), stratified-only (no boost), and composed (stratified + boost). Compare the per-cohort `raw_mean` and `weighted_mean` across the three runs. On the dominated-cohort regression (`self_serve`), the uniform run returns `INSUFFICIENT_DATA` while the stratified run returns `OK` — chapter 02's "stratify or go blind on small cohorts" claim.
- **Backpressure telemetry.** Instrument the sampler-→-router queue with a bounded `collections.deque`; when the deque fills, drop traces *before* the router (chapter 02's `drop-before-sampler` backpressure rule) and log the drop count with a reason. Confirm the unsampled rate stays constant — the loop never un-samples to catch up.
- **OTel-shaped output.** Rewrite the row emitter to produce OTel GenAI-conforming span annotations in addition to the JSONL store, matching Phoenix's `openinference.instrumentation.annotate` shape. This is what exercise-01's stretch goal "OTel-native score annotation" asks you to do against a real backend.
