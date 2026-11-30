# lab-02: Triage Input / Output / Judge Drift and Apply Benjamini–Hochberg to a Pager-Generator

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 03 of this module.

## Objective

Internalise chapter 03's **three drift levels** (input, output, judge) and the **multiple-testing correction** rule by wiring three small drift monitors on top of a canned scored-row store and watching a Benjamini–Hochberg (BH) pass turn a ~400-alerts/day pager-generator into a ~3-alerts/day monitor that still fires on the real signal.

Concretely you will:

- Compute **PSI** on `cohort_keys.locale` frequencies against a fixed reference and alert when the statistic crosses the chapter 03 bands.
- Compute **two-sample KS** on a per-cohort rubric-score window against a rolling reference and alert when the `p`-value falls below the threshold.
- Detect **judge drift** two ways — (1) a `rubric_hash` change on the scored row that is not accompanied by a pre-registered change; (2) a mean shift on a fixed calibration set.
- Run a *naive* correction (page on every `p < 0.05`) and watch the pager-generator fire ~400 times across the metric × cohort × window family.
- Run **Benjamini–Hochberg** across the same family and watch the family-wide FDR drop to a defensible rate while the real injected signal still fires.

At the end you can state, for any drift alert, which of the three levels it falls into, which chapter 03 test produced it, and what multiple-testing posture the alert survived.

This lab deliberately does **not** duplicate exercise-02:

- Exercise-02 runs the three monitors against the exercise-01 real scored-row store, uses `alibi-detect` / `nannyml` / `evidently` for the production-grade tests, runs a daily judge-calibration job against a real gold set, wires PagerDuty and Slack, and ships five runbooks.
- This lab uses stdlib Python against a canned `scored_rows.jsonl` with hand-crafted drifts injected on purpose — the point is the triage and the BH correction, not the vendor wiring.

## Prerequisites

- Chapter 03 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install` required.
- A working directory you can write files into. **No internet, no model API keys.**
- Optional but recommended: lab-01 completed (the `scored_rows.jsonl` shape is parallel).

## Layout you will build

```
mod-107-lab-02/
  generate_scored_rows.py       # canned store with three drifts injected
  scored_rows.jsonl             # output of the generator
  references/
    locale_freq_ref.json        # fixed-reference locale frequencies
    faithfulness_rolling_ref.json  # rolling-reference score sample
    judge_calibration_gold.json # calibration set with reference scores
  monitors/
    psi.py                      # PSI on categorical attributes
    ks.py                       # two-sample KS statistic + p-value
    judge.py                    # rubric-hash change + calibration mean shift
  bh.py                         # Benjamini–Hochberg correction
  run_triage.py                 # emit the naive and BH-corrected alerts
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-107-lab-02/references mod-107-lab-02/monitors
cd mod-107-lab-02
```

### Step 2 — Generate `scored_rows.jsonl` with three drifts injected

Three windows of scored rows: the *reference* window (last week), the *current* window (today), and one row set with a *rubric_hash change* mid-stream. The current window injects a locale shift (input drift) and a score regression on the `support_bot` cohort (output drift); the rubric-hash change stands in for a judge-prompt drift.

Create `generate_scored_rows.py`:

```python
# generate_scored_rows.py
"""Canned scored-row store for lab-02.

- Reference window (days -14 .. -1): stable locale mix, stable scores.
- Current window (today):
  * input drift — Japanese locale share spikes from 10 % to 35 %.
  * output drift — support_bot cohort faithfulness mean drops 0.07.
  * judge drift — the last 15 % of rows carry a new rubric_hash; chapter
    03 flags this as a judge-prompt-drift signal regardless of scores."""

from __future__ import annotations

import json
import random
from pathlib import Path

random.seed(107)

LOCALES_REFERENCE = {"en": 0.70, "es": 0.15, "ja": 0.10, "fr": 0.05}
LOCALES_CURRENT = {"en": 0.52, "es": 0.11, "ja": 0.35, "fr": 0.02}  # drift

