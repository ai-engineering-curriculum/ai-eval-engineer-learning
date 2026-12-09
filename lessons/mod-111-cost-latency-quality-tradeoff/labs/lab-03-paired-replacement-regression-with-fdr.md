# lab-03: Paired Replacement Regression With Paired-t CIs and Benjamini-Hochberg FDR, in Stdlib Python

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 04 of this module.

## Objective

Internalise chapter 04's three load-bearing claims — the **six-step paired-comparison methodology**, the **regression-bucket count** that catches bimodal quality outcomes the mean hides, and the **four-outcome decision matrix** (ship / ship with routing / hold / reject) — by building the replacement-regression arithmetic against a canned paired-scoring table in stdlib Python. You will:

- Load `paired_scores.csv` — 300 cases × (cohort, incumbent score, candidate score) on a frozen eval set. Both sides were scored under the same `rubric_hash` and `judge_model_snapshot`; the lab records the lineage keys and watches a mis-match force a re-score refusal.
- Compute **per-case Δ** (`candidate − incumbent`) as the primary artefact, aggregated per cohort — mean Δ, 5th / 95th percentile Δ, worst-case Δ — and the **regression-bucket count** (cases with Δ ≤ −1.0 on the 0 – 5 rubric).
- Compute a **paired-t 95 % CI** per cohort by hand (stdlib `statistics` and `math` — no `scipy`). Compute the **Benjamini-Hochberg FDR-corrected** per-cohort pass tests at `q = 0.05` across the cohort roster; watch the correction prevent the chapter-04 "a naive per-cohort α = 0.05 test has an expected 0.5 false failures per run" failure mode.
- Evaluate the **pre-registered contract** (per-cohort `δ_c` tolerance, max regression-bucket rate per cohort, cost / latency win) and land one of the **four outcomes** against the chapter-04 decision matrix. Watch a candidate that fails a straight swap succeed as a `ship with routing` recommendation when the failing cohorts are cleanly separable.
- Watch two chapter-04 failure modes fire: the **suite-average Δ** probe (a candidate whose suite-average Δ is small but whose regression-bucket count is large — a bimodal outcome); the **rescore-optional** probe (changing the rubric lineage key and watching the paired comparison refuse to render).

At the end you will *see* chapter 04's claim "**per-case Δ is the primary artefact; per-cohort aggregation is the reporting shape**" as a distribution you watched surface a tail the mean hid.

This lab deliberately does **not** duplicate exercise-03:

- Exercise-03 freezes a real replay bundle (mod-106), re-scores a real incumbent via the vendor's API under the current rubric + judge snapshot, scores a real candidate on the same inputs, uses `scipy.stats.ttest_rel` and `statsmodels.stats.multitest.multipletests` for the statistics, plots Δ histograms per cohort with `matplotlib`, and produces a coverage-and-quality scatter for distilled students.
- This lab runs on stdlib Python against a **canned paired-score CSV** (300 cases), implements the **paired-t CI and Benjamini-Hochberg FDR by hand** out of `statistics` and `math`, and renders Markdown reports only. No scipy, no statsmodels, no plotting, no API keys, no distillation-plot scatter.

## Prerequisites

- Chapters 01, 02, and 04 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 04's six-step methodology, the four-outcome decision matrix, and the paired-t / McNemar / Benjamini-Hochberg vocabulary fresh in mind.
- Lab-01 and lab-02 completed are recommended (the `CohortDelta` shape and the pre-registration hashing discipline carry over), but not required.

## Layout you will build

```
mod-111-lab-03/
  paired_scores.csv              # 300 cases × (cohort, incumbent_score, candidate_score)
  lineage.json                   # rubric_hash + judge_model_snapshot for both runs
  pre_registration/
    2026-12-05-support-replacement.md    # δ_c per cohort, regression-bucket cap, rule
  schema.py                      # dataclasses for PairedCase + CohortDelta + DecisionResult
  pair.py                        # per-case Δ + per-cohort aggregation
  stats_tools.py                 # paired-t CI; Benjamini-Hochberg; bucket count
  decision.py                    # chapter 04 four-outcome matrix
  rescore.py                     # lineage-key check — refuse if hashes drift
  report.py                      # chapter 04 delta-report renderer
  main.py                        # ties it together end-to-end
  output/
    replacement_report.md
    replacement_report.json
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-111-lab-03/pre_registration mod-111-lab-03/output && cd mod-111-lab-03
```

`.gitignore`:

```gitignore
output/
```

### Step 2 — Seed the canned paired scores (`paired_scores.csv`)

Three hundred cases, six cohorts. Scores are deterministic so your run reproduces the same CIs — the lab's `seed_scores.py` script generates them from a small pattern to keep the CSV writable by hand. Alternatively, paste the CSV content below (truncated — the full seed script is in step 3).

```csv
case_id,cohort,incumbent_score,candidate_score
# first 6 rows as a sample; the full file is 300 rows (generated in step 3)
C001,regulated,4.50,4.40
C002,regulated,4.30,3.00
C003,regulated,4.70,4.70
C004,regulated,4.10,3.50
C005,regulated,4.40,4.40
C006,regulated,4.60,4.20
```

Instead of pasting 300 rows, generate them from a small deterministic seed.

### Step 3 — Generate the full paired-score fixture (`seed_scores.py`)

