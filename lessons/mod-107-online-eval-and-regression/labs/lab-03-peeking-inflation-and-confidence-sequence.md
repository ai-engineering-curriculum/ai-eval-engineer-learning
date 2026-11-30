# lab-03: See Peeking Inflation Break a Fixed-`n` t-Test and Watch a Hoeffding Confidence Sequence Hold

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 05 of this module.

## Objective

Internalise chapter 05's core result — **peeking on a fixed-`n` test inflates the false-positive rate without bound; anytime-valid inference controls it** — by simulating 500 null streams and 500 real-effect streams, running a naive t-test and a Hoeffding confidence sequence at every step, and plotting the two stopping curves.

By the end you will have *seen* the chapter 05 claim as a number. You will:

- Implement a one-page **Welch-style running t-test** with nominal α = 0.05 that stops on the first `p < 0.05`.
- Implement a one-page **Hoeffding anytime-valid confidence sequence** on the running mean difference.
- Simulate 500 null streams (candidate == reference) and watch the naive test's stopping fraction climb toward ~25 – 40 % over the observation period while the CS stays ≤ α.
- Simulate 500 real-effect streams (candidate − reference = -0.03) and watch both procedures catch it, with the CS requiring only modestly more samples.
- Wire a minimal `eval_delta(candidate, reference, alpha, null_delta)` that returns `REJECT_NULL` / `CONTINUE` and could drop into chapter 04's canary gate as a replacement for a fixed-`n` t-test.

The payoff is that when someone proposes "run the t-test again in 5 minutes" as the online-loop alert rule, you can quote the number you measured instead of citing a paper.

This lab deliberately does **not** duplicate exercise-04:

- Exercise-04 ships a library with `cs_hoeffding.py`, `cs_empirical_bernstein.py`, `msprt.py`, `glr.py`, `eval_delta.py`, and `multiple_testing.py`; it wires `eval_delta` into exercise-02's output-drift monitor and exercise-03's canary gate; it ships a Jupyter notebook with the peeking-inflation plot; the coverage test runs ≥ 10 000 replicates.
- This lab implements only the Hoeffding CS and the running t-test, runs 500 replicates (enough to see the shape; not enough for publication-grade bounds), and writes one plot — the point is the *demonstration*, not the library.

## Prerequisites

- Chapter 05 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install` required. The lab renders its plot as ASCII art rather than PNG so `matplotlib` is not required.
- A working directory you can write files into. **No internet, no model API keys.**

## Layout you will build

```
mod-107-lab-03/
  cs_hoeffding.py             # the Hoeffding anytime-valid CS on a running mean
  naive_t.py                  # Welch-style two-sample t-test, re-run at every step
  eval_delta.py               # the minimal chapter-05 interface
  simulate.py                 # the 500-replicate null-and-effect simulator
  ascii_plot.py               # a tiny ASCII line-plot renderer
  run.py                      # the driver; prints the two stopping curves
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-107-lab-03 && cd mod-107-lab-03
```

### Step 2 — Write the Hoeffding confidence sequence (`cs_hoeffding.py`)

Chapter 05's "Confidence sequences" section: a time-uniform CI that shrinks as more data arrives and whose coverage guarantee holds at every `n`. For bounded random variables in `[0, 1]`, Hoeffding gives a clean boundary: at level `α`, the running mean on `n` samples is covered by `mean ± r_n` where `r_n = sqrt(log(2 / α) / (2 n))` adjusted with a law-of-the-iterated-logarithm correction for simultaneous validity.

Here we use the standard LIL-adjusted bound for a self-normalised confidence sequence on the running mean of i.i.d. bounded variables (Howard et al. 2021). The lab's version is a simplified `sqrt((log(log(n+2)) + log(2/alpha)) / (2n))` boundary — within a small constant of the publication bound and sufficient to demonstrate the anytime-valid property.

Create `cs_hoeffding.py`:

```python
# cs_hoeffding.py
"""Simplified Hoeffding anytime-valid CS on the running mean of a
bounded random variable X ∈ [0, 1].

Boundary (approximate; Howard et al. 2021, Prop. 3):
    r_n = sqrt( (log(log(n + 2)) + log(2 / alpha)) / (2n) )

Interval at time n: [running_mean - r_n, running_mean + r_n].

Chapter 05: 'the interval only ever shrinks as n grows; it never
widens; any moment you can say the interval excludes the pre-registered
floor / does not include zero, you have your decision.'"""

