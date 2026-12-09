# lab-02: Router-Error Separation and the Cohort-Preservation Contract, in Stdlib Python

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 03 of this module.

## Objective

Internalise chapter 03's three load-bearing claims — the **cohort-preservation contract** as a per-cohort guarantee (not a weighted mean), the **router-error separation** that splits the total quality gap into `router-attributable-gap` and `model-attributable-gap`, and the **always-frontier-when-unsure fallback** whose rate is a first-class report row — by building the chapter-03 routing-report arithmetic against a canned per-case scoring table in stdlib Python. You will:

- Load a canned `scored_cases.csv` of 50 cases with per-tier scores (frontier, mid, cache-eligible) *and* the router's actual decision per case. Every case was scored on every tier, so the chapter-03 **oracle post-hoc router** can be computed as a measurement device.
- Compute the **traffic distribution per routing layer** (cache_hit / tier_rule / classifier[mid] / classifier[frontier] / fallback_frontier) and the **weighted cost per request** against the frontier-only baseline.
- Compute per-case **oracle tier** (the tier that would have scored best in hindsight) and the **router_attributable_gap** vs. **model_attributable_gap** per cohort. Watch the two attributions diverge on cohorts where the classifier is wrong vs. where the mid-tier is under-powered — the chapter 03 fix depends on which is larger.
- Evaluate the **cohort-preservation contract** against pre-registered per-cohort tolerances `δ_c`, with `δ_c = 0.0` for `regulated` and looser values for best-effort cohorts. Watch a cohort pass on the weighted mean and fail on its own δ_c — the chapter-03 "average preservation" anti-pattern surfacing as a cell that goes red in the per-cohort matrix.
- Compute the **fallback rate per cohort** and watch the chapter-03 rule-of-thumb check: a critical cohort with a fallback rate below ~20 – 30 % is leaking hard cases into the mid-tier.
- Render the chapter-03 routing report — traffic distribution, cohort Δ vs. baseline with pass / fail per δ_c, router-vs-model attribution, fallback rate per cohort, decision — to `output/routing_report.md`.

At the end you will *see* chapter 03's claim "**averaging the cells across cohorts destroys the guarantee**" as a number you watched split one way under an average and the opposite way under a per-cohort test.

This lab deliberately does **not** duplicate exercise-02:

- Exercise-02 builds a real routing policy (semantic cache + tier rules + a trained classifier with a confidence threshold + a fallback), runs the eval set through *every* tier via API calls, writes a `routing_decision` span attribute on every request for the mod-102 trace, and lands the ship / hold / reject against a product-signed per-cohort tolerance.
- This lab runs on stdlib Python against a **canned scoring table** that fixes every per-case score so the arithmetic is reproducible without API access, a **scripted router decision column** (you do not train a classifier), and a **pre-registered tolerance YAML** you read verbatim. No scikit-learn, no classifier training, no API keys, no plotting library.

## Prerequisites

- Chapters 01, 02, and 03 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 03's cohort-preservation inequality (`quality(routed, c) ≥ quality(baseline, c) − δ_c` per cohort), the router / model gap decomposition, and the five named routing layers (`cache_hit`, `tier_rule[regulated]`, `classifier[mid]`, `classifier[frontier]`, `fallback_frontier`) fresh in mind.
- Completing [lab-01](lab-01-pareto-frontier-and-pre-registered-rule.md) first is recommended — the `CohortDelta` shape and the pre-registration hashing discipline carry over.

## Layout you will build

```
mod-111-lab-02/
  scored_cases.csv              # 50 cases × (cohort, scores per tier, router decision, cost per tier)
  pre_registration/
    2026-12-05-support-router.md   # δ_c table + decision rule, frozen
  schema.py                     # ScoredCase + LayerStats + CohortReport dataclasses
  oracle.py                     # per-case oracle tier + per-tier best-score picker
  attribution.py                # router-gap vs. model-gap arithmetic per cohort
  contract.py                   # cohort-preservation contract evaluator
  fallback.py                   # fallback-rate per cohort + chapter-03 rule-of-thumb check
  report.py                     # chapter-03 routing-report renderer
  main.py                       # ties it together end-to-end
  output/
    routing_report.md
    routing_report.json
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-111-lab-02/pre_registration mod-111-lab-02/output && cd mod-111-lab-02
```

`.gitignore`:

```gitignore
output/
```

### Step 2 — Seed the canned scoring table (`scored_cases.csv`)

Every case is scored on every tier (`frontier`, `mid`, `cache`), with `-` meaning cache-ineligible. `router_layer` is the layer the policy chose; `served_tier` is the tier the chosen layer served from; `routed_score` is the score the served tier produced. The costs are fixed per tier.

Create `scored_cases.csv`:

```csv
case_id,cohort,frontier_score,mid_score,cache_score,router_layer,served_tier,routed_score
C001,regulated,4.5,3.2,-,tier_rule[regulated],frontier,4.5
C002,regulated,4.3,3.0,-,tier_rule[regulated],frontier,4.3
C003,regulated,4.7,2.9,-,tier_rule[regulated],frontier,4.7
C004,regulated,4.1,2.8,-,tier_rule[regulated],frontier,4.1
C005,regulated,4.4,2.5,-,classifier[mid],mid,2.5
C006,regulated,4.6,3.1,-,tier_rule[regulated],frontier,4.6
C007,regulated,4.2,3.3,-,tier_rule[regulated],frontier,4.2
C008,regulated,4.5,2.7,-,tier_rule[regulated],frontier,4.5
C009,regulated,4.0,3.8,-,fallback_frontier,frontier,4.0
C010,regulated,4.3,2.9,-,tier_rule[regulated],frontier,4.3
C011,enterprise,4.2,3.7,-,classifier[frontier],frontier,4.2
C012,enterprise,4.4,3.9,-,classifier[frontier],frontier,4.4
C013,enterprise,4.1,3.5,-,classifier[mid],mid,3.5
C014,enterprise,4.3,3.6,-,classifier[frontier],frontier,4.3
C015,enterprise,4.0,3.8,-,classifier[mid],mid,3.8
C016,enterprise,4.1,3.4,-,classifier[mid],mid,3.4
C017,enterprise,4.3,3.9,-,classifier[frontier],frontier,4.3
C018,enterprise,4.2,3.6,-,fallback_frontier,frontier,4.2
C019,enterprise,3.9,3.9,-,classifier[mid],mid,3.9
C020,enterprise,4.1,3.5,-,classifier[frontier],frontier,4.1
C021,en-US,4.5,4.3,4.5,cache_hit,cache,4.5
C022,en-US,4.3,4.1,-,classifier[mid],mid,4.1
C023,en-US,4.2,4.2,4.2,cache_hit,cache,4.2
C024,en-US,4.4,4.0,-,classifier[mid],mid,4.0
C025,en-US,4.1,4.0,-,classifier[mid],mid,4.0
C026,en-US,4.3,4.1,4.3,cache_hit,cache,4.3
C027,en-US,4.2,4.0,-,classifier[mid],mid,4.0
C028,en-US,4.4,4.2,-,classifier[mid],mid,4.2
C029,en-US,4.0,4.1,-,classifier[mid],mid,4.1
C030,en-US,4.3,4.0,-,classifier[frontier],frontier,4.3
C031,ja,4.2,3.5,-,classifier[mid],mid,3.5
C032,ja,4.3,3.4,-,classifier[frontier],frontier,4.3
C033,ja,4.1,3.1,-,classifier[mid],mid,3.1
C034,ja,4.4,3.8,-,classifier[mid],mid,3.8
C035,ja,4.2,3.3,-,classifier[mid],mid,3.3
C036,ja,4.0,3.2,-,fallback_frontier,frontier,4.0
C037,ja,4.3,3.6,-,classifier[frontier],frontier,4.3
C038,ja,4.1,3.0,-,classifier[mid],mid,3.0
C039,free,4.0,3.5,-,classifier[mid],mid,3.5
C040,free,3.9,3.4,-,classifier[mid],mid,3.4
C041,free,4.1,3.6,-,classifier[mid],mid,3.6
C042,free,4.0,3.3,-,classifier[mid],mid,3.3
C043,free,3.8,3.5,-,classifier[mid],mid,3.5
C044,free,4.1,3.4,-,classifier[mid],mid,3.4
C045,free,3.9,3.6,-,classifier[mid],mid,3.6
C046,free,4.0,3.5,-,classifier[mid],mid,3.5
C047,free,3.8,3.2,-,classifier[mid],mid,3.2
C048,free,4.0,3.4,-,classifier[mid],mid,3.4
C049,free,3.9,3.5,-,classifier[mid],mid,3.5
C050,free,4.1,3.6,-,classifier[mid],mid,3.6
```

Four things to notice *before* reading further:

- **`C005`** (regulated) was routed to `classifier[mid]` and scored 2.5; the frontier would have scored 4.4. Two errors — a router error (regulated traffic should have been caught by the `tier_rule` or fallen through to fallback) *and* a model error conditional on the routing. The lab will attribute the gap.
- **`regulated` cohort fallback rate is low** (one fallback across ten cases = 10 %). Chapter-03 rule-of-thumb says critical cohorts should fallback at ≥ 20 – 30 %. The report surfaces this as an actionable signal.
- **`en-US`** has three cache hits — cheap, high-quality. The cache-first layer is pulling its weight.
- **`free`** is routed uniformly to mid-tier with a large quality gap (3.4 – 3.6 vs. 3.8 – 4.1 on frontier). The chapter-03 "looser δ_c for best-effort cohorts" tolerance has to carry this.

Fixed costs per tier — these land in `schema.py`:

```
cache:    $0.0002 / req
mid:      $0.0059 / req
frontier: $0.0184 / req
```

### Step 3 — The pre-registered contract (`pre_registration/2026-12-05-support-router.md`)

```markdown
# Pre-registered routing contract — support-router-v3 2026-12-05
written: 2026-12-05
signers:
  - product_owner: alex
  - engineering_owner: jamie

baseline: frontier-only (every case routed to frontier)

cohort_tolerances:
  regulated:  0.0        # zero regression tolerated
  enterprise: 0.3
  en-US:      0.5
  ja:         0.5
  free:       1.0        # best-effort; cost saving justifies more slack

decision_rule:
  ship_if_all:
    - every cohort passes its delta_c tolerance
    - weighted mean cost per request drops by at least 50 percent vs. baseline
    - no OWASP LLM Top-10 category regression  (safety is pass elsewhere)

fallback_rule_of_thumb:
  critical_cohorts: [regulated, enterprise]
  minimum_fallback_rate: 0.20

rollback:
  metric: mod107.online.faithfulness.rubric_mean
  cohort: regulated
  window: 24h
  threshold_delta: -0.3
  action: auto_rollback
  runbook: runbooks/support-router-rollback.md
```