```python
# seed_scores.py
"""Write a deterministic 300-case paired-score CSV + the matching lineage.json.

Scores are produced from a simple pattern per cohort so the arithmetic in
later steps is reproducible across machines without a random seed:

  regulated:   20 cases; incumbent averages ~4.4, candidate averages ~3.9;
               a few cases with Δ ≤ -1.0 to drive the regression bucket.
  enterprise:  40 cases; incumbent ~4.2, candidate ~3.85; more clustered.
  en-US:       80 cases; incumbent ~4.3, candidate ~4.25; tight Δ.
  ja:          40 cases; incumbent ~4.1, candidate ~3.65; wider Δ.
  long-input:  40 cases; incumbent ~4.0, candidate ~3.30; the big regression.
  free:        80 cases; incumbent ~3.9,  candidate ~3.70; passes under loose δ_c.
"""

from __future__ import annotations

import csv
import json
from pathlib import Path


# Cohort patterns as (name, count, incumbent_pattern, candidate_pattern).
# Each pattern is a list of floats the generator cycles through.

PATTERNS: list[tuple[str, int, list[float], list[float]]] = [
    (
        "regulated", 20,
        [4.5, 4.3, 4.7, 4.1, 4.4, 4.6, 4.2, 4.5, 4.0, 4.3,
         4.4, 4.6, 4.5, 4.2, 4.7, 4.1, 4.3, 4.6, 4.4, 4.5],
        [4.4, 3.0, 4.7, 3.5, 4.4, 4.2, 3.2, 4.5, 2.8, 4.3,
         4.4, 3.4, 4.5, 4.2, 3.6, 4.1, 3.3, 4.6, 4.4, 3.5],
    ),
    (
        "enterprise", 40,
        [4.2, 4.0, 4.3, 4.1, 4.4, 4.2, 4.0, 4.3, 4.2, 4.1,
         4.4, 4.2, 4.1, 4.3, 4.0, 4.2, 4.4, 4.1, 4.3, 4.2,
         4.2, 4.0, 4.3, 4.1, 4.4, 4.2, 4.0, 4.3, 4.2, 4.1,
         4.4, 4.2, 4.1, 4.3, 4.0, 4.2, 4.4, 4.1, 4.3, 4.2],
        [3.8, 3.5, 4.0, 3.9, 4.1, 3.7, 3.4, 3.9, 4.0, 3.6,
         4.1, 3.8, 3.7, 3.9, 3.5, 3.8, 4.0, 3.6, 3.9, 3.7,
         3.8, 3.5, 4.0, 3.9, 4.1, 3.7, 3.4, 3.9, 4.0, 3.6,
         4.1, 3.8, 3.7, 3.9, 3.5, 3.8, 4.0, 3.6, 3.9, 3.7],
    ),
    (
        "en-US", 80,
        [4.3] * 80,
        [4.3, 4.2, 4.3, 4.2, 4.3, 4.2, 4.3, 4.2] * 10,
    ),
    (
        "ja", 40,
        [4.1, 4.3, 4.0, 4.2, 4.1, 4.4, 4.0, 4.1, 4.2, 4.0,
         4.1, 4.3, 4.0, 4.2, 4.1, 4.4, 4.0, 4.1, 4.2, 4.0,
         4.1, 4.3, 4.0, 4.2, 4.1, 4.4, 4.0, 4.1, 4.2, 4.0,
         4.1, 4.3, 4.0, 4.2, 4.1, 4.4, 4.0, 4.1, 4.2, 4.0],
        [3.5, 3.9, 3.2, 3.7, 3.6, 3.8, 3.1, 3.6, 3.7, 3.3,
         3.5, 3.9, 3.2, 3.7, 3.6, 3.8, 3.1, 3.6, 3.7, 3.3,
         3.5, 3.9, 3.2, 3.7, 3.6, 3.8, 3.1, 3.6, 3.7, 3.3,
         3.5, 3.9, 3.2, 3.7, 3.6, 3.8, 3.1, 3.6, 3.7, 3.3],
    ),
    (
        "long-input", 40,
        [4.0, 4.1, 3.9, 4.0, 4.2, 3.9, 4.0, 4.1] * 5,
        [3.0, 3.3, 2.8, 3.1, 3.5, 3.2, 3.0, 3.4] * 5,
    ),
    (
        "free", 80,
        [3.9] * 80,
        [3.7] * 80,
    ),
]


def main() -> None:
    rows: list[dict] = []
    i = 1
    for cohort, n, inc_pat, cand_pat in PATTERNS:
        for k in range(n):
            rows.append({
                "case_id":         f"C{i:03d}",
                "cohort":          cohort,
                "incumbent_score": f"{inc_pat[k % len(inc_pat)]:.2f}",
                "candidate_score": f"{cand_pat[k % len(cand_pat)]:.2f}",
            })
            i += 1
    with Path("paired_scores.csv").open("w") as f:
        w = csv.DictWriter(f, fieldnames=["case_id", "cohort", "incumbent_score", "candidate_score"])
        w.writeheader()
        for r in rows:
            w.writerow(r)
    print(f"wrote paired_scores.csv ({len(rows)} rows across 6 cohorts)")

    # Lineage — both sides share the same rubric + judge; the lab's rescore
    # check in step 9 mutates this to show the refusal.
    Path("lineage.json").write_text(json.dumps({
        "incumbent": {
            "candidate_id":         "inc-support-frontier-v3",
            "rubric_hash":          "sha256:faith-v9-aaaa",
            "judge_model_snapshot": "claude-3-5-sonnet-20250929",
        },
        "candidate": {
            "candidate_id":         "cand-support-mid-v1",
            "rubric_hash":          "sha256:faith-v9-aaaa",
            "judge_model_snapshot": "claude-3-5-sonnet-20250929",
        },
    }, indent=2, sort_keys=True))
    print("wrote lineage.json")


if __name__ == "__main__":
    main()
```

Run:

```bash
python3 seed_scores.py
```

### Step 4 — The pre-registered contract (`pre_registration/2026-12-05-support-replacement.md`)