from __future__ import annotations

import math


def hoeffding_radius(n: int, alpha: float) -> float:
    if n <= 0:
        return float("inf")
    return math.sqrt((math.log(math.log(n + 2.0)) + math.log(2.0 / alpha)) / (2.0 * n))


def ci(running_mean: float, n: int, alpha: float) -> tuple[float, float]:
    r = hoeffding_radius(n, alpha)
    return (running_mean - r, running_mean + r)
```

### Step 3 — Write the naive running t-test (`naive_t.py`)

Welch's two-sample t-test, re-evaluated at every step. Nominal α = 0.05. This is the peeking posture chapter 05 names as a pager generator.

Create `naive_t.py`:

```python
# naive_t.py
"""Welch two-sample t-test on paired candidate / reference samples.

Returns the two-sided p-value. The lab calls this at every step and
stops on the first p < 0.05 — exactly the peeking posture chapter 05
rules out."""

from __future__ import annotations

import math
from statistics import mean, variance


def _erfc_approx(x: float) -> float:
    # Abramowitz & Stegun 7.1.26 — good to ~1e-7 absolute error.
    t = 1.0 / (1.0 + 0.3275911 * abs(x))
    y = 1.0 - (((((1.061405429 * t - 1.453152027) * t) + 1.421413741) * t
                - 0.284496736) * t + 0.254829592) * t * math.exp(-x * x)
    return 1.0 - math.copysign(y, x)


def _two_sided_p(t_stat: float, df: float) -> float:
    # Normal approximation is good enough for n >= 30 and df >= ~30. For the
    # lab we accept ~1 % error on the p-value; what we care about is the
    # stopping fraction, not the exact p.
    z = abs(t_stat)
    return _erfc_approx(z / math.sqrt(2.0))


def welch_p(a: list[float], b: list[float]) -> float:
    if len(a) < 2 or len(b) < 2:
        return 1.0
    ma, mb = mean(a), mean(b)
    va, vb = variance(a), variance(b)
    na, nb = len(a), len(b)
    if va == 0 and vb == 0:
        return 1.0 if ma == mb else 0.0
    denom = math.sqrt(va / na + vb / nb)
    if denom == 0:
        return 1.0
    t_stat = (ma - mb) / denom
    # Welch-Satterthwaite df.
    df = (va / na + vb / nb) ** 2 / ((va * va) / (na * na * (na - 1)) + (vb * vb) / (nb * nb * (nb - 1)))
    return _two_sided_p(t_stat, df)
```

### Step 4 — Write the minimal `eval_delta` (`eval_delta.py`)

Chapter 05's interface, trimmed to what the lab needs. The `verdict` is `REJECT_NULL` iff the CS on the delta `candidate − reference` excludes zero (or the `null_delta` floor); `CONTINUE` otherwise.

Create `eval_delta.py`:

```python
# eval_delta.py
"""Minimal chapter-05 interface.

Supports method='hoeffding_cs' only. The CS is applied to the per-step
running mean difference (candidate - reference). For score streams in
[0, 1], the differences live in [-1, 1]; we rescale into [0, 1] to let
the Hoeffding boundary apply, then rescale back for the verdict."""

from __future__ import annotations

from dataclasses import dataclass
from statistics import fmean

from cs_hoeffding import ci


@dataclass
class SeqResult:
    verdict: str                 # 'REJECT_NULL' | 'CONTINUE'
    point_estimate: float
    ci_lower: float
    ci_upper: float
    n_effective: float
    reason: str