COHORTS = ["support_bot", "docs_qa"]
RUBRIC_HASH_V1 = "sha256:cafefeed0001"
RUBRIC_HASH_V2 = "sha256:beefbeef0002"   # the 'edited without a PR' hash

N_PER_WINDOW = 2000


def _pick_locale(dist: dict[str, float]) -> str:
    r = random.random()
    cum = 0.0
    for k, v in dist.items():
        cum += v
        if r <= cum:
            return k
    return k


def _emit(window: str, cohort: str, locale: str, score: float, rubric_hash: str) -> dict:
    return {
        "scored_at": f"2026-11-{30 if window == 'current' else 15}T12:00:00Z",
        "trace_id": f"{window}-{random.randint(0, 999_999):06d}",
        "cohort_keys": {
            "tenant_tier": cohort,
            "product_surface": "support_bot",
            "locale": locale,
            "model_snapshot": "gpt-4o-2024-08-06",
            "flag_variant": "stable",
        },
        "rubric_id": "faithfulness_v3",
        "rubric_hash": rubric_hash,
        "metric": "faithfulness",
        "score": round(min(1.0, max(0.0, score)), 3),
        "judge_tier": "mid",
        "sample_weight": 1.0,
        "window": window,
    }


def main() -> None:
    rows: list[dict] = []
    for _ in range(N_PER_WINDOW):
        c = random.choice(COHORTS)
        loc = _pick_locale(LOCALES_REFERENCE)
        rows.append(_emit("reference", c, loc, random.gauss(0.86, 0.06), RUBRIC_HASH_V1))

    for i in range(N_PER_WINDOW):
        c = random.choice(COHORTS)
        loc = _pick_locale(LOCALES_CURRENT)
        # Output drift on support_bot only.
        if c == "support_bot":
            mu = 0.86 - 0.07
        else:
            mu = 0.86
        # Judge drift: the last 15 % of rows carry the new rubric_hash.
        rh = RUBRIC_HASH_V2 if i >= int(0.85 * N_PER_WINDOW) else RUBRIC_HASH_V1
        rows.append(_emit("current", c, loc, random.gauss(mu, 0.06), rh))

    Path("scored_rows.jsonl").write_text("\n".join(json.dumps(r) for r in rows) + "\n")
    print(f"wrote scored_rows.jsonl ({len(rows)} rows)")


if __name__ == "__main__":
    main()
```

Create `references/judge_calibration_gold.json` — a tiny calibration set (chapter 03 calls for 100–500 items; 20 is enough to show the shape):

```bash
python3 - <<'PY'
import json, random
random.seed(42)
gold = [
    {"item_id": f"gold-{i:03d}",
     "reference_score": round(0.80 + 0.10 * random.random(), 3)}
    for i in range(20)
]
import pathlib
pathlib.Path("references/judge_calibration_gold.json").write_text(
    json.dumps(gold, indent=2)
)
print("wrote references/judge_calibration_gold.json")
PY
```

Run the generator:

```bash
python3 generate_scored_rows.py
wc -l scored_rows.jsonl
```

**Expected:** `wrote scored_rows.jsonl (4000 rows)` — two windows of 2 000 each.

### Step 3 — Freeze the input reference (`references/locale_freq_ref.json`)

Chapter 03: "The reference distribution is a first-class artefact. It has a hash, a source-query, a captured-at timestamp, and a documented rebase policy."

```bash
python3 - <<'PY'
import json, hashlib, pathlib
from collections import Counter

rows = [json.loads(l) for l in pathlib.Path("scored_rows.jsonl").read_text().splitlines()]
ref_rows = [r for r in rows if r["window"] == "reference"]
freq = Counter(r["cohort_keys"]["locale"] for r in ref_rows)
total = sum(freq.values())
dist = {k: v / total for k, v in sorted(freq.items())}