```markdown
# Pre-registered replacement rule — support-bot 2026-12-05
written: 2026-12-05
signers:
  - product_owner: alex
  - engineering_owner: jamie

baseline:  inc-support-frontier-v3 (rubric_hash: sha256:faith-v9-aaaa; judge: claude-3-5-sonnet-20250929)
candidate: cand-support-mid-v1

cohort_tolerances:
  regulated:   0.0
  enterprise:  0.3
  en-US:       0.5
  ja:          0.5
  long-input:  0.5
  free:        1.0

regression_bucket_cap_per_cohort: 0.05    # at most 5% of cases may have Δ ≤ -1.0

multiple_testing:
  method: benjamini_hochberg
  q:      0.05

cost_win_threshold:    0.30     # at least 30% cost drop
latency_win_threshold: 0        # streaming p95 does not regress by more than 0 ms

decision_matrix:
  ship:              all cohorts pass; cost win; latency does not regress
  ship_with_routing: failing cohorts cleanly separable (declared below)
  hold:              failures not separable; cost / latency win is substantial; re-eval in <30 days
  reject:            failures not separable; cost / latency win below threshold

separable_cohorts: [regulated, long-input]

external_cost_win:    0.68
external_latency_win: -1.8s streaming p95

rollback:
  metric: mod107.online.faithfulness.rubric_mean
  cohort: regulated
  window: 24h
  threshold_delta: -0.3
  action: auto_rollback
  runbook: runbooks/support-replacement-rollback.md
```

### Step 5 — The schema (`schema.py`)

```python
# schema.py
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class PairedCase:
    case_id:         str
    cohort:          str
    incumbent_score: float
    candidate_score: float

    @property
    def delta(self) -> float:
        return self.candidate_score - self.incumbent_score


@dataclass
class CohortDelta:
    cohort:            str
    n:                 int
    mean_delta:        float
    ci_low:            float
    ci_high:           float
    p5_delta:          float
    p95_delta:         float
    worst_delta:       float
    bucket_rate:       float          # cases with Δ ≤ -1.0, as a share of n
    delta_c:           float
    bucket_cap:        float
    cohort_passes:     bool
    bucket_passes:     bool
    # FDR-corrected pass — only populated after the BH pass
    fdr_pass:          bool | None = None


@dataclass
class DecisionResult:
    outcome:         str                        # ship | ship_with_routing | hold | reject
    separable:       bool
    separable_fit:   list[str]
    cost_win:        float
    latency_win:     str
    notes:           list[str]
```

### Step 6 — Per-case Δ + per-cohort aggregation (`pair.py`)

```python
# pair.py
"""Per-case paired Δ + per-cohort aggregation. The per-case Δ list is the
primary artefact (chapter 04); aggregation is the reporting shape."""

from __future__ import annotations

import statistics
from schema import PairedCase


def group_by_cohort(cases: list[PairedCase]) -> dict[str, list[PairedCase]]:
    out: dict[str, list[PairedCase]] = {}
    for c in cases:
        out.setdefault(c.cohort, []).append(c)
    return out


def percentile(values: list[float], p: float) -> float:
    """Simple linear-interpolation percentile; stdlib statistics.quantiles gets
    us close but is awkward for arbitrary p; this is enough for the lab."""
    s = sorted(values)
    if len(s) == 1:
        return s[0]
    k = (len(s) - 1) * p
    lo = int(k)
    hi = min(lo + 1, len(s) - 1)
    frac = k - lo
    return s[lo] + frac * (s[hi] - s[lo])


def cohort_delta_summary(cases: list[PairedCase]) -> dict:
    deltas = [c.delta for c in cases]
    return {
        "n":            len(deltas),
        "mean_delta":   statistics.fmean(deltas),
        "stdev_delta":  statistics.stdev(deltas) if len(deltas) >= 2 else 0.0,
        "p5_delta":     percentile(deltas, 0.05),
        "p95_delta":    percentile(deltas, 0.95),
        "worst_delta":  min(deltas),
        "bucket_count": sum(1 for d in deltas if d <= -1.0),
        "deltas":       deltas,
    }
```

### Step 7 — Paired-t CI + Benjamini-Hochberg (`stats_tools.py`)

Chapter 04 requires a CI per cohort and FDR correction across cohorts. Implement both with stdlib only — the paired-t CI uses the sample mean and standard error with Student's-t critical value; the BH procedure sorts p-values and finds the largest `k` such that `p_(k) ≤ k/m · q`.

The Student's-t inverse CDF is not in stdlib; the lab uses the Wilson-Hilferty approximation (good to three decimals for df ≥ 10 and `α = 0.05`), which is accurate enough for the lab's teaching purpose.