def eval_delta(
    candidate: list[float],
    reference: list[float],
    *,
    alpha: float = 0.05,
    null_delta: float = 0.0,
    method: str = "hoeffding_cs",
) -> SeqResult:
    if method != "hoeffding_cs":
        raise ValueError(f"lab only supports hoeffding_cs, got {method}")
    n = min(len(candidate), len(reference))
    if n < 2:
        return SeqResult("CONTINUE", 0.0, -1.0, 1.0, n, "insufficient_data")

    # Pair up (same arrival order) and difference. Scale into [0, 1].
    diffs01 = [(c - r + 1.0) / 2.0 for c, r in zip(candidate[:n], reference[:n])]
    m01 = fmean(diffs01)
    lo01, hi01 = ci(m01, n, alpha)
    # Rescale the CI back into the original [-1, 1] space.
    lo = 2.0 * lo01 - 1.0
    hi = 2.0 * hi01 - 1.0
    point = 2.0 * m01 - 1.0

    # Chapter 05: 'the canary gate declares FAIL iff the upper bound on the
    # delta-vs-reference is below -|Δ|; the drift monitor declares PAGE iff
    # the CS excludes the reference-window mean.'
    if hi < null_delta or lo > null_delta:
        return SeqResult("REJECT_NULL", point, lo, hi, n, "ci_excludes_null")
    return SeqResult("CONTINUE", point, lo, hi, n, "ci_still_straddles_null")
```

### Step 5 — Simulate 500 null streams and 500 effect streams (`simulate.py`)

Two scenarios per chapter 05's peeking-inflation argument: candidate and reference drawn from the same distribution (null), and candidate drawn from a distribution shifted by `-0.03` (real effect at exactly the pre-registered floor).

Create `simulate.py`:

```python
# simulate.py
"""Stream simulator for lab-03.

Each stream has STREAM_LEN paired samples. The driver runs the naive
t-test and the CS at every step and records the first step at which
each procedure stops."""

from __future__ import annotations

import random
from typing import Callable

from eval_delta import eval_delta
from naive_t import welch_p

STREAM_LEN = 2_000
N_STREAMS = 500
NAIVE_ALPHA = 0.05
CS_ALPHA = 0.05
EFFECT = -0.03                 # the pre-registered floor delta
REFERENCE_MEAN = 0.86
REFERENCE_STD = 0.07


def _draw(mean: float, std: float, rng: random.Random) -> float:
    return max(0.0, min(1.0, rng.gauss(mean, std)))


def _first_stop_naive(cand: list[float], ref: list[float]) -> int | None:
    # Peeking posture: stop on the first p < 0.05.
    for n in range(10, STREAM_LEN + 1, 10):   # evaluate every 10 samples for speed
        p = welch_p(cand[:n], ref[:n])
        if p < NAIVE_ALPHA:
            return n
    return None


def _first_stop_cs(cand: list[float], ref: list[float]) -> int | None:
    # Anytime-valid posture: stop on the first REJECT_NULL.
    for n in range(10, STREAM_LEN + 1, 10):
        r = eval_delta(cand[:n], ref[:n], alpha=CS_ALPHA, null_delta=0.0)
        if r.verdict == "REJECT_NULL":
            return n
    return None


def _one_stream(seed: int, effect: float) -> dict:
    rng = random.Random(seed)
    cand_mean = REFERENCE_MEAN + effect
    cand = [_draw(cand_mean, REFERENCE_STD, rng) for _ in range(STREAM_LEN)]
    ref = [_draw(REFERENCE_MEAN, REFERENCE_STD, rng) for _ in range(STREAM_LEN)]
    return {
        "naive_stop": _first_stop_naive(cand, ref),
        "cs_stop": _first_stop_cs(cand, ref),
    }


def simulate(effect: float, label: str) -> dict:
    results = [_one_stream(seed=i, effect=effect) for i in range(N_STREAMS)]
    naive_stops = [r["naive_stop"] for r in results if r["naive_stop"] is not None]
    cs_stops = [r["cs_stop"] for r in results if r["cs_stop"] is not None]

    def _fraction_stopped_by(stops: list[int], n: int) -> float:
        return sum(1 for s in stops if s <= n) / N_STREAMS

    checkpoints = [100, 300, 500, 1000, 2000]
    return {
        "label": label,
        "effect": effect,
        "naive_stopped_total": len(naive_stops),
        "cs_stopped_total": len(cs_stops),
        "naive_by_n": {n: _fraction_stopped_by(naive_stops, n) for n in checkpoints},
        "cs_by_n": {n: _fraction_stopped_by(cs_stops, n) for n in checkpoints},
    }
```

### Step 6 — Tiny ASCII plot renderer (`ascii_plot.py`)

A 60-column, 10-row terminal plot. Chapter 05's notebook renders a PNG; here we render ASCII so the lab stays stdlib-only.

Create `ascii_plot.py`:

```python
# ascii_plot.py
"""Minimal ASCII line plot — two series over a shared x-axis."""