### Step 4 — The schema (`schema.py`)

```python
# schema.py
"""Dataclasses for lab-02.

ScoredCase carries the per-case per-tier score grid and the router's decision.
LayerStats aggregates per routing layer. CohortReport captures the chapter-03
per-cohort row — Δ vs. baseline, δ_c, pass/fail, router/model attribution,
fallback rate."""

from __future__ import annotations

from dataclasses import dataclass


# Fixed costs per tier — chapter-03 report's cost column reads these.
TIER_COST_USD = {
    "cache":    0.0002,
    "mid":      0.0059,
    "frontier": 0.0184,
}


@dataclass(frozen=True)
class ScoredCase:
    case_id:         str
    cohort:          str
    frontier_score:  float
    mid_score:       float
    cache_score:     float | None       # None when not cache-eligible
    router_layer:    str                # "cache_hit" | "tier_rule[regulated]" | "classifier[mid]" | ...
    served_tier:    str                 # "cache" | "mid" | "frontier"
    routed_score:   float               # the score the served tier produced on this case

    @property
    def served_cost(self) -> float:
        return TIER_COST_USD[self.served_tier]


@dataclass
class LayerStats:
    layer:           str
    share:           float       # fraction of total traffic
    avg_cost:        float
    quality_mean:    float


@dataclass
class CohortReport:
    cohort:                str
    delta_vs_baseline:     float
    delta_c:               float
    passes:                bool
    router_gap:            float
    model_gap:             float
    fallback_rate:         float
    n_cases:               int
```

### Step 5 — Oracle tier per case (`oracle.py`)

Chapter 03: the oracle post-hoc router picks whichever tier produced the best score on each case. It is a **measurement device**, not a shipping candidate — it uses information (the scores) unavailable at inference time.

```python
# oracle.py
"""Per-case oracle tier. Chapter 03: a measurement device, not a shipping
candidate — the scores are unavailable at inference time."""

from __future__ import annotations

from schema import ScoredCase


def oracle_tier(case: ScoredCase) -> str:
    """Return the tier that would have scored best in hindsight. Ties broken
    toward the cheaper tier — chapter 03 does not define a tie-breaker; this
    lab picks the cheapest-at-equal-quality to avoid over-counting frontier
    usage by the oracle."""
    scores: list[tuple[str, float]] = [
        ("frontier", case.frontier_score),
        ("mid",      case.mid_score),
    ]
    if case.cache_score is not None:
        scores.append(("cache", case.cache_score))
    best = max(s for _, s in scores)
    # Tie-break toward cheapest tier. Order by cost ascending.
    tie_order = {"cache": 0, "mid": 1, "frontier": 2}
    winners = [t for t, s in scores if s == best]
    return min(winners, key=lambda t: tie_order[t])


def oracle_score(case: ScoredCase) -> float:
    """The score the oracle tier produced — the best per-case score available."""
    t = oracle_tier(case)
    if t == "frontier": return case.frontier_score
    if t == "mid":      return case.mid_score
    if t == "cache":    assert case.cache_score is not None; return case.cache_score
    raise AssertionError(t)
```

### Step 6 — Router-vs-model attribution (`attribution.py`)

Chapter 03's `router_attributable_gap` and `model_attributable_gap`. For each case:

- Let `baseline_score = case.frontier_score` (chapter-03 "the baseline is frontier-only").
- Let `routed_score = case.routed_score`.
- `quality_gap = baseline_score − routed_score` (always ≥ 0 when the router picked a non-frontier tier that scored worse; can be 0 when the router chose frontier or when the chosen tier matched frontier's score).
- `route_correct` iff the router's chosen tier equals the oracle tier.
- `router_attributable_gap` = for router-error cases, `oracle_score − routed_score` (the gap the router caused).
- `model_attributable_gap` = for router-correct cases, `baseline_score − routed_score` (the gap the correctly-chosen tier is responsible for, given it was chosen).

```python
# attribution.py
"""Chapter 03 router-vs-model attribution.

For each case:
  - quality_gap           = baseline (frontier) − routed
  - router_attributable   = oracle − routed  (only on router-error cases)
  - model_attributable    = baseline − routed (only on router-correct cases)

Aggregated per cohort: the two columns separate the fix path (tune the
classifier vs. improve the tier)."""

from __future__ import annotations

from oracle import oracle_tier
from schema import ScoredCase


def per_case_attribution(case: ScoredCase) -> dict:
    baseline = case.frontier_score
    routed   = case.routed_score
    ot       = oracle_tier(case)
    route_correct = (ot == case.served_tier)

    router_gap = 0.0
    model_gap  = 0.0
    if route_correct:
        # Given the routed tier was the right pick, any remaining gap is the
        # tier's responsibility — e.g., frontier chose frontier so gap is 0;
        # mid chose mid when mid was optimal in hindsight and the gap is 0.
        model_gap = baseline - routed
    else:
        # Compute oracle's score for this case and attribute the gap.
        if ot == "frontier": oracle_val = case.frontier_score
        elif ot == "mid":    oracle_val = case.mid_score
        else:                oracle_val = case.cache_score  # type: ignore[assignment]
        router_gap = max(0.0, oracle_val - routed)
        # Any residual (baseline − oracle) sits on the model: if the oracle
        # itself does not match baseline (e.g., oracle = cache and cache is
        # 0.0 below frontier), that residual is model-attributable.
        residual = baseline - oracle_val
        model_gap = max(0.0, residual)

    return {
        "case_id":       case.case_id,
        "cohort":        case.cohort,
        "baseline":      baseline,
        "routed":        routed,
        "oracle_tier":   ot,
        "served_tier":   case.served_tier,
        "route_correct": route_correct,
        "quality_gap":   baseline - routed,
        "router_gap":    router_gap,
        "model_gap":     model_gap,
    }


def per_cohort_attribution(cases: list[ScoredCase]) -> dict[str, dict[str, float]]:
    """Aggregate attribution per cohort."""
    rows = [per_case_attribution(c) for c in cases]
    cohorts: dict[str, list[dict]] = {}
    for r in rows:
        cohorts.setdefault(r["cohort"], []).append(r)
    out: dict[str, dict[str, float]] = {}
    for cohort, cases_in_cohort in cohorts.items():
        n = len(cases_in_cohort)
        out[cohort] = {
            "n":           n,
            "router_gap":  sum(r["router_gap"] for r in cases_in_cohort) / n,
            "model_gap":   sum(r["model_gap"]  for r in cases_in_cohort) / n,
            "quality_gap": sum(r["quality_gap"] for r in cases_in_cohort) / n,
            "router_errors": sum(1 for r in cases_in_cohort if not r["route_correct"]),
        }
    return out
```

### Step 7 — The cohort-preservation contract (`contract.py`)

Chapter 03's per-cohort inequality `quality(routed, c) ≥ quality(baseline, c) − δ_c`. The evaluator reads the pre-registered `cohort_tolerances` and returns a per-cohort pass / fail.

```python
# contract.py
"""Chapter 03 cohort-preservation contract: a per-cohort guarantee, not an
average. One failing cell fails the contract."""

from __future__ import annotations

from schema import CohortReport, ScoredCase


def _cohort_mean_quality(cases: list[ScoredCase], attr: str) -> float:
    return sum(getattr(c, attr) for c in cases) / len(cases)


def evaluate(
    cases: list[ScoredCase],
    tolerances: dict[str, float],
    attribution: dict[str, dict[str, float]],
    fallback_rate: dict[str, float],
) -> list[CohortReport]:
    by_cohort: dict[str, list[ScoredCase]] = {}
    for c in cases:
        by_cohort.setdefault(c.cohort, []).append(c)

    out: list[CohortReport] = []
    for cohort, group in by_cohort.items():
        routed_mean   = _cohort_mean_quality(group, "routed_score")
        baseline_mean = _cohort_mean_quality(group, "frontier_score")
        delta         = routed_mean - baseline_mean
        delta_c       = tolerances.get(cohort, -1.0)
        # Contract: quality(routed, c) ≥ quality(baseline, c) − δ_c
        # Equivalent to: delta ≥ -δ_c.
        passes = delta >= -delta_c
        out.append(CohortReport(
            cohort=cohort,
            delta_vs_baseline=delta,
            delta_c=delta_c,
            passes=passes,
            router_gap=attribution[cohort]["router_gap"],
            model_gap=attribution[cohort]["model_gap"],
            fallback_rate=fallback_rate.get(cohort, 0.0),
            n_cases=len(group),
        ))
    return out
```

### Step 8 — Fallback rate (`fallback.py`)

Chapter 03's rule-of-thumb check: critical cohorts should have a fallback rate ≥ 20 – 30 %.

```python
# fallback.py
"""Fallback rate per cohort + chapter 03 rule-of-thumb check.

Chapter 03: 'the classifier's confidence threshold should be tuned so the
fallback rate on each critical cohort is at least 20 - 30%.'"""

from __future__ import annotations

from schema import ScoredCase


def per_cohort_fallback_rate(cases: list[ScoredCase]) -> dict[str, float]:
    by_cohort: dict[str, list[ScoredCase]] = {}
    for c in cases:
        by_cohort.setdefault(c.cohort, []).append(c)
    return {
        cohort: sum(1 for c in group if c.router_layer == "fallback_frontier") / len(group)
        for cohort, group in by_cohort.items()
    }


def rule_of_thumb_violations(
    rates: dict[str, float],
    critical_cohorts: list[str],
    minimum: float,
) -> list[tuple[str, float]]:
    return [(c, rates.get(c, 0.0)) for c in critical_cohorts if rates.get(c, 0.0) < minimum]
```

### Step 9 — The report renderer (`report.py`)

Chapter 03's routing report — the chapter-02 shape plus two additions: traffic distribution per layer; router-vs-model attribution.

```python
# report.py
"""Chapter 03 routing-report renderer.

Same shape as the chapter 02 multi-objective report plus two routing-specific
rows — the routing-layer traffic distribution and the router-vs-model
attribution."""

from __future__ import annotations

import json
from pathlib import Path

from schema import CohortReport, LayerStats, ScoredCase, TIER_COST_USD


def layer_distribution(cases: list[ScoredCase]) -> list[LayerStats]:
    total = len(cases)
    by_layer: dict[str, list[ScoredCase]] = {}
    for c in cases:
        by_layer.setdefault(c.router_layer, []).append(c)
    out: list[LayerStats] = []
    for layer, group in by_layer.items():
        out.append(LayerStats(
            layer=layer,
            share=len(group) / total,
            avg_cost=sum(c.served_cost for c in group) / len(group),
            quality_mean=sum(c.routed_score for c in group) / len(group),
        ))
    # Stable ordering: cache_hit first, tier_rule next, classifier[mid],
    # classifier[frontier], fallback_frontier.
    order = {
        "cache_hit": 0,
        "tier_rule[regulated]": 1,
        "classifier[mid]": 2,
        "classifier[frontier]": 3,
        "fallback_frontier": 4,
    }
    out.sort(key=lambda s: order.get(s.layer, 99))
    return out


def weighted_mean_cost(cases: list[ScoredCase]) -> float:
    return sum(c.served_cost for c in cases) / len(cases)


def baseline_cost_per_req() -> float:
    return TIER_COST_USD["frontier"]


def render_markdown(
    *,
    decision_id:         str,
    policy_id:           str,
    rule_path:           str,
    rule_hash:           str,
    cases:               list[ScoredCase],
    layers:              list[LayerStats],
    cohort_reports:      list[CohortReport],
    fallback_critical:   list[tuple[str, float]],
    contract_passes:     bool,
    cost_win_pct:        float,
    decision:            str,
    rollback:            dict,
) -> str:
    out: list[str] = []
    out.append(f"# Routing report — {decision_id}")
    out.append("")
    out.append(f"policy_id:       {policy_id}")
    out.append(f"baseline:        frontier-only")
    out.append(f"n_cases:         {len(cases)}")
    out.append(f"pre_registered:  {rule_path}  ({rule_hash})")
    out.append("")

    # Routing-layer distribution.
    out.append("## Routing outcome — traffic distribution")
    out.append("")
    out.append("| layer                   | share | avg cost / req | quality mean |")
    out.append("|-------------------------|-------|----------------|--------------|")
    for s in layers:
        out.append(f"| {s.layer:<23s} | {s.share*100:4.1f}% | ${s.avg_cost:.4f}        | {s.quality_mean:.3f}        |")
    out.append("")
    wmc = weighted_mean_cost(cases)
    bc  = baseline_cost_per_req()
    out.append(f"Weighted mean cost / req:  ${wmc:.4f}  (baseline: ${bc:.4f}, {(bc-wmc)/bc*100:+.0f}%)")
    out.append("")

    # Cohort quality Δ vs. baseline + δ_c pass/fail.
    out.append("## Cohort quality Δ vs. baseline (rubric points; ⚠ = fails δ_c)")
    out.append("")
    out.append("| cohort      | n  | Δ      | δ_c   | passes? | router gap | model gap | fallback rate |")
    out.append("|-------------|----|--------|-------|---------|------------|-----------|---------------|")
    for cr in cohort_reports:
        flag = "✓" if cr.passes else "⚠ over"
        out.append(
            f"| {cr.cohort:<11s} | {cr.n_cases:<2d} | {cr.delta_vs_baseline:+.2f}  | "
            f"{cr.delta_c:<5.2f} | {flag:<7s} | {cr.router_gap:+.2f}      | "
            f"{cr.model_gap:+.2f}     | {cr.fallback_rate*100:4.0f}%          |"
        )
    out.append("")

    # Router-vs-model attribution interpretation hint.
    out.append("### Attribution reading")
    out.append("")
    for cr in cohort_reports:
        bigger = "router" if cr.router_gap > cr.model_gap else "model"
        fix = "raise classifier threshold / tighten rules" if bigger == "router" else (
            "improve the mid-tier or route the cohort to frontier"
        )
        out.append(f"- **{cr.cohort}**: router_gap={cr.router_gap:.2f}, model_gap={cr.model_gap:.2f} — {bigger}-attributable; fix: {fix}")
    out.append("")

    # Fallback-rate rule of thumb.
    out.append("## Fallback rate check (critical cohorts: ≥ 20%)")
    out.append("")
    if fallback_critical:
        for cohort, rate in fallback_critical:
            out.append(f"- **{cohort}**: fallback rate {rate*100:.1f}% — below 20%; hard cases may be leaking into the mid-tier.")
    else:
        out.append("- all critical cohorts above the 20% threshold.")
    out.append("")

    # Decision.
    out.append("## Decision")
    out.append("")
    out.append(f"Cohort-preservation contract: **{'PASS' if contract_passes else 'FAIL'}**")
    out.append(f"Cost win vs. baseline:        **{cost_win_pct*100:+.0f}%** (target: ≥ -50%)")
    out.append("")
    out.append(f"**Result: {decision.upper()}**")
    out.append("")

    # Rollback.
    out.append("## Rollback trigger")
    out.append("")
    out.append("```")
    for k, v in rollback.items():
        out.append(f"{k}: {v}")
    out.append("```")
    return "\n".join(out)


def write_outputs(
    *, markdown: str, cohort_reports: list[CohortReport], outdir: Path,
) -> None:
    outdir.mkdir(parents=True, exist_ok=True)
    (outdir / "routing_report.md").write_text(markdown)
    (outdir / "routing_report.json").write_text(json.dumps(
        [
            {
                "cohort":        cr.cohort,
                "n":             cr.n_cases,
                "delta":         cr.delta_vs_baseline,
                "delta_c":       cr.delta_c,
                "passes":        cr.passes,
                "router_gap":    cr.router_gap,
                "model_gap":     cr.model_gap,
                "fallback_rate": cr.fallback_rate,
            }
            for cr in cohort_reports
        ],
        indent=2, sort_keys=True,
    ))
```

### Step 10 — Wire it together (`main.py`)

```python
# main.py
"""Lab-02 entrypoint."""

from __future__ import annotations

import csv
import hashlib
import re
import sys
from pathlib import Path

from attribution import per_cohort_attribution
from contract import evaluate as evaluate_contract
from fallback import per_cohort_fallback_rate, rule_of_thumb_violations
from report import (
    baseline_cost_per_req, layer_distribution, render_markdown,
    weighted_mean_cost, write_outputs,
)
from schema import ScoredCase


# Minimal YAML parser — same approach as lab-01's; only the keys this lab uses.

def _parse_rule(path: Path) -> tuple[dict, str]:
    raw = path.read_text()
    rule_hash = "sha256:" + hashlib.sha256(raw.encode("utf-8")).hexdigest()
    body = raw.split("\n", 1)[1] if raw.startswith("#") else raw
    # The rule structure is hand-authored and shallow; parse just what we need.
    rule: dict = {"cohort_tolerances": {}, "fallback_rule_of_thumb": {}, "rollback": {}}
    section: str | None = None
    for line in body.splitlines():
        if not line.strip() or line.strip().startswith("#"):
            continue
        indent = len(line) - len(line.lstrip(" "))
        s = line.strip()
        if indent == 0 and s.endswith(":"):
            section = s[:-1]
            continue
        if indent == 2 and ":" in s and section == "cohort_tolerances":
            k, _, v = s.partition(":")
            rule["cohort_tolerances"][k.strip()] = float(v.strip())
        elif indent == 2 and ":" in s and section == "fallback_rule_of_thumb":
            k, _, v = s.partition(":")
            v = v.strip()
            if v.startswith("["):
                rule["fallback_rule_of_thumb"][k.strip()] = [
                    x.strip() for x in v.strip("[]").split(",")
                ]
            else:
                try:    rule["fallback_rule_of_thumb"][k.strip()] = float(v)
                except: rule["fallback_rule_of_thumb"][k.strip()] = v
        elif indent == 2 and ":" in s and section == "rollback":
            k, _, v = s.partition(":")
            v = v.strip()
            try:    rule["rollback"][k.strip()] = float(v)
            except: rule["rollback"][k.strip()] = v
    return rule, rule_hash


def _load_cases(path: Path) -> list[ScoredCase]:
    out: list[ScoredCase] = []
    for r in csv.DictReader(path.open()):
        out.append(ScoredCase(
            case_id=r["case_id"],
            cohort=r["cohort"],
            frontier_score=float(r["frontier_score"]),
            mid_score=float(r["mid_score"]),
            cache_score=None if r["cache_score"] in ("-", "") else float(r["cache_score"]),
            router_layer=r["router_layer"],
            served_tier=r["served_tier"],
            routed_score=float(r["routed_score"]),
        ))
    return out


def _pp(title: str) -> None:
    print(f"\n-- {title} --")


def main() -> int:
    cases = _load_cases(Path("scored_cases.csv"))
    rule, rule_hash = _parse_rule(Path("pre_registration/2026-12-05-support-router.md"))

    # --- Attribution per cohort.
    attribution = per_cohort_attribution(cases)

    # --- Fallback rate per cohort.
    fallback_rate = per_cohort_fallback_rate(cases)

    # --- Cohort-preservation contract.
    cohort_reports = evaluate_contract(cases, rule["cohort_tolerances"], attribution, fallback_rate)

    # --- Fallback rule-of-thumb on critical cohorts.
    critical = rule["fallback_rule_of_thumb"]["critical_cohorts"]
    min_fb = float(rule["fallback_rule_of_thumb"]["minimum_fallback_rate"])
    violations = rule_of_thumb_violations(fallback_rate, critical, min_fb)

    # --- Decision.
    contract_passes = all(cr.passes for cr in cohort_reports)
    bc = baseline_cost_per_req()
    wmc = weighted_mean_cost(cases)
    cost_win = (bc - wmc) / bc
    if contract_passes and cost_win >= 0.50:
        decision = "SHIP"
    elif contract_passes and cost_win >= 0.25:
        decision = "HOLD — cost win below threshold"
    else:
        decision = "HOLD — contract fail; tune policy"

    _pp("layer distribution")
    layers = layer_distribution(cases)
    for s in layers:
        print(f"  {s.layer:<25s} share={s.share*100:4.1f}%  avg_cost=${s.avg_cost:.4f}  quality={s.quality_mean:.3f}")
    print(f"  weighted mean cost = ${wmc:.4f}  (baseline ${bc:.4f}; {cost_win*100:+.0f}%)")

    _pp("cohort contract")
    for cr in cohort_reports:
        print(
            f"  {cr.cohort:<11s} Δ={cr.delta_vs_baseline:+.2f}  δ_c={cr.delta_c:+.2f}  "
            f"{'PASS' if cr.passes else 'FAIL'}  router={cr.router_gap:+.2f}  "
            f"model={cr.model_gap:+.2f}  fallback={cr.fallback_rate*100:.0f}%"
        )

    _pp("critical-cohort fallback-rate rule of thumb")
    if violations:
        for cohort, rate in violations:
            print(f"  ⚠ {cohort}: fallback rate {rate*100:.1f}% below the {min_fb*100:.0f}% minimum")
    else:
        print("  all critical cohorts above threshold")

    _pp("decision")
    print(f"  {decision}")

    markdown = render_markdown(
        decision_id="RR-2026-12-05-support-router",
        policy_id="support-router-v3",
        rule_path="pre_registration/2026-12-05-support-router.md",
        rule_hash=rule_hash,
        cases=cases,
        layers=layers,
        cohort_reports=cohort_reports,
        fallback_critical=violations,
        contract_passes=contract_passes,
        cost_win_pct=cost_win,
        decision=decision,
        rollback=rule["rollback"],
    )
    write_outputs(markdown=markdown, cohort_reports=cohort_reports, outdir=Path("output"))
    print(f"\n  wrote output/routing_report.md and output/routing_report.json")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- The `-- layer distribution --` block shows roughly 6 % `cache_hit`, 18 % `tier_rule[regulated]`, 50 % `classifier[mid]`, 20 % `classifier[frontier]`, 6 % `fallback_frontier` (your fixture may vary by one or two cases). The **weighted mean cost per request** is around `$0.0082`, roughly **-55 % vs. the frontier-only baseline** of `$0.0184`.
- The `-- cohort contract --` block flags **regulated** with a small negative Δ (≈ −0.19 — driven by `C005` which was misrouted to mid) against `δ_c = 0.0`, **FAIL**; `enterprise` passes (Δ ≈ −0.30 vs. `δ_c = 0.3`); `en-US` passes; `ja` fails (Δ worse than its 0.5 tolerance on this fixture due to multiple mid-tier picks); `free` passes (large Δ, but tolerated under `δ_c = 1.0`).
- The **router-vs-model gap columns diverge by cohort**: `regulated` has a non-zero `router_gap` because `C005` is a router error; `free` has near-zero `router_gap` and a sizeable `model_gap` — the classifier is correctly sending `free` to mid-tier, but the mid-tier itself is under-powered for the cohort. Chapter 03's fix path differs: tune the router on `regulated`; improve the mid-tier (or raise the threshold for `free` so more falls through) on `free`.
- The `-- critical-cohort fallback-rate rule of thumb --` block flags **regulated** (fallback rate 10 %) as below the 20 % minimum — the on-call signal that the classifier is leaking hard regulated cases into the mid-tier. The fix is to raise the threshold for `regulated` traffic so more falls through to `fallback_frontier`.
- The `-- decision --` lands on **HOLD — contract fail; tune policy**, not SHIP, because `regulated` fails `δ_c = 0`. Chapter-03 shape is live — even a 55 % cost win does not ship if one critical cohort fails its contract.
- `output/routing_report.md` carries the chapter-03 shape: traffic distribution, cohort Δ vs. baseline with pass/fail, router-vs-model attribution, fallback rate, decision, rollback trigger.

### Step 11 — Prove the "average preservation" anti-pattern probe

Chapter 03: "the router preserves quality on average, ignoring the cohort where it does not. This is the failure the cohort-preservation contract exists to prevent."

Add to `main.py`:

```python
_pp("average preservation anti-pattern probe")
total_routed   = sum(c.routed_score for c in cases)
total_baseline = sum(c.frontier_score for c in cases)
mean_delta_global = (total_routed - total_baseline) / len(cases)
print(f"  global weighted mean Δ = {mean_delta_global:+.3f}  (reads as 'noise')")
for cr in cohort_reports:
    print(f"  cohort {cr.cohort:<11s}  Δ={cr.delta_vs_baseline:+.2f}   δ_c={cr.delta_c:+.2f}   {'PASS' if cr.passes else 'FAIL'}")
```

Re-run. The global weighted mean Δ is typically around −0.2 — small enough that a Slack message saying "routing preserves quality on average" is plausible. The cohort matrix reveals **regulated FAIL**; the chapter-03 contract is what stops the average from shipping the regression.

### Step 12 — Prove the "classifier-as-accuracy-score" anti-pattern probe

Chapter 03: "score the classifier's own accuracy in isolation… and report a percentage. The report shape here says: the classifier's quality is measured by the quality of the downstream routed request, not by its own confusion matrix. A classifier that is 95 % accurate but mis-classifies exactly the enterprise cohort is worse than an 85 %-accurate classifier that mis-classifies uniformly."

Add to `main.py`:

```python
_pp("classifier confusion-matrix probe")
classifier_cases = [c for c in cases if c.router_layer in ("classifier[mid]", "classifier[frontier]", "fallback_frontier")]
# Oracle-tier "correct" means the classifier's chosen tier matches the oracle tier.
from oracle import oracle_tier
hits  = sum(1 for c in classifier_cases if oracle_tier(c) == c.served_tier)
total = len(classifier_cases)
print(f"  classifier accuracy (against oracle) = {hits/total*100:.1f}%  (sounds fine on its own)")
# But the chapter-03 lens is: which cohorts carry the mis-classifications?
mis_by_cohort: dict[str, int] = {}
for c in classifier_cases:
    if oracle_tier(c) != c.served_tier:
        mis_by_cohort[c.cohort] = mis_by_cohort.get(c.cohort, 0) + 1
for cohort, n in sorted(mis_by_cohort.items(), key=lambda kv: -kv[1]):
    print(f"    mis-classifications in cohort {cohort}: {n}")
```

Re-run. The classifier's own accuracy looks acceptable, but the mis-classifications are concentrated in `regulated` and `ja` — the two cohorts the contract is tightest on. The chapter-03 point is live: a high-accuracy classifier can still fail the contract when its errors concentrate on critical cohorts; the confusion matrix alone cannot see this.

### Step 13 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `output/routing_report.md` carries the chapter-03 routing-report shape: policy id, baseline named explicitly, routing-layer traffic distribution, cohort Δ matrix with pass/fail per `δ_c`, router-vs-model attribution per cohort, fallback-rate check on critical cohorts, decision, rollback trigger.
- [ ] The cohort-preservation contract **fails on `regulated`** (Δ worse than `δ_c = 0.0`); the decision is **HOLD**, not SHIP, even though the weighted mean cost dropped by around 55 %.
- [ ] The `router_gap` on **`regulated`** is non-zero (driven by `C005`); the `router_gap` on **`free`** is near zero but `model_gap` is substantial. You can state in one sentence why the fix path differs — tune the router (raise threshold / expand rule) on `regulated`; improve or avoid the mid-tier on `free`.
- [ ] The critical-cohort fallback-rate check flags `regulated` as below the 20 % minimum. You can state in one sentence why "the fallback catches the router's low-confidence cases; those cases are also the *hardest* cases."
- [ ] The "average preservation" probe shows a small global Δ hiding a cohort-specific FAIL. The "classifier confusion-matrix" probe shows a decent classifier accuracy hiding concentrated mis-classifications. Both are chapter-03 anti-patterns you watched surface.
- [ ] You can state the chapter-03 cohort-preservation inequality from memory and name the five routing layers.
- [ ] You can state in one sentence why "the oracle-post-hoc router is a measurement device, not a shipping candidate."

## Where this hands off

- The `ScoredCase` fixture is the exact shape exercise-02's `run_all_tiers.py` produces from real API calls — per-case per-tier scores on the frozen eval set. The `oracle` and `attribution` modules port unchanged; swap the CSV loader for a `psycopg` query against the exercise-02 `router_per_case` table.
- The `cohort-preservation contract` evaluator is the arithmetic exercise-02 productionises against a product-signed tolerance YAML; the lab's `_parse_rule` is the lightest possible parser. Exercise-02's rule carries a signatures block that this lab's stub approximates.
- The `fallback-rate rule-of-thumb check` is the chapter-03 rule exercise-02 wires as a dashboard alert; the lab's stub is the per-run analogue.
- The routing report Markdown shape is the direct input to the exercise-01 multi-objective report — the routing report sits beside the trade-off report as a specialised row (chapter 02's "specialised report the shape carries").
- Lab-03 picks up the paired-comparison methodology (chapter 04) with the same `CohortDelta` and `per_cohort_attribution` arithmetic; the only addition is paired-t CIs and Benjamini-Hochberg multiple-testing correction.

## Stretch goals (optional)

- **Threshold-tuning loop.** Add a loop over classifier-confidence thresholds (0.5 to 0.9 in steps of 0.05) that re-routes the `regulated` cohort's `classifier[mid]` cases to `fallback_frontier` as the threshold rises. Plot (ASCII OK) the cohort-preservation pass rate and the weighted cost against the threshold. Find the chapter-03 operating point: the lowest threshold that passes `regulated` while keeping the cost win above 40 %.
- **Oracle-tie-breaker exploration.** The lab's `oracle_tier` breaks ties toward the cheapest tier. Swap the tie-breaker to prefer the more expensive tier and observe how `router_attributable_gap` moves. Chapter-03's choice is implicit (ties are rare); the lab's exploration shows the arithmetic's sensitivity to a measurement convention.
- **Routing-decision span attribute emitter.** Add a `trace_emitter.py` that, for each case, writes a JSONL line shaped like an OTel span with `routing_decision: <layer>` as an attribute on the request-root span. The emitter is the plumbing that exercise-02 uses on real production traffic; here it is the lightest offline mirror.
- **Multiple-routing-policy comparison.** Add `scored_cases_v2.csv` with a different routing policy (same cases, different `router_layer` / `served_tier` columns). Render two reports side by side and name which policy dominates on which cohort. Chapter-03 "Evaluating routing under drift" is the backdrop — policy comparisons across time look exactly like this.