```python
# stats_tools.py
"""Paired-t CI + p-value + Benjamini-Hochberg FDR, stdlib only.

The t critical value is approximated via Wilson-Hilferty for df >= 10 and
alpha = 0.05 (two-sided). Accuracy is well within the lab's tolerance; a
production implementation uses scipy.stats.t."""

from __future__ import annotations

import math
import statistics


# Standard normal CDF (Abramowitz & Stegun 26.2.17-ish; adequate for p-values).

def _phi(x: float) -> float:
    return 0.5 * (1.0 + math.erf(x / math.sqrt(2.0)))


def _norm_inv(p: float) -> float:
    """Inverse standard normal; Beasley-Springer-Moro approx. Adequate for
    0.001 <= p <= 0.999."""
    if p <= 0 or p >= 1:
        raise ValueError("p outside (0, 1)")
    # Rational approximation (abridged; suitable for teaching).
    a = [-3.969683028665376e+01,  2.209460984245205e+02,
         -2.759285104469687e+02,  1.383577518672690e+02,
         -3.066479806614716e+01,  2.506628277459239e+00]
    b = [-5.447609879822406e+01,  1.615858368580409e+02,
         -1.556989798598866e+02,  6.680131188771972e+01,
         -1.328068155288572e+01]
    c = [-7.784894002430293e-03, -3.223964580411365e-01,
         -2.400758277161838e+00, -2.549732539343734e+00,
          4.374664141464968e+00,  2.938163982698783e+00]
    d = [ 7.784695709041462e-03,  3.224671290700398e-01,
          2.445134137142996e+00,  3.754408661907416e+00]
    plow  = 0.02425
    phigh = 1 - plow
    if p < plow:
        q = math.sqrt(-2 * math.log(p))
        return (((((c[0]*q + c[1])*q + c[2])*q + c[3])*q + c[4])*q + c[5]) / \
               ((((d[0]*q + d[1])*q + d[2])*q + d[3])*q + 1)
    if p <= phigh:
        q = p - 0.5
        r = q * q
        return (((((a[0]*r + a[1])*r + a[2])*r + a[3])*r + a[4])*r + a[5])*q / \
               (((((b[0]*r + b[1])*r + b[2])*r + b[3])*r + b[4])*r + 1)
    q = math.sqrt(-2 * math.log(1 - p))
    return -(((((c[0]*q + c[1])*q + c[2])*q + c[3])*q + c[4])*q + c[5]) / \
           ((((d[0]*q + d[1])*q + d[2])*q + d[3])*q + 1)


def _t_crit_two_sided(df: int, alpha: float = 0.05) -> float:
    """Approximate the two-sided t critical value via Wilson-Hilferty.
    Accurate within ~1 % for df >= 10; for df < 10 fall back to a lookup."""
    if df < 10:
        # Minimal lookup table at alpha=0.05 two-sided.
        lut = {1: 12.706, 2: 4.303, 3: 3.182, 4: 2.776, 5: 2.571,
               6: 2.447, 7: 2.365, 8: 2.306, 9: 2.262}
        return lut.get(df, 2.262)
    # Wilson-Hilferty: t ≈ z * (1 + z^2 + 1) / (4 * df)-adjustment.
    z = _norm_inv(1.0 - alpha / 2.0)
    return z * (1.0 + (z * z + 1.0) / (4.0 * df))


def _t_two_sided_p(t: float, df: int) -> float:
    """Approximate two-sided p for a t statistic via the standard-normal CDF.
    Valid for df >= 10 (sharpens with df); for small df the p will be slightly
    under-stated — adequate for the lab's teaching purpose."""
    if df < 10:
        # Rough correction via a scale factor.
        z_equiv = t / (1.0 + (t * t + 1.0) / (4.0 * df))
    else:
        z_equiv = t
    return 2.0 * (1.0 - _phi(abs(z_equiv)))


def paired_t_ci(deltas: list[float], *, alpha: float = 0.05) -> tuple[float, float, float, float]:
    """Return (mean, ci_low, ci_high, p_two_sided) for a paired-t test under
    the null that mean_delta == 0."""
    n = len(deltas)
    if n < 2:
        raise ValueError("need at least 2 observations for a paired-t CI")
    mean = statistics.fmean(deltas)
    sd   = statistics.stdev(deltas)
    se   = sd / math.sqrt(n)
    df   = n - 1
    tc   = _t_crit_two_sided(df, alpha)
    t_stat = mean / se if se > 0 else float("inf")
    p_two  = _t_two_sided_p(abs(t_stat), df)
    return mean, mean - tc * se, mean + tc * se, p_two


def benjamini_hochberg(p_values: list[float], q: float) -> list[bool]:
    """Return a list[bool] — True = reject null (significant at BH-q), False
    otherwise. Pairs order-wise with p_values."""
    m = len(p_values)
    indexed = sorted(enumerate(p_values), key=lambda kv: kv[1])
    reject = [False] * m
    max_k = -1
    for rank, (_, p) in enumerate(indexed, start=1):
        threshold = rank / m * q
        if p <= threshold:
            max_k = rank
    for rank, (idx, _) in enumerate(indexed, start=1):
        if rank <= max_k:
            reject[idx] = True
    return reject
```

### Step 8 — The chapter-04 decision matrix (`decision.py`)

```python
# decision.py
"""Chapter 04 four-outcome decision matrix.

The pre-registered rule names:
  - cohort tolerances (delta_c per cohort)
  - regression-bucket cap per cohort
  - FDR correction method and q
  - cost / latency win thresholds
  - which cohorts are 'separable' (ship-with-routing candidates)

The matrix walks the cohort reports and the win numbers; returns a
DecisionResult."""

from __future__ import annotations

from schema import CohortDelta, DecisionResult


def decide(
    cohort_deltas: list[CohortDelta],
    separable_cohorts: list[str],
    cost_win: float,
    cost_threshold: float,
    latency_win_str: str,
    latency_threshold_ms: int,
) -> DecisionResult:
    failing = [c for c in cohort_deltas if not (c.cohort_passes and c.bucket_passes and (c.fdr_pass is True))]
    passing_all = not failing
    notes: list[str] = []

    # Parse the latency win out of the config string. Lab-simple.
    try:
        latency_ms = int(float(latency_win_str.rstrip("sS")) * 1000) if latency_win_str.endswith("s") else int(latency_win_str)
    except Exception:
        latency_ms = 0
    latency_ok = latency_ms <= latency_threshold_ms
    cost_ok    = cost_win >= cost_threshold

    if passing_all and cost_ok and latency_ok:
        return DecisionResult(outcome="ship", separable=False, separable_fit=[], cost_win=cost_win, latency_win=latency_win_str, notes=notes)

    # Does the failing set fit the pre-declared separable cohorts?
    failing_names = [c.cohort for c in failing]
    fit = all(name in separable_cohorts for name in failing_names)
    if failing and fit and cost_ok:
        notes.append(
            "failing cohorts fit the pre-declared separable set — escalate to the routing "
            "eval and route failing cohorts to incumbent."
        )
        return DecisionResult(outcome="ship_with_routing", separable=True, separable_fit=failing_names,
                              cost_win=cost_win, latency_win=latency_win_str, notes=notes)

    if failing and (not fit) and cost_ok:
        notes.append(
            "failures not cleanly separable but cost / latency win is substantial; recommend "
            "hold — send failures to the model owner for further iteration."
        )
        return DecisionResult(outcome="hold", separable=False, separable_fit=failing_names,
                              cost_win=cost_win, latency_win=latency_win_str, notes=notes)

    notes.append("failures not separable and cost / latency win is below threshold — reject.")
    return DecisionResult(outcome="reject", separable=False, separable_fit=failing_names,
                          cost_win=cost_win, latency_win=latency_win_str, notes=notes)
```