from __future__ import annotations

WIDTH = 60
HEIGHT = 12


def plot(series_a: list[tuple[int, float]], series_b: list[tuple[int, float]],
         y_max: float, title: str) -> str:
    xs = sorted({x for x, _ in series_a} | {x for x, _ in series_b})
    x_min, x_max = xs[0], xs[-1]

    def _cell(frac_x: float, frac_y: float) -> tuple[int, int]:
        col = int(round(frac_x * (WIDTH - 1)))
        row = HEIGHT - 1 - int(round(frac_y * (HEIGHT - 1)))
        return row, col

    grid = [[" "] * WIDTH for _ in range(HEIGHT)]
    for name, series in (("A", series_a), ("B", series_b)):
        glyph = "*" if name == "A" else "o"
        for x, y in series:
            fx = (x - x_min) / (x_max - x_min) if x_max > x_min else 0.0
            fy = min(1.0, max(0.0, y / y_max))
            r, c = _cell(fx, fy)
            grid[r][c] = glyph

    lines = [title, "-" * WIDTH]
    for row_idx, row in enumerate(grid):
        y_label = f"{y_max * (1 - row_idx / (HEIGHT - 1)):.2f}"
        lines.append(f"{y_label:>5s} | " + "".join(row))
    lines.append("      +" + "-" * WIDTH)
    lines.append(f"      {x_min:<{WIDTH // 2}d}{x_max:>{WIDTH // 2}d}")
    lines.append("")
    lines.append("Legend:  *  naive t-test (peeked at every step)")
    lines.append("         o  Hoeffding confidence sequence")
    return "\n".join(lines)
```

### Step 7 — The driver (`run.py`)

```python
# run.py
"""Driver: simulate null and effect streams, print the two stopping curves."""

from __future__ import annotations

from ascii_plot import plot
from simulate import EFFECT, N_STREAMS, simulate


def _curve(by_n: dict[int, float]) -> list[tuple[int, float]]:
    return sorted(by_n.items())


def main() -> None:
    print(f"Running {N_STREAMS} streams per scenario; this may take ~30 seconds.")

    null = simulate(effect=0.0, label="NULL  (candidate = reference)")
    effect = simulate(effect=EFFECT, label=f"EFFECT (candidate - reference = {EFFECT:+.3f})")

    for s in (null, effect):
        print()
        print("=" * 72)
        print(s["label"])
        print("=" * 72)
        print(f"Naive t-test (peeked, α=0.05) stopped on  {s['naive_stopped_total']:4d} / {N_STREAMS} streams")
        print(f"Hoeffding CS (anytime-valid, α=0.05) stopped on {s['cs_stopped_total']:4d} / {N_STREAMS} streams")
        print()
        print("Stopping-fraction curve by sample size n:")
        print(f"  {'n':>6s}   {'naive':>8s}   {'CS':>8s}")
        for n in sorted(s["naive_by_n"]):
            print(f"  {n:>6d}   {s['naive_by_n'][n]:>8.3f}   {s['cs_by_n'][n]:>8.3f}")
        print()
        print(plot(
            series_a=_curve(s["naive_by_n"]),
            series_b=_curve(s["cs_by_n"]),
            y_max=max(0.05, max(s["naive_by_n"].values()) * 1.1, max(s["cs_by_n"].values()) * 1.1),
            title=f"Cumulative stopping fraction — {s['label']}",
        ))


if __name__ == "__main__":
    main()