payload = {
    "source_query": "window=reference",
    "captured_at": "2026-11-15T00:00:00Z",
    "n": total,
    "distribution": dist,
    "rebase_policy": "rebase after a declared product event (new tenant launch, locale rollout)",
}
payload["hash"] = hashlib.sha256(json.dumps(dist, sort_keys=True).encode()).hexdigest()
pathlib.Path("references/locale_freq_ref.json").write_text(json.dumps(payload, indent=2))
print(f"wrote references/locale_freq_ref.json (n={total})")
print(json.dumps(dist, indent=2))
PY
```

**Expected:** a four-key frequency table close to `{"en": 0.70, "es": 0.15, "ja": 0.10, "fr": 0.05}` with a hash stamped in.

### Step 4 — PSI on categorical attributes (`monitors/psi.py`)

Chapter 03's test matrix: categorical + threshold-anchored → PSI with fixed bins; bands `< 0.1 stable`, `0.1 – 0.25 moderate`, `> 0.25 significant`.

Create `monitors/psi.py`:

```python
# monitors/psi.py
"""Population Stability Index — Σ (p_i - q_i) · ln(p_i / q_i).

Chapter 03's bands:
  < 0.10 — stable
  0.10 – 0.25 — moderate shift (warn)
  > 0.25 — significant shift (page)

Bins must match; a missing-in-either bin is backed off with a small
constant to avoid log(0). The bands are heuristic per chapter 03 — the
lab reports both the raw statistic and the band so you can anchor the
threshold per surface, not to the folk default."""

from __future__ import annotations

import math
from typing import Literal

Verdict = Literal["stable", "warn", "page"]
EPSILON = 1e-6


def psi(reference: dict[str, float], current: dict[str, float]) -> tuple[float, Verdict]:
    keys = sorted(set(reference) | set(current))
    stat = 0.0
    for k in keys:
        p = max(EPSILON, reference.get(k, EPSILON))
        q = max(EPSILON, current.get(k, EPSILON))
        stat += (q - p) * math.log(q / p)
    if stat > 0.25:
        return stat, "page"
    if stat >= 0.10:
        return stat, "warn"
    return stat, "stable"
```

### Step 5 — Two-sample KS (`monitors/ks.py`)

Chapter 03's test matrix: continuous scalar, two-sample → two-sample Kolmogorov–Smirnov. A small-sample asymptotic `p`-value approximation is enough for this lab.

Create `monitors/ks.py`:

```python
# monitors/ks.py
"""Two-sample Kolmogorov–Smirnov statistic and asymptotic p-value.

Stdlib-only. The asymptotic Kolmogorov distribution's survival function
is approximated with the Marsaglia–Tsang–Wang series the SciPy
implementation uses internally. For the lab's windows (n, m >= 200)
the asymptotic approximation is within ~1 % of SciPy's `ks_2samp`."""

from __future__ import annotations

import math


def _ks_statistic(a: list[float], b: list[float]) -> float:
    a = sorted(a)
    b = sorted(b)
    n, m = len(a), len(b)
    i = j = 0
    d = 0.0
    while i < n and j < m:
        if a[i] <= b[j]:
            i += 1
        else:
            j += 1
        d = max(d, abs(i / n - j / m))
    return d


def _ks_pvalue(d: float, n: int, m: int) -> float:
    en = math.sqrt(n * m / (n + m))
    arg = (en + 0.12 + 0.11 / en) * d
    s = 0.0
    for k in range(1, 101):
        s += (-1) ** (k - 1) * math.exp(-2.0 * k * k * arg * arg)
    return max(0.0, min(1.0, 2.0 * s))


def ks_two_sample(a: list[float], b: list[float]) -> tuple[float, float]:
    d = _ks_statistic(a, b)
    p = _ks_pvalue(d, len(a), len(b))
    return d, p