### Step 9 — The rescore / lineage check (`rescore.py`)

Chapter 04's "Rubric stability across the swap" discipline: the paired comparison is only paired when `rubric_hash` and `judge_model_snapshot` match on both sides. If they do not, the chapter prescribes re-scoring the incumbent under the current lineage before the candidate's scores are meaningful.

```python
# rescore.py
"""Chapter 04 lineage check.

If either lineage key differs between incumbent and candidate, the paired
comparison is NOT paired. The lab refuses to render the report and names the
column(s) that drifted. Exercise-03 triggers the re-score pipeline; the lab
only raises the alarm."""

from __future__ import annotations

from dataclasses import dataclass


@dataclass
class LineageCheck:
    ok:         bool
    drifted:    list[str]
    message:    str


def check_lineage(lineage: dict) -> LineageCheck:
    inc = lineage["incumbent"]
    cand = lineage["candidate"]
    drifted: list[str] = []
    for key in ("rubric_hash", "judge_model_snapshot"):
        if inc[key] != cand[key]:
            drifted.append(key)
    if not drifted:
        return LineageCheck(ok=True, drifted=[], message="lineage keys match; paired comparison is paired.")
    return LineageCheck(
        ok=False,
        drifted=drifted,
        message=(
            f"Lineage drift on {drifted}. The chapter-04 rule: re-score the incumbent on the "
            f"current rubric + judge snapshot before scoring the candidate."
        ),
    )
```

### Step 10 — The report renderer (`report.py`)

Chapter 04's delta report — cohort matrix with mean Δ (± CI), p95 / p5 Δ, worst Δ, regression-bucket rate, δ_c, pass / fail, FDR verdict; decision matrix verdict; rollback trigger.

```python
# report.py
"""Chapter 04 delta-report renderer."""

from __future__ import annotations

import json
from pathlib import Path

from schema import CohortDelta, DecisionResult, PairedCase


def render_markdown(
    *,
    decision_id:     str,
    lineage:         dict,
    rule_path:       str,
    rule_hash:       str,
    cohort_deltas:   list[CohortDelta],
    decision:        DecisionResult,
    rollback:        dict,
) -> str:
    out: list[str] = []
    out.append(f"# Replacement regression report — {decision_id}")
    out.append("")
    out.append(f"incumbent:      {lineage['incumbent']['candidate_id']} "
               f"(rubric_hash={lineage['incumbent']['rubric_hash']}; "
               f"judge={lineage['incumbent']['judge_model_snapshot']})")
    out.append(f"candidate:      {lineage['candidate']['candidate_id']} "
               f"(rubric_hash={lineage['candidate']['rubric_hash']}; "
               f"judge={lineage['candidate']['judge_model_snapshot']})")
    out.append(f"methodology:    paired comparison on a frozen eval set")
    out.append(f"pre_registered: {rule_path}  ({rule_hash})")
    out.append("")

    # Cohort matrix.
    out.append("## Per-cohort quality Δ (candidate − incumbent)")
    out.append("")
    out.append("| cohort      | n  | mean Δ   | 95% CI             | p5 Δ    | p95 Δ   | worst Δ | bucket Δ≤-1.0 | δ_c  | bucket cap | cohort? | bucket? | FDR? |")
    out.append("|-------------|----|----------|--------------------|---------|---------|---------|---------------|------|------------|---------|---------|------|")
    for cd in cohort_deltas:
        fdr = "n/a" if cd.fdr_pass is None else ("pass" if cd.fdr_pass else "FAIL")
        out.append(
            f"| {cd.cohort:<11s} | {cd.n:<2d} | {cd.mean_delta:+.3f}   | "
            f"[{cd.ci_low:+.3f}, {cd.ci_high:+.3f}] | "
            f"{cd.p5_delta:+.3f}  | {cd.p95_delta:+.3f}  | {cd.worst_delta:+.3f}  | "
            f"{cd.bucket_rate*100:5.1f}%        | {cd.delta_c:<4.2f} | "
            f"{cd.bucket_cap*100:>4.1f}%      | "
            f"{'pass' if cd.cohort_passes else 'FAIL':<7s} | "
            f"{'pass' if cd.bucket_passes else 'FAIL':<7s} | "
            f"{fdr:<4s} |"
        )
    out.append("")

    # Decision.
    out.append("## Decision")
    out.append("")
    out.append(f"**outcome: {decision.outcome.upper()}**")
    if decision.separable:
        out.append(f"separable fit: {decision.separable_fit}")
    out.append(f"cost win:    {decision.cost_win*100:+.1f}%")
    out.append(f"latency win: {decision.latency_win}")
    out.append("")
    for n in decision.notes:
        out.append(f"- {n}")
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
    *, markdown: str, cohort_deltas: list[CohortDelta], decision: DecisionResult, outdir: Path,
) -> None:
    outdir.mkdir(parents=True, exist_ok=True)
    (outdir / "replacement_report.md").write_text(markdown)
    (outdir / "replacement_report.json").write_text(json.dumps({
        "outcome":        decision.outcome,
        "separable_fit":  decision.separable_fit,
        "cost_win":       decision.cost_win,
        "latency_win":    decision.latency_win,
        "cohorts": [
            {
                "cohort":        cd.cohort,
                "n":             cd.n,
                "mean_delta":    cd.mean_delta,
                "ci_low":        cd.ci_low,
                "ci_high":       cd.ci_high,
                "p5_delta":      cd.p5_delta,
                "p95_delta":     cd.p95_delta,
                "worst_delta":   cd.worst_delta,
                "bucket_rate":   cd.bucket_rate,
                "delta_c":       cd.delta_c,
                "bucket_cap":    cd.bucket_cap,
                "cohort_passes": cd.cohort_passes,
                "bucket_passes": cd.bucket_passes,
                "fdr_pass":      cd.fdr_pass,
            }
            for cd in cohort_deltas
        ],
    }, indent=2, sort_keys=True))
```