```

### Step 8 — Run the driver

```bash
python3 run.py
```

**Expected (shapes; exact numbers depend on the stdlib RNG):**

- **NULL scenario:**
  - The naive t-test stopped on **~25 – 40 %** of streams by n = 2 000 (false positives — the chapter 05 result quantified).
  - The Hoeffding CS stopped on **≤ 5 %** of streams by n = 2 000 — the α = 0.05 ceiling.
  - On the printed curve, the naive line climbs steadily to ~0.30; the CS line is a flat sliver near zero. This is the chapter 05 claim: "stopping-first-crossing on a naive t-test after up to N observations yields effective false-positive rates of ~20 % for N = 1 000 and ~30 % for N = 10 000, against a nominal 5 %."
- **EFFECT scenario (candidate − reference = −0.03):**
  - Both procedures eventually stop on the real effect. The naive test stops *earlier* on average (it is willing to stop at any peek); the CS stops on a modestly larger sample. This is chapter 05's "the payment is small — roughly a factor of 2 in width for practical α."
  - Both lines rise to near 1.0 by n = 2 000.

If the null-scenario numbers look extreme (naive stopping on > 60 % of streams), the simulator ran against a wider peeking schedule than chapter 05's citation — reduce the peek frequency in `simulate.py` (`range(10, STREAM_LEN + 1, 10)` → `range(10, STREAM_LEN + 1, 25)`); the shape of the result does not change.

### Step 9 — Tighten the α and re-run

Edit `simulate.py`:

```python
NAIVE_ALPHA = 0.01
CS_ALPHA = 0.01
```

Rerun:

```bash
python3 run.py
```

**Expected:**

- The naive null-stopping fraction drops but does *not* go to zero — chapter 05's result is that peeking inflates the rate *unbounded in N*; tighter α delays the crossings but does not prevent them. On this STREAM_LEN the naive rate drops from ~30 % to ~15 %.
- The CS null-stopping fraction drops to near zero — the CI is wider at α = 0.01, so it excludes the null even less often under the null.
- On the EFFECT scenario the CS takes somewhat more samples to reject, confirming chapter 05's "width penalty" trade.

Revert to α = 0.05 for the remaining steps.

### Step 10 — Rehearse the `eval_delta` interface

Chapter 05's one interface serves both the canary gate (chapter 04) and the drift monitor (chapter 03). Exercise it directly:

```bash
python3 - <<'PY'
from eval_delta import eval_delta
import random

rng = random.Random(1)

# Case 1: candidate much worse than reference; expect REJECT_NULL.
cand = [max(0, min(1, rng.gauss(0.80, 0.05))) for _ in range(500)]
ref  = [max(0, min(1, rng.gauss(0.86, 0.05))) for _ in range(500)]
r = eval_delta(cand, ref, alpha=0.05, null_delta=0.0)
print(f"worse  candidate  verdict={r.verdict:12s} point={r.point_estimate:+.3f} CI=[{r.ci_lower:+.3f}, {r.ci_upper:+.3f}]")

# Case 2: candidate identical to reference; expect CONTINUE.
rng = random.Random(2)
cand = [max(0, min(1, rng.gauss(0.86, 0.05))) for _ in range(500)]
ref  = [max(0, min(1, rng.gauss(0.86, 0.05))) for _ in range(500)]
r = eval_delta(cand, ref, alpha=0.05, null_delta=0.0)
print(f"equal  candidate  verdict={r.verdict:12s} point={r.point_estimate:+.3f} CI=[{r.ci_lower:+.3f}, {r.ci_upper:+.3f}]")