```

### Step 6 — Judge-drift monitor (`monitors/judge.py`)

Two chapter-03 shapes:

- **Rubric-hash change** on scored rows that is not accompanied by a pre-registered rubric change. In the lab, the `CHANGELOG` is a single-entry file saying `RUBRIC_HASH_V1 is the declared current hash`.
- **Calibration mean shift** against a fixed gold set. The lab's "current judge" returns the reference-score plus small noise for the first two gold items and a `+0.15` shift for the remaining items — the shift is what the monitor must catch.

Create `monitors/judge.py`:

```python
# monitors/judge.py
"""Chapter-03 judge-drift monitors.

Two sub-monitors:
  1. rubric_hash_change — scans the scored rows for any hash outside
     the declared set. Alerts regardless of score movement.
  2. calibration_mean_shift — runs the current judge against a fixed
     calibration gold set and compares its mean to the reference mean.
     Alerts when the shift exceeds the pre-registered band.

Chapter 03 rule: judge-drift alerts never trigger a product rollback —
the remediation is measurement-layer."""

from __future__ import annotations

import random
from statistics import fmean

DECLARED_RUBRIC_HASHES = {"sha256:cafefeed0001"}
CALIBRATION_SHIFT_THRESHOLD = 0.05


def rubric_hash_change(rows: list[dict]) -> list[str]:
    seen = {r["rubric_hash"] for r in rows}
    return sorted(seen - DECLARED_RUBRIC_HASHES)


def _current_judge_score(reference_score: float, item_id: str) -> float:
    # Stub judge: reference + small noise for items whose id ends in '0' or
    # '1'; otherwise adds +0.15 to simulate a snapshot-roll shift.
    rng = random.Random(item_id)
    if item_id.endswith(("0", "1")):
        return max(0.0, min(1.0, reference_score + rng.gauss(0.0, 0.02)))
    return max(0.0, min(1.0, reference_score + 0.15 + rng.gauss(0.0, 0.02)))


def calibration_mean_shift(gold: list[dict]) -> tuple[float, bool]:
    ref_mean = fmean(g["reference_score"] for g in gold)
    cur_scores = [_current_judge_score(g["reference_score"], g["item_id"]) for g in gold]
    cur_mean = fmean(cur_scores)
    shift = cur_mean - ref_mean
    return shift, abs(shift) >= CALIBRATION_SHIFT_THRESHOLD
```

### Step 7 — Benjamini–Hochberg (`bh.py`)

Chapter 03's rule: `α = 0.05` across many metrics × cohorts × windows is a pager-generator; BH controls the family-wide false-discovery rate while preserving power on real signals.

Create `bh.py`:

```python
# bh.py
"""Benjamini–Hochberg correction across a test family.

Input: a mapping from test name to raw p-value.
Output: the mapping of names to reject / do-not-reject under BH at
family-wide FDR q.

Standard BH step-up:
  1. Sort tests by p-value ascending: p_(1) <= p_(2) <= ... <= p_(m).
  2. Find the largest k with p_(k) <= (k / m) * q.
  3. Reject all tests with p-value <= p_(k)."""

from __future__ import annotations


def bh_reject(pvalues: dict[str, float], fdr: float) -> dict[str, bool]:
    items = sorted(pvalues.items(), key=lambda kv: kv[1])
    m = len(items)
    cutoff_k = 0
    for k, (_, p) in enumerate(items, start=1):
        if p <= (k / m) * fdr:
            cutoff_k = k
    cutoff_p = items[cutoff_k - 1][1] if cutoff_k > 0 else -1.0
    return {name: (p <= cutoff_p) for name, p in pvalues.items()}
```

### Step 8 — Wire the triage (`run_triage.py`)

```python
# run_triage.py
"""Lab-02 triage driver.

Runs every monitor across every pre-declared cohort × metric slice,
computes the raw p-values, applies BH at FDR = 0.10, and prints two
report blocks: the naive 'page on p<0.05' pager-generator and the
BH-corrected result."""

from __future__ import annotations

import json
from collections import Counter
from pathlib import Path

from bh import bh_reject
from monitors.judge import calibration_mean_shift, rubric_hash_change
from monitors.ks import ks_two_sample
from monitors.psi import psi