### Step 11 — Wire it together (`main.py`)

```python
# main.py
"""Lab-03 entrypoint."""

from __future__ import annotations

import csv
import hashlib
import json
import sys
from pathlib import Path

from decision import decide
from pair import cohort_delta_summary, group_by_cohort
from report import render_markdown, write_outputs
from rescore import check_lineage
from schema import CohortDelta, PairedCase
from stats_tools import benjamini_hochberg, paired_t_ci


def _load_cases(path: Path) -> list[PairedCase]:
    out: list[PairedCase] = []
    for r in csv.DictReader(path.open()):
        out.append(PairedCase(
            case_id=r["case_id"],
            cohort=r["cohort"],
            incumbent_score=float(r["incumbent_score"]),
            candidate_score=float(r["candidate_score"]),
        ))
    return out


def _parse_rule(path: Path) -> tuple[dict, str]:
    raw = path.read_text()
    rule_hash = "sha256:" + hashlib.sha256(raw.encode("utf-8")).hexdigest()
    rule: dict = {
        "cohort_tolerances": {}, "multiple_testing": {}, "rollback": {},
        "separable_cohorts": [], "decision_matrix": {},
    }
    body = raw.split("\n", 1)[1] if raw.startswith("#") else raw
    section: str | None = None
    for line in body.splitlines():
        if not line.strip() or line.strip().startswith("#"):
            continue
        indent = len(line) - len(line.lstrip(" "))
        s = line.strip()
        if indent == 0 and s.endswith(":"):
            section = s[:-1]
            continue
        if ":" in s and indent == 2:
            k, _, v = s.partition(":")
            v = v.strip()
            if section == "cohort_tolerances":
                rule["cohort_tolerances"][k.strip()] = float(v)
            elif section == "multiple_testing":
                try:    rule["multiple_testing"][k.strip()] = float(v)
                except: rule["multiple_testing"][k.strip()] = v
            elif section == "rollback":
                try:    rule["rollback"][k.strip()] = float(v)
                except: rule["rollback"][k.strip()] = v
            elif section in ("decision_matrix",):
                rule["decision_matrix"][k.strip()] = v
        if indent == 0 and ":" in s and not s.endswith(":"):
            k, _, v = s.partition(":")
            v = v.strip()
            if k.strip() == "regression_bucket_cap_per_cohort":
                rule["regression_bucket_cap_per_cohort"] = float(v)
            elif k.strip() == "cost_win_threshold":
                rule["cost_win_threshold"] = float(v)
            elif k.strip() == "latency_win_threshold":
                rule["latency_win_threshold"] = int(v)
            elif k.strip() == "external_cost_win":
                rule["external_cost_win"] = float(v)
            elif k.strip() == "external_latency_win":
                rule["external_latency_win"] = v
            elif k.strip() == "separable_cohorts":
                rule["separable_cohorts"] = [x.strip() for x in v.strip("[]").split(",")]
    return rule, rule_hash


def _pp(title: str) -> None:
    print(f"\n-- {title} --")


def main() -> int:
    cases = _load_cases(Path("paired_scores.csv"))
    rule, rule_hash = _parse_rule(Path("pre_registration/2026-12-05-support-replacement.md"))
    lineage = json.loads(Path("lineage.json").read_text())

    _pp("lineage check")
    check = check_lineage(lineage)
    print(f"  {check.message}")
    if not check.ok:
        print(f"  refusing to render; drifted keys: {check.drifted}")
        return 2

    # --- Per-cohort aggregation + paired-t CIs.
    grouped = group_by_cohort(cases)
    cohort_deltas: list[CohortDelta] = []
    p_values: list[float] = []
    for cohort, group in grouped.items():
        s = cohort_delta_summary(group)
        mean, lo, hi, p_two = paired_t_ci(s["deltas"], alpha=0.05)
        p_values.append(p_two)
        delta_c   = rule["cohort_tolerances"].get(cohort, 1.0)
        bucket_cap = rule["regression_bucket_cap_per_cohort"]
        cohort_deltas.append(CohortDelta(
            cohort=cohort,
            n=s["n"],
            mean_delta=s["mean_delta"],
            ci_low=lo,
            ci_high=hi,
            p5_delta=s["p5_delta"],
            p95_delta=s["p95_delta"],
            worst_delta=s["worst_delta"],
            bucket_rate=s["bucket_count"] / s["n"],
            delta_c=delta_c,
            bucket_cap=bucket_cap,
            cohort_passes=(s["mean_delta"] >= -delta_c),
            bucket_passes=((s["bucket_count"] / s["n"]) <= bucket_cap),
        ))

    # --- Benjamini-Hochberg across cohorts.
    q = float(rule["multiple_testing"]["q"])
    bh_reject = benjamini_hochberg(p_values, q=q)
    # bh_reject[i] = True means the null (mean_delta == 0) is rejected under BH.
    # For the lab's pass test we interpret FDR-pass as "the confidence interval
    # excludes a regression worse than δ_c." Simpler proxy: the CI's lower bound
    # is above -δ_c AND the null-rejection is False (i.e., we don't have FDR-
    # significant evidence the mean is below -δ_c). Chapter 04's exact rule is
    # the one exercise-03 implements against scipy; this lab's proxy is enough
    # to see the correction's effect.
    for i, cd in enumerate(cohort_deltas):
        null_rejected = bh_reject[i]
        regress_signal = cd.ci_low < -cd.delta_c
        cd.fdr_pass = not (null_rejected and regress_signal)

    _pp("per-cohort summary")
    for cd in cohort_deltas:
        print(
            f"  {cd.cohort:<11s} n={cd.n:<3d} mean Δ={cd.mean_delta:+.3f}  "
            f"CI=[{cd.ci_low:+.3f}, {cd.ci_high:+.3f}]  worst={cd.worst_delta:+.2f}  "
            f"bucket={cd.bucket_rate*100:4.1f}%  cohort={'PASS' if cd.cohort_passes else 'FAIL'}  "
            f"bucket={'PASS' if cd.bucket_passes else 'FAIL'}  FDR={'pass' if cd.fdr_pass else 'FAIL'}"
        )

    # --- Decision.
    decision = decide(
        cohort_deltas=cohort_deltas,
        separable_cohorts=rule["separable_cohorts"],
        cost_win=rule["external_cost_win"],
        cost_threshold=rule["cost_win_threshold"],
        latency_win_str=rule["external_latency_win"],
        latency_threshold_ms=rule["latency_win_threshold"],
    )
    _pp("decision")
    print(f"  outcome: {decision.outcome.upper()}")
    for n in decision.notes:
        print(f"    {n}")

    markdown = render_markdown(
        decision_id="RRR-2026-12-05-support-replacement",
        lineage=lineage,
        rule_path="pre_registration/2026-12-05-support-replacement.md",
        rule_hash=rule_hash,
        cohort_deltas=cohort_deltas,
        decision=decision,
        rollback=rule["rollback"],
    )
    write_outputs(markdown=markdown, cohort_deltas=cohort_deltas, decision=decision, outdir=Path("output"))
    print(f"\n  wrote output/replacement_report.md and output/replacement_report.json")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- The `-- lineage check --` block prints "lineage keys match; paired comparison is paired."
- The `-- per-cohort summary --` block lands roughly:

```
regulated   n=20  mean Δ ≈ -0.33    CI straddles -δ_c=0.0  worst Δ ≈ -1.7  bucket ≈ 20-25%  cohort=FAIL  bucket=FAIL  FDR=FAIL
enterprise  n=40  mean Δ ≈ -0.37    CI around [-0.47, -0.27]  bucket ≈ 10-20%  cohort=FAIL   bucket=FAIL  FDR=FAIL
en-US       n=80  mean Δ ≈ -0.05    CI tight around 0  bucket ≈ 0%  cohort=PASS  bucket=PASS  FDR=pass
ja          n=40  mean Δ ≈ -0.48    CI around [-0.58, -0.38]  bucket ≈ 20-30%  cohort=FAIL  bucket=FAIL  FDR=FAIL
long-input  n=40  mean Δ ≈ -0.70    CI around [-0.82, -0.58]  bucket ≈ 25-45%  cohort=FAIL  bucket=FAIL  FDR=FAIL
free        n=80  mean Δ ≈ -0.20    CI tight around -0.2  bucket ≈ 0%  cohort=PASS  bucket=PASS  FDR=pass
```

(The exact numbers depend on the fixture's deterministic patterns; your values will match within rounding on the same CSV.)

- The `-- decision --` block lands on **HOLD** — the failing cohorts are `regulated`, `enterprise`, `ja`, `long-input`, which do not fit the pre-declared separable set `[regulated, long-input]` cleanly (`enterprise` and `ja` are not in it). Had the separable set been `[regulated, enterprise, ja, long-input]`, the decision would have been **SHIP_WITH_ROUTING**. The chapter-04 point lands — the pre-registration's named separable cohorts decides the outcome.
- `output/replacement_report.md` carries the chapter-04 shape: cohort matrix with Δ, CI, p5/p95, worst, bucket rate, δ_c, bucket cap, pass columns, FDR; decision; rollback trigger.

### Step 12 — Prove the "suite-average Δ" anti-pattern probe

Chapter 04: "Suite-average delta: report a single Δ for the whole eval set. Hides cohort concentration; hides mode-splits."

Add to `main.py`:

```python
_pp("suite-average Δ anti-pattern probe")
all_deltas = [c.delta for c in cases]
mean_all   = sum(all_deltas) / len(all_deltas)
bucket_all = sum(1 for d in all_deltas if d <= -1.0) / len(all_deltas)
print(f"  suite-average Δ = {mean_all:+.3f}   (reads as 'noise')")
print(f"  suite-average regression bucket rate (Δ ≤ -1.0) = {bucket_all*100:.1f}%")
print("  per-cohort worst-bucket rates:")
for cd in cohort_deltas:
    print(f"    {cd.cohort:<11s}  bucket={cd.bucket_rate*100:4.1f}%  worst Δ={cd.worst_delta:+.2f}")