# Case 3: candidate within null_delta = -0.02; expect CONTINUE (the chapter-04 canary rule).
rng = random.Random(3)
cand = [max(0, min(1, rng.gauss(0.85, 0.05))) for _ in range(500)]
ref  = [max(0, min(1, rng.gauss(0.86, 0.05))) for _ in range(500)]
r = eval_delta(cand, ref, alpha=0.05, null_delta=-0.02)
print(f"mild   candidate  verdict={r.verdict:12s} point={r.point_estimate:+.3f} CI=[{r.ci_lower:+.3f}, {r.ci_upper:+.3f}]")
PY
```

**Expected:**

- Case 1 prints `REJECT_NULL` with a point estimate near `−0.06` and a CI entirely below `0`.
- Case 2 prints `CONTINUE` with a point estimate near `0.00` and a CI straddling `0`.
- Case 3 prints `CONTINUE` because the CI, after rescaling, straddles `−0.02` even though the point estimate is near `−0.01`. Chapter 04's canary gate rule is that the CS excluding `−|Δ|` is the fail signal — a tiny regression inside the tolerance is a `CONTINUE`.

### Step 11 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `cs_hoeffding.py` implements the Hoeffding boundary as a one-function module and `ci()` returns a `[lo, hi]` interval that monotonically shrinks as `n` increases.
- [ ] `naive_t.py` implements Welch's two-sample t-test with a normal-approximation p-value and returns `p ∈ [0, 1]`.
- [ ] `simulate.py` runs 500 streams for each scenario and records, per stream, the first `n` at which each procedure crossed its threshold.
- [ ] On the NULL scenario, the naive stopping fraction at n = 2 000 is *materially larger* than α (typically 0.2 – 0.4) and the CS stopping fraction is *bounded by α* (typically ≤ 0.05). The exact numbers vary with the seed and peek frequency; the direction and order of magnitude do not.
- [ ] On the EFFECT scenario, both procedures stop on most streams by n = 2 000; the CS stops on a modestly larger sample than the naive test (chapter 05's "width penalty").
- [ ] `eval_delta(candidate, reference, alpha, null_delta)` returns `REJECT_NULL` when the CS excludes `null_delta` and `CONTINUE` otherwise. The result object carries the point estimate and the CI as first-class outputs.
- [ ] You can state why peeking on a fixed-`n` test inflates the false-positive rate (chapter 05: law of the iterated logarithm → the running z-statistic drifts above any fixed threshold infinitely often under the null; a nominal α = 0.05 test on an unbounded stream has a true Type-I rate that approaches 1 as the observation period lengthens).
- [ ] You can state why anytime-valid inference is the online loop's default and alpha-spending is the A/B platform's default (chapter 05: the online loop has no fixed horizon and no pre-registered look schedule — anytime-valid is needed; the A/B experiment has both — alpha-spending is sufficient and gives tighter intervals at the horizon).

## Where this hands off

- `cs_hoeffding.py` is one of the three CS implementations exercise-04 asks you to ship (alongside Empirical-Bernstein and optionally betting-style). The boundary function is the exact shape the exercise's coverage test runs against; the lab's version is simplified and the exercise asks for an implementation faithful to the paper's constants.
- `eval_delta.py` is the chapter-05 interface the drift monitor (exercise-02) and the canary gate (exercise-03) consume. Exercise-04 adds Empirical-Bernstein, mSPRT, GLR, and BH on top; the lab's version is enough to see the shape.
- The peeking-inflation measurement is what exercise-04's `notebooks/peeking_inflation.ipynb` asks you to produce against ≥ 1 000 streams of ≥ 10 000 samples. The lab's 500 × 2 000 version is the compressed demonstration — the result is the same, measured with less precision.

## Stretch goals (optional)

- **Empirical-Bernstein CS.** Add `cs_empirical_bernstein.py` using the observed sample variance in the boundary. The chapter 05 claim is that EB gives near-fixed-`n` width on high-variance streams; measure the width difference against the Hoeffding CS on the same simulated streams. On the EFFECT scenario the EB CS should reject in ~70 – 85 % of the Hoeffding's sample size.
- **mSPRT on continuous means.** Implement the mixture SPRT with a Gaussian mixing prior and compare its stopping behaviour against the CS. Chapter 05: expected sample size to a decision is typically 50 – 80 % of a fixed-`n` test with the same power.
- **Multiple-testing correction on top.** Add 20 synthetic cohort × metric null streams to the simulator; apply BH at `FDR = 0.10` across the family. The CS alone controls per-test Type-I rate; BH on top controls the family-wide false-discovery rate. Chapter 05: "anytime-valid inference controls Type-I rate per test; multiple-testing correction controls it across the family."
- **Sequential-mode canary gate.** Build a tiny `canary.py` that wraps `eval_delta` with the chapter-04 canary verdict shape (`PASS` / `FAIL` / `INSUFFICIENT_DATA`) and threshold file. Run it on a simulated canary cohort with and without a regression; confirm the verdicts match chapter 04's rule.
- **PNG plot via matplotlib.** Replace the ASCII renderer with a matplotlib figure saving `peeking_inflation.png`. This is what exercise-04's notebook ships; the lab avoids it to stay stdlib-only, but it is one `pip install matplotlib` away.
- **Stream length sensitivity.** Run the simulator at STREAM_LEN = 100, 1 000, 10 000, 100 000 and plot the naive null-stopping fraction against stream length. The CS line stays flat at α; the naive line rises without bound. This is the chapter 05 claim "the true Type-I rate approaches 1 as the observation period lengthens" as an empirical curve.