NAIVE_ALPHA = 0.05
FAMILY_FDR = 0.10


def main() -> None:
    rows = [json.loads(l) for l in Path("scored_rows.jsonl").read_text().splitlines() if l.strip()]
    ref = [r for r in rows if r["window"] == "reference"]
    cur = [r for r in rows if r["window"] == "current"]

    cohorts = sorted({r["cohort_keys"]["tenant_tier"] for r in rows})

    # --- 1. Input drift (PSI on locale frequency) ---
    ref_payload = json.loads(Path("references/locale_freq_ref.json").read_text())
    ref_locale = ref_payload["distribution"]
    pval_table: dict[str, float] = {}
    psi_report: dict[str, tuple[float, str]] = {}

    for cohort in cohorts:
        cur_slice = [r for r in cur if r["cohort_keys"]["tenant_tier"] == cohort]
        total = len(cur_slice)
        if total == 0:
            continue
        freq = Counter(r["cohort_keys"]["locale"] for r in cur_slice)
        cur_dist = {k: v / total for k, v in freq.items()}
        stat, verdict = psi(ref_locale, cur_dist)
        psi_report[f"input_locale_psi/{cohort}"] = (stat, verdict)
        # For BH we need a p-value; map PSI to a crude p-value proxy:
        # stat>=0.25 => p=0.001; 0.10..0.25 => p=0.04; <0.10 => p=0.5.
        p = 0.001 if verdict == "page" else (0.04 if verdict == "warn" else 0.5)
        pval_table[f"input_locale_psi/{cohort}"] = p

    # --- 2. Output drift (two-sample KS on faithfulness per cohort) ---
    ks_report: dict[str, tuple[float, float]] = {}
    for cohort in cohorts:
        a = [r["score"] for r in ref if r["cohort_keys"]["tenant_tier"] == cohort]
        b = [r["score"] for r in cur if r["cohort_keys"]["tenant_tier"] == cohort]
        if len(a) < 100 or len(b) < 100:
            continue
        d, p = ks_two_sample(a, b)
        ks_report[f"output_faithfulness_ks/{cohort}"] = (d, p)
        pval_table[f"output_faithfulness_ks/{cohort}"] = p

    # --- 3. Add N 'null' noise tests to show BH's power on correlated families ---
    # Chapter 03: "a monitor at α = 0.05 across metrics × cohorts × windows
    # is a pager generator without correction." Simulate the family:
    import random
    rng = random.Random(0)
    for i in range(100):
        pval_table[f"noise_metric_{i:03d}/aggregate"] = rng.random()

    # --- 4. Judge drift ---
    hashes_seen = rubric_hash_change(cur)
    gold = json.loads(Path("references/judge_calibration_gold.json").read_text())
    shift, cal_fired = calibration_mean_shift(gold)

    # --- 5. Naive report ---
    print("=" * 72)
    print("NAIVE: page on every raw p < {} (and every PSI >= page band)".format(NAIVE_ALPHA))
    print("=" * 72)
    naive_hits = 0
    for name, p in sorted(pval_table.items()):
        if p < NAIVE_ALPHA:
            naive_hits += 1
    print(f"total alerts fired: {naive_hits}")
    for name, p in sorted(pval_table.items()):
        if p < NAIVE_ALPHA:
            print(f"  FIRE  {name:50s}  p={p:.4f}")

    # --- 6. BH-corrected report ---
    print()
    print("=" * 72)
    print(f"BH-CORRECTED: family-wide FDR = {FAMILY_FDR}")
    print("=" * 72)
    reject = bh_reject(pval_table, FAMILY_FDR)
    bh_hits = sum(1 for v in reject.values() if v)
    print(f"total alerts fired: {bh_hits}")
    for name, is_rej in sorted(reject.items()):
        if is_rej:
            print(f"  FIRE  {name:50s}  p={pval_table[name]:.4f}")

    # --- 7. Judge-drift block (never uses BH; chapter 03: rubric-hash change
    # fires regardless of correction, and calibration shift is its own test) ---
    print()
    print("=" * 72)
    print("JUDGE DRIFT (never product-rollback; chapter 03 rule)")
    print("=" * 72)
    undeclared = [h for h in hashes_seen if h not in {"sha256:cafefeed0001"}]
    if undeclared:
        print(f"  FIRE  rubric_hash_change — undeclared hashes present: {undeclared}")
        print("        runbook: locate the commit that changed the rubric string;")
        print("                 if intentional, re-calibrate against the reference set;")
        print("                 if not, revert.")
    print(f"  FIRE? calibration_mean_shift — shift={shift:+.3f} "
          f"({'PAGE' if cal_fired else 'stable'})")