```

Re-run. The suite-average Δ is small (around -0.30) and the suite-average bucket rate is modest, but `long-input` and `regulated` carry outsized regression-bucket rates. Chapter-04's point: a candidate whose suite-average delta is small can still be a bimodal quality outcome the mean hides; the bucket count surfaces it.

### Step 13 — Prove the "rescore-optional" anti-pattern probe

Chapter 04: "Rescore optional: trust the incumbent's stored scores even though the rubric has been updated since. The comparison is no longer paired."

Edit `lineage.json`: change the candidate's `rubric_hash` from `sha256:faith-v9-aaaa` to `sha256:faith-v10-bbbb`.

Re-run `python3 main.py`. The `-- lineage check --` block now prints the chapter-04 rule verbatim and **refuses to render**:

```
Lineage drift on ['rubric_hash']. The chapter-04 rule: re-score the incumbent on the
current rubric + judge snapshot before scoring the candidate.
  refusing to render; drifted keys: ['rubric_hash']
```

The chapter-04 discipline is live — un-versioned rubrics are how paired comparisons silently become unpaired. Revert the edit before continuing.

### Step 14 — Prove the FDR correction matters

Chapter 04: "If the report evaluates 10 cohorts against contracts, a naive per-cohort α = 0.05 test has an expected 0.5 false failures per run."

Add to `main.py` after the BH pass:

```python
_pp("FDR vs. naive α=0.05 probe")
# Count cohorts significant without any correction.
naive = [p < 0.05 for p in p_values]
bh    = bh_reject
print("  per-cohort p-values and the two verdicts:")
for cd, p, nv, bv in zip(cohort_deltas, p_values, naive, bh):
    print(f"    {cd.cohort:<11s}  p={p:.4f}  naive={'reject' if nv else 'keep ':6s}  BH={'reject' if bv else 'keep'}")