if __name__ == "__main__":
    main()
```

### Step 9 — Run the triage

```bash
python3 run_triage.py
```

**Expected (shapes; exact numbers depend on the stdlib `random.random()` ordering):**

- The **NAIVE** block fires on the order of ~5 – 10 alerts: the real input-drift hit (`input_locale_psi/<cohort>`), one or both real output-drift hits (`output_faithfulness_ks/support_bot`), and a handful of noise tests whose simulated `p` fell below `0.05`. On a real production family (chapter 03's 10 × 20 × 24 example), the noise count would be ~400 — the lab's 100-noise-test family is the compressed demonstration.
- The **BH-CORRECTED** block fires on the real signals only — the locale PSI and the support_bot KS — and drops the noise. Chapter 03's rule: "a drift monitor at α = 0.05 across metrics × cohorts × windows is a pager generator without correction."
- The **JUDGE DRIFT** block fires `rubric_hash_change` with the undeclared `sha256:beefbeef0002` hash and `calibration_mean_shift` with a shift around `+0.12` (above the `0.05` threshold). Both are flagged *regardless of the BH outcome* — judge drift never rolls back the product, but it must be visible to the eval team.

### Step 10 — Watch BH keep the signal when the noise family is bigger

Edit `run_triage.py` and change the noise family size from 100 to 1 000:

```python
for i in range(1000):
    pval_table[f"noise_metric_{i:03d}/aggregate"] = rng.random()
```

Rerun:

```bash
python3 run_triage.py
```

**Expected:** the naive block's false-positive count climbs linearly with the family size (~50 false alerts on 1 000 noise tests at α = 0.05), while the BH block still fires on the real signals only. This is the chapter 03 claim as a number — "BH is the more common choice at production scale because Bonferroni is over-conservative when the tests are correlated" and the naive posture scales to pager fatigue in proportion to the family size.

Revert to 100 and continue.

### Step 11 — Triage a judge-drift alert without rolling back the product

Read the two judge-drift lines from step 9. Chapter 03 is explicit: `judge-drift alerts must not trigger a rollback. The judge is measurement infrastructure; a measurement-layer alert calls for measurement-layer remediation.`

Write a one-page runbook `judge_drift_runbook.md` with exactly three steps — the chapter 03 shape:

```markdown
# Runbook: judge_drift (rubric_hash_change / calibration_mean_shift)

Owner: eval-team
Severity: warn (never auto-rollback)

## First step
Pin the judge snapshot — set `judge_model_snapshot` to the last
declared value in the tier-router config. New scored rows from this
point on use the pinned snapshot, breaking the alert loop.

## Second step
Re-run the calibration gold set under the pinned snapshot. If the
mean shift is within band, reopen the gate and roll the snapshot
forward intentionally. If the shift persists, the vendor rolled the
alias — file a ticket to pin the previous snapshot and re-calibrate.