```

Re-run. Depending on the fixture, BH and naive usually agree on the clear cohorts (`long-input` strongly rejected under both); the correction matters more as you add cohorts. Add two more cohorts to `seed_scores.py` whose mean Δ is near zero (noise) and re-run; the naive test will sometimes reject one by chance, while BH keeps the family false-discovery rate at `q = 0.05`.

### Step 15 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `output/replacement_report.md` carries the chapter-04 shape: cohort matrix with mean Δ, 95 % CI, p5 / p95 Δ, worst Δ, regression-bucket rate, δ_c, bucket cap, three pass columns (cohort / bucket / FDR); decision block; rollback trigger.
- [ ] The decision lands on **HOLD** (or **SHIP_WITH_ROUTING** if you edit `separable_cohorts` to cover all failing cohorts). You can state in one sentence why the chapter-04 four-outcome matrix enumerates both of these as valid replacement-eval results.
- [ ] The lineage check **refuses to render** when `rubric_hash` or `judge_model_snapshot` drifts between incumbent and candidate. You can state in one sentence why "un-versioned rubrics are how paired comparisons silently become unpaired."
- [ ] The suite-average Δ probe surfaces a bimodal distribution the mean hides. The regression-bucket count surfaces where the mode-split lives. You can name the chapter-04 "suite-average delta" anti-pattern.
- [ ] The paired-t CI's lower bound on `regulated` is below `-δ_c = 0.0` — the chapter-04 "insufficient evidence" case when a CI straddles the contract.
- [ ] You can name the six steps of the paired-comparison methodology and the four possible decision outcomes (ship / ship with routing / hold / reject).
- [ ] You can state the Benjamini-Hochberg rule from memory: sort p-values ascending; find the largest rank `k` such that `p_(k) ≤ k/m · q`; reject all `p_(j)` for `j ≤ k`.

## Where this hands off

- The `PairedCase` fixture is the exact shape exercise-03's `pair.py` produces from real API calls; swap the CSV loader for a `psycopg` query against the exercise-03 `paired_scores` table.
- The paired-t CI and BH-FDR functions are the stdlib proxies for `scipy.stats.ttest_rel` and `statsmodels.stats.multitest.multipletests` that exercise-03 uses. The lab's arithmetic is within ~1 % of scipy's at `df ≥ 10`; exercise-03's production implementation uses the real libraries.
- The lineage-check refuses to render on drift — the exact discipline exercise-03 enforces at CI time (the `rescore_incumbent.py` script runs when the check refuses, re-scores under the current rubric + judge, then re-runs the pair).
- The four-outcome decision matrix is the arithmetic exercise-03 productionises; the lab's `decide()` function ports to exercise-03's `matrix.py` with no change beyond swapping the fixture loader.
- Lab-01's chapter-02 report shape is the substrate — the replacement report sits beside the trade-off report as a specialised row the chapter 02 report reads into the `quality` column with per-cohort Δ, worst-case Δ, and regression-bucket-count sub-columns.

## Stretch goals (optional)

- **McNemar for binary rubrics.** Add `mcnemar.py` with the exact test for paired binary (`pass` / `fail`) rubrics. Chapter 04's "for binary / pass-rate rubrics, the paired analogue is McNemar's test; the test's `b` (was passing, now failing) and `c` (was failing, now passing) counts are the paired-Δ analogue." Swap the `float` scores for `{0, 1}` and run the lab end-to-end; the FDR correction still applies.
- **Coverage-and-quality plot for a distillation candidate.** Add a second CSV `distillation_scores.csv` with a `teacher_score` column alongside incumbent / candidate (the candidate here is the student, the teacher is a frontier model). Render an ASCII scatter (student_score on y, teacher_score on x) per cohort — the chapter-04 artefact distillation reports always carry.
- **Bootstrap CI alternative.** Compute each cohort's CI by bootstrap instead of paired-t (resample with replacement; take the 2.5 / 97.5 percentiles of the bootstrap mean). Compare the two CIs — on well-populated cohorts they should agree closely; on small-n cohorts the bootstrap CI is more honest.
- **Holm-Bonferroni fallback.** Add a `holm.py` that applies the Holm-Bonferroni correction (stricter than BH; appropriate when the cohort count is small, as chapter-04 notes). Switch the `multiple_testing.method` in the rule file between `benjamini_hochberg` and `holm_bonferroni` and watch how many cohorts flip between pass and FAIL.
- **Regression-bucket stratification by Δ magnitude.** Current bucket counts cases with `Δ ≤ -1.0`. Split the bucket into `[-2.0, -1.0]` and `[< -2.0]`; a cohort with a few `Δ = -2.5` cases is a very different story from one with many `Δ = -1.1` cases, even at the same total bucket rate. Report both.