## Third step — explicitly forbid
Do NOT roll back the product. The judge is the measurement; the
regression is in the measurement, not in the user-facing model.
Escalation to the product on-call is explicitly forbidden by this
runbook.
```

### Step 12 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `generate_scored_rows.py` produces 4 000 rows split 50/50 between a reference window and a current window; the current window has a visible locale-frequency shift and a support_bot score regression; the last 15 % of current rows carry an undeclared `rubric_hash`.
- [ ] `monitors/psi.py` returns the raw PSI statistic and the chapter 03 band verdict (`stable` / `warn` / `page`) for any `(reference, current)` frequency pair.
- [ ] `monitors/ks.py` returns the two-sample KS statistic and a `p`-value on any two score samples; on the ref-vs-current support_bot window the `p`-value is below `0.05`.
- [ ] `monitors/judge.py` lists the undeclared rubric hash present in the current window and reports a calibration mean shift above the threshold on the stubbed judge.
- [ ] `bh.py` implements the standard step-up BH procedure and, at `FDR = 0.10`, rejects the real signals while letting the noise through on the naive report and dropping the noise on the BH report.
- [ ] You can state, in one sentence per level, what the three chapter-03 drift levels are (input / output / judge), which test each uses in this lab (PSI / KS / rubric-hash change + calibration mean shift), and why chapter 03 forbids product-side rollback on the judge level (the judge is measurement infrastructure; the remediation is pin the snapshot, revert the rubric, re-calibrate).
- [ ] You can state why the family-wide BH correction is not optional on a real production monitor (chapter 03's 10 metrics × 20 cohorts × 24 windows / day example fires ~2 400 times / day at α = 0.05 without correction; this is pager fatigue on day one).

## Where this hands off

- `monitors/psi.py` and `monitors/ks.py` are the exact shape exercise-02's `input_drift.py` and `output_drift.py` wrap with `alibi-detect` for the real version; the test choice (PSI for categorical threshold-anchored, KS for continuous scalar) is the chapter 03 rule either way.
- `monitors/judge.py` is the shape exercise-02's `judge_drift.py` implements with a real daily calibration job; the `rubric_hash_change` monitor is one-for-one.
- `bh.py` is the correction library exercise-02 asks you to productionise with a unit-tested FDR guarantee.
- `scored_rows.jsonl` is the lab-01 output shape; exercise-01's real scored-row store has the same schema.

## Stretch goals (optional)

- **Add a rolling-reference KS.** The lab uses a single fixed reference window. Extend the output-drift monitor with a *rolling* 24-hour reference and compare the alert timing against the fixed reference on a slow 10-day drift — chapter 03's "both references side by side" claim. The rolling reference will miss the slow drift; the fixed reference will catch it; the disagreement is itself a signal.
- **Hierarchical BH.** Chapter 03's second correction option: group tests by cohort family, apply BH within group and Bonferroni across groups. Implement it and show that a locale-specific storm no longer swamps the cross-cohort correction.
- **Segment discovery as fallback.** When the aggregate PSI fires but no pre-declared cohort explains it, run a tiny SliceFinder-like pass over the cohort keys (two-way interactions) and surface the top-3 candidate slices. Chapter 03's rule: segment discovery is hypothesis-generating, not test-of-significance; a surfaced slice is a candidate to declare as a cohort next cycle.
- **Multi-vendor contrast on one synthesised drift.** Compare the naive-KS result against a CUSUM change-point detector on the same stream; report which fires earlier on a step-change regression and which is quieter on a slow drift. This is the chapter 03 test-matrix row ("a step change you want to detect at the moment it happens → CUSUM or Page's test") made concrete.
- **Per-cohort cool-downs.** A real production monitor adds a 30-minute cool-down per metric × cohort so one real regression does not page 20 times as the window slides. Add a `cool_down.json` file read/written by the triage driver; confirm a repeated run inside the window emits no new alerts.
- **Reference rebase workflow.** Chapter 03: "the reference distribution is a first-class artefact with a documented rebase policy." Write a small `rebase_reference.py` that pins the last 14 days of scored rows as the new fixed reference, writes a new file with a new hash, and refuses to overwrite the old reference unless passed `--confirm-rebase`. Test the workflow end-to-end.
