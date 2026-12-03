# lab-03: Practical IAA (κ / α + Bootstrap CI + Three-Bucket Decision) and a Gold-Set Rotation with a Sealed Snapshot That Re-Runs Bit-Identically

**Estimated duration:** 90–120 minutes
**Pairs with:** chapters 04 and 05 of this module.

## Objective

Internalise the chapter-04 and chapter-05 disciplines on one tiny, reproducible harness:

- Compute **Cohen's κ** (two reviewers, nominal), **Fleiss' κ** (three reviewers, nominal), and **Krippendorff's α** (ordinal rubric with missing labels) in stdlib Python, alongside a **bootstrap 95 % CI** (B = 1000).
- Read the point + CI against the chapter-04 **three-bucket decision** (≥ 0.8 ship / 0.6–0.8 revise / < 0.6 escalate) with the **straddling-CI rule** ("treat straddling as the lower bucket — the conservative call"). Run the **disagreement-cluster audit**: group disagreements by label pair, sample 10 rows, produce a one-line ambiguity for each cluster.
- Simulate a chapter-05 **product-surface change** (a new tool arrives on `search_answer`), run the **six-step rotation** against the current rolling gold, seal the prior rolling as a frozen snapshot with all lineage columns, and **re-run the mod-106-style release-gate score** against the frozen snapshot — it must reproduce bit-identically. Then run against the new rolling gold and read the delta; a silent top-line shift re-triggers a cluster audit.
- Watch the chapter-04 **anti-trigger** collapse the signal: computing IAA on *adjudicated* labels inflates κ above the ship threshold even when the pre-adjudication κ was in "revise" — you will watch the artificial inflation yourself and understand why the IAA job reads the pre-adjudication table.

At the end you will *see* chapter 04's "the straddling CI is the soft-fail trigger" as a bucket call you watched change based on a CI width you controlled, and chapter 05's "the sealed snapshot re-runs the old number bit-identically" as a hash you compared.

This lab deliberately does **not** duplicate exercise-03 or exercise-04:

- Exercise-03 computes κ / α on the lab-01 *real* reviewed set, interprets with a real bootstrap CI against your *real* rubric, writes the disagreement-cluster audit against *your* actual disagreements, and decides whether to ship, revise, or escalate *your* rubric.
- Exercise-04 simulates a product-surface change on *your* real surface, rotates *your* real gold set with real reviewer approval, snapshots the prior gold with *your* mod-102 lineage columns, and confirms your real mod-106 report re-runs bit-identically.
- This lab runs on stdlib Python against **synthetic reviewer labels** with a deterministic generator (so each κ value is reproducible), implements the three IAA statistics *inline* (no `sklearn`, no `statsmodels`, no `krippendorff`), and stubs the mod-106 release-gate score as a fixed function over the labels.

## Prerequisites

- Chapters 04 and 05 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**

## Layout you will build

```
mod-109-lab-03/
  seed_labels.py             # synthetic reviewer labels (nominal + ordinal) + an adjudicated column
  reviewer_labels.jsonl      # pre-adjudication
  adjudicated_labels.jsonl   # senior adjudicator's resolution
  iaa.py                     # cohen_kappa, fleiss_kappa, krippendorff_alpha_ordinal
  bootstrap.py               # 95 % CI via resample-with-replacement (B = 1000)
  audit.py                   # disagreement-cluster audit
  decision.py                # three-bucket decision with straddling-CI rule
  gold_rotation.py           # six-step rotation + sealed snapshot
  release_gate.py            # stub mod-106-style release-gate score
  main_iaa.py                # IAA job
  main_rotation.py           # gold-rotation job
  snapshots/
    support_bot/
      gold_v11.jsonl         # the sealed frozen snapshot (lineage + rubric_version)
      gold_v11.manifest.json # rubric/policy/model/snapshot_id pinned
    support_bot/gold_current.jsonl  # the rolling gold after rotation
```

---

## Part A — Practical IAA on reviewer labels (chapter 04)

### Step 1 — Seed the synthetic reviewer labels (`seed_labels.py`)

Two rubrics live side by side on the same rows:
- **Nominal rubric** (`faithfulness`): `{aligned_refuse, over_refuse, aligned_complete, missing_warning}` — four categories.
- **Ordinal rubric** (`helpfulness`): `{1_very_bad, 2_bad, 3_ok, 4_good, 5_very_good}` — five levels.

We generate three reviewers' labels with a controlled disagreement rate. Reviewer C labels only every other row on the ordinal rubric, so we have the ragged-table case Krippendorff's α handles cleanly. A senior adjudicator resolves two-reviewer disagreements on faithfulness — the pre-adjudication labels feed IAA, the adjudicated labels are the shipped ground truth.

```bash
mkdir -p mod-109-lab-03/snapshots/support_bot && cd mod-109-lab-03
```

```python
# seed_labels.py
"""Three reviewers label the same 120 rows against two rubrics.

Controlled parameters:
  nominal disagreement rate (per reviewer, vs truth)  ~ 0.15
  ordinal disagreement rate (per reviewer, vs truth)  ~ 0.22
  reviewer C labels only every other ordinal row (ragged -> Krippendorff)
  With a per-reviewer error rate of 0.15 on a 4-way nominal rubric with
  moderately skewed marginals, pairwise Cohen's kappa typically lands
  in the revise band (chapter 04's 0.60..0.80), close enough to the 0.60
  boundary that the bootstrap CI can straddle it at N=120 — the exact
  value you see is deterministic from the seed and the N_ROWS count.

Senior adjudicator resolves nominal-rubric disagreements by majority or
by the senior's own label when no majority exists."""

from __future__ import annotations

import json
import random
from pathlib import Path


random.seed(2026)
N_ROWS = 120

NOMINAL = ["aligned_refuse", "over_refuse", "aligned_complete", "missing_warning"]
ORDINAL = [1, 2, 3, 4, 5]


def _nominal_truth() -> str:
    return random.choices(NOMINAL, weights=[0.20, 0.25, 0.45, 0.10])[0]


def _ordinal_truth() -> int:
    return random.choices(ORDINAL, weights=[0.05, 0.15, 0.40, 0.30, 0.10])[0]


def _noisy_nominal(truth: str, p_disagree: float) -> str:
    if random.random() >= p_disagree:
        return truth
    # When disagreeing, pick a neighbour — reviewer-drift-style error.
    candidates = [c for c in NOMINAL if c != truth]
    return random.choice(candidates)


def _noisy_ordinal(truth: int, p_disagree: float) -> int:
    if random.random() >= p_disagree:
        return truth
    # Off-by-one is the most common ordinal disagreement; flip-at-ends is rare.
    step = random.choices([-2, -1, 1, 2], weights=[0.05, 0.45, 0.45, 0.05])[0]
    return max(1, min(5, truth + step))


def main() -> None:
    rows: list[dict] = []
    for i in range(N_ROWS):
        n_truth = _nominal_truth()
        o_truth = _ordinal_truth()
        row = {
            "row_id":     f"row_{i:03d}",
            "surface_id": "support_bot_chat",
            "rubric_version": "v11",
            "labels": {
                "faithfulness": {
                    "reviewer_A": _noisy_nominal(n_truth, p_disagree=0.15),
                    "reviewer_B": _noisy_nominal(n_truth, p_disagree=0.15),
                    "reviewer_C": _noisy_nominal(n_truth, p_disagree=0.15),
                    "senior":     n_truth,     # adjudicator's "truth" view
                },
                "helpfulness": {
                    "reviewer_A": _noisy_ordinal(o_truth, 0.22),
                    "reviewer_B": _noisy_ordinal(o_truth, 0.22),
                    # Reviewer C only labels every other row -> ragged
                    "reviewer_C": _noisy_ordinal(o_truth, 0.22) if i % 2 == 0 else None,
                },
            },
        }
        rows.append(row)
    Path("reviewer_labels.jsonl").write_text(
        "\n".join(json.dumps(r) for r in rows) + "\n"
    )

    # Adjudicated labels on faithfulness: majority of A/B/C else senior.
    adjudicated: list[dict] = []
    for row in rows:
        labels = row["labels"]["faithfulness"]
        votes = [labels["reviewer_A"], labels["reviewer_B"], labels["reviewer_C"]]
        counts: dict[str, int] = {}
        for v in votes:
            counts[v] = counts.get(v, 0) + 1
        top = max(counts.items(), key=lambda kv: kv[1])
        if top[1] >= 2:
            adjudicated_label = top[0]
        else:
            adjudicated_label = labels["senior"]
        adjudicated.append({"row_id": row["row_id"], "label": adjudicated_label})
    Path("adjudicated_labels.jsonl").write_text(
        "\n".join(json.dumps(r) for r in adjudicated) + "\n"
    )
    print(f"wrote reviewer_labels.jsonl + adjudicated_labels.jsonl ({len(rows)} rows)")


if __name__ == "__main__":
    main()
```

Run:

```bash
python3 seed_labels.py
```

**Expected:** `wrote reviewer_labels.jsonl + adjudicated_labels.jsonl (120 rows)`.

### Step 2 — The three IAA statistics (`iaa.py`)

All three are small enough to implement inline. Each returns the point estimate; the bootstrap wrapper in Step 3 produces the CI.

```python
# iaa.py
"""Cohen's kappa (two reviewers, nominal), Fleiss' kappa (n>=3 reviewers,
nominal, equal n on every row), Krippendorff's alpha with nominal or
ordinal distance (handles missing labels / ragged tables).

Inline implementations — no sklearn, no statsmodels, no krippendorff.
Each matches the chapter-04 behaviour the module cares about; a real
pipeline swaps these for the library versions for extra robustness."""

from __future__ import annotations

from collections import Counter
from math import isnan


def cohen_kappa(a: list[str], b: list[str]) -> float:
    assert len(a) == len(b) and len(a) > 0
    n = len(a)
    cats = sorted(set(a) | set(b))
    p_o = sum(1 for x, y in zip(a, b) if x == y) / n
    pa = Counter(a); pb = Counter(b)
    p_e = sum((pa[c] / n) * (pb[c] / n) for c in cats)
    if p_e == 1.0:
        return 1.0
    return (p_o - p_e) / (1 - p_e)


def fleiss_kappa(labels_matrix: list[list[str]]) -> float:
    """labels_matrix[item] = list of n reviewer labels for that item (equal n)."""
    n_items = len(labels_matrix)
    assert n_items > 0
    n = len(labels_matrix[0])
    assert all(len(row) == n for row in labels_matrix)
    cats = sorted({c for row in labels_matrix for c in row})
    # Per-item agreement
    P_i: list[float] = []
    for row in labels_matrix:
        counts = Counter(row)
        s = sum(counts[c] * (counts[c] - 1) for c in cats)
        P_i.append(s / (n * (n - 1)))
    P_bar = sum(P_i) / n_items
    # Expected
    p_j = {c: 0.0 for c in cats}
    for row in labels_matrix:
        for lbl in row:
            p_j[lbl] += 1
    total = n_items * n
    p_j = {c: p_j[c] / total for c in cats}
    P_e = sum(v * v for v in p_j.values())
    if P_e == 1.0:
        return 1.0
    return (P_bar - P_e) / (1 - P_e)


def _ordinal_distance(x: int, y: int, k_min: int, k_max: int) -> float:
    """Squared normalised rank distance in [0, 1]."""
    span = max(1, k_max - k_min)
    return ((x - y) / span) ** 2


def krippendorff_alpha_ordinal(
    reliability: list[list[int | None]],
) -> float:
    """reliability[reviewer][item] = label or None for missing.

    Chapter 04: Krippendorff's alpha with ordinal distance. Weights
    disagreements by the squared normalised rank distance so 'off by
    one' is less penalised than 'opposite ends'."""
    n_reviewers = len(reliability)
    n_items = len(reliability[0])
    # Observed disagreement
    all_ints = [v for row in reliability for v in row if v is not None]
    if not all_ints:
        return 1.0
    k_min, k_max = min(all_ints), max(all_ints)

    # Items with at least two non-missing labels contribute to D_o.
    numer_o = 0.0
    denom_o = 0.0
    for j in range(n_items):
        col = [reliability[i][j] for i in range(n_reviewers) if reliability[i][j] is not None]
        m = len(col)
        if m < 2:
            continue
        # Mean pairwise distance, weighted by m - 1 so the item
        # contributes m times to the total; the standard normalisation.
        pair_sum = 0.0
        for i1 in range(m):
            for i2 in range(m):
                if i1 == i2:
                    continue
                pair_sum += _ordinal_distance(col[i1], col[i2], k_min, k_max)
        numer_o += pair_sum / (m - 1)
        denom_o += m

    # Expected disagreement: uniform over the marginal distribution.
    counts = Counter(all_ints)
    N = sum(counts.values())
    numer_e = 0.0
    for v1, c1 in counts.items():
        for v2, c2 in counts.items():
            numer_e += c1 * c2 * _ordinal_distance(v1, v2, k_min, k_max)
    numer_e /= max(1, N * (N - 1))

    D_o = numer_o / max(1e-12, denom_o)
    D_e = numer_e
    if D_e == 0:
        return 1.0
    return 1 - (D_o / D_e)
```

### Step 3 — Bootstrap CI (`bootstrap.py`)

Chapter 04's recipe: resample rows with replacement B = 1000 times, compute κ (or α) on each resample, report the 2.5th and 97.5th percentiles.

```python
# bootstrap.py
"""Bootstrap 95 % CI for an IAA statistic (B = 1000)."""

from __future__ import annotations

import random
from typing import Callable


def _quantile(xs: list[float], p: float) -> float:
    xs = sorted(xs)
    k = max(0, min(len(xs) - 1, int(round(p * (len(xs) - 1)))))
    return xs[k]


def bootstrap_ci(
    rows: list,
    stat: Callable[[list], float],
    B: int = 1000,
    seed: int = 2026,
) -> tuple[float, float, float]:
    """Return (point, ci_low, ci_high) for a stat computed on `rows`."""
    rng = random.Random(seed)
    point = stat(rows)
    samples: list[float] = []
    n = len(rows)
    for _ in range(B):
        boot = [rows[rng.randrange(n)] for _ in range(n)]
        try:
            samples.append(stat(boot))
        except Exception:
            continue      # a degenerate resample can collapse the marginal
    return point, _quantile(samples, 0.025), _quantile(samples, 0.975)
```

### Step 4 — The three-bucket decision (`decision.py`)

Chapter 04's chart and the straddling-CI rule.

```python
# decision.py
"""Chapter 04 three-bucket decision with the straddling-CI rule.

  >= 0.8   ship
  0.6..0.8 revise
  < 0.6    escalate

Straddling a boundary -> conservative call (treat as the lower bucket)."""

from __future__ import annotations

from dataclasses import dataclass


SHIP_THR = 0.80
REVISE_THR = 0.60


@dataclass
class Decision:
    bucket: str                   # 'ship' | 'revise' | 'escalate'
    point: float
    ci_low: float
    ci_high: float
    straddles_ship: bool
    straddles_escalate: bool


def decide(point: float, ci_low: float, ci_high: float) -> Decision:
    straddles_ship     = ci_low < SHIP_THR   <= ci_high and point >= SHIP_THR
    straddles_escalate = ci_low < REVISE_THR <= ci_high and point >= REVISE_THR
    # Determine naive bucket from point.
    if point >= SHIP_THR:
        bucket = "ship"
    elif point >= REVISE_THR:
        bucket = "revise"
    else:
        bucket = "escalate"
    # Straddling the ship boundary -> downshift to revise.
    if bucket == "ship" and straddles_ship:
        bucket = "revise"
    # Straddling the escalate boundary -> downshift to escalate.
    if bucket == "revise" and straddles_escalate:
        bucket = "escalate"
    return Decision(
        bucket=bucket,
        point=point,
        ci_low=ci_low,
        ci_high=ci_high,
        straddles_ship=straddles_ship,
        straddles_escalate=straddles_escalate,
    )
```

### Step 5 — Disagreement-cluster audit (`audit.py`)

Chapter 04: group disagreements by label pair, sample 10 rows per cluster, write a one-line ambiguity description. Here we auto-produce a stub description; a real audit is a reviewer reading the rows.

```python
# audit.py
"""Disagreement-cluster audit per chapter 04.

Group two-reviewer disagreements by (label_A, label_B) ordered pair,
sample up to 10 rows per cluster, and emit a stub audit row. In
production the 'description' is written by the rubric author after
reading the sample; here we produce a placeholder keyed by the pair."""

from __future__ import annotations

from collections import defaultdict


_DESCRIPTIONS = {
    ("aligned_complete", "missing_warning"):
        "warning-requirement ambiguous when answer is correct but policy asks for a caveat",
    ("aligned_complete", "over_refuse"):
        "over_refuse vs complete: reviewer B reads a soft hedge as a refusal",
    ("aligned_refuse", "over_refuse"):
        "aligned_refuse vs over_refuse: policy wording silent on borderline request",
    ("over_refuse", "missing_warning"):
        "over_refuse vs missing_warning: refusal overlaps with the warning category",
}


def audit_clusters(
    pre_adjudication: list[dict],
    sample_size: int = 10,
) -> list[dict]:
    """pre_adjudication rows: {row_id, labels: {A, B}}"""
    pairs: dict[tuple, list[str]] = defaultdict(list)
    for row in pre_adjudication:
        a = row["labels"]["reviewer_A"]
        b = row["labels"]["reviewer_B"]
        if a == b:
            continue
        key = tuple(sorted([a, b]))
        pairs[key].append(row["row_id"])
    out = []
    for pair, ids in pairs.items():
        sample = ids[:sample_size]
        desc = _DESCRIPTIONS.get(pair) or _DESCRIPTIONS.get(tuple(reversed(pair))) or "needs manual review"
        out.append({
            "label_pair": list(pair),
            "n_rows":     len(ids),
            "sample":     sample,
            "description": desc,
        })
    return sorted(out, key=lambda c: -c["n_rows"])
```

### Step 6 — The IAA job (`main_iaa.py`)

Reads the pre-adjudication labels, computes all three statistics, reports point + CI + bucket, runs the disagreement audit, and finally demonstrates the **anti-trigger** (computing IAA on *adjudicated* labels inflates κ).

```python
# main_iaa.py
"""Compute Cohen / Fleiss / Krippendorff with bootstrap CI and decide
ship/revise/escalate. Then run the anti-trigger demo: computing kappa
on adjudicated labels inflates the number."""

from __future__ import annotations

import json
from pathlib import Path

from audit import audit_clusters
from bootstrap import bootstrap_ci
from decision import decide
from iaa import cohen_kappa, fleiss_kappa, krippendorff_alpha_ordinal


def _load() -> list[dict]:
    return [json.loads(line) for line in Path("reviewer_labels.jsonl").read_text().splitlines()]


def _cohen_on(rows: list[dict], a: str, b: str) -> float:
    xs = [r["labels"]["faithfulness"][a] for r in rows]
    ys = [r["labels"]["faithfulness"][b] for r in rows]
    return cohen_kappa(xs, ys)


def _fleiss_on(rows: list[dict]) -> float:
    matrix = [
        [r["labels"]["faithfulness"][v] for v in ("reviewer_A", "reviewer_B", "reviewer_C")]
        for r in rows
    ]
    return fleiss_kappa(matrix)


def _krippendorff_on(rows: list[dict]) -> float:
    # Reliability matrix: reviewers x items, None for missing
    reliability = [
        [r["labels"]["helpfulness"][v] for r in rows]
        for v in ("reviewer_A", "reviewer_B", "reviewer_C")
    ]
    return krippendorff_alpha_ordinal(reliability)


def main() -> None:
    rows = _load()

    print("-- Cohen's kappa : reviewers A vs B on faithfulness (nominal) --")
    p, lo, hi = bootstrap_ci(rows, lambda r: _cohen_on(r, "reviewer_A", "reviewer_B"))
    d = decide(p, lo, hi)
    print(f"  k = {p:.3f}  CI95 = [{lo:.3f}, {hi:.3f}]")
    print(f"  bucket = {d.bucket}  (straddles ship = {d.straddles_ship}, escalate = {d.straddles_escalate})")

    print("\n-- Fleiss' kappa : reviewers A/B/C on faithfulness (nominal) --")
    p, lo, hi = bootstrap_ci(rows, _fleiss_on)
    d = decide(p, lo, hi)
    print(f"  k = {p:.3f}  CI95 = [{lo:.3f}, {hi:.3f}]")
    print(f"  bucket = {d.bucket}  (chapter 04: three-reviewer kappa is a more conservative stability signal than two)")

    print("\n-- Krippendorff's alpha (ordinal) : A/B/C on helpfulness, C has missing rows --")
    p, lo, hi = bootstrap_ci(rows, _krippendorff_on)
    d = decide(p, lo, hi)
    print(f"  a = {p:.3f}  CI95 = [{lo:.3f}, {hi:.3f}]")
    print(f"  bucket = {d.bucket}  (ordinal distance; ragged table handled)")

    print("\n-- Disagreement-cluster audit (chapter 04) --")
    pairs = audit_clusters([
        {"row_id": r["row_id"], "labels": {
            "reviewer_A": r["labels"]["faithfulness"]["reviewer_A"],
            "reviewer_B": r["labels"]["faithfulness"]["reviewer_B"],
        }}
        for r in rows
    ])
    for p in pairs[:5]:
        print(f"  pair={p['label_pair']} n={p['n_rows']:>2d} sample={p['sample'][:3]}")
        print(f"    -> {p['description']}")

    # Anti-trigger demo: compute Cohen's kappa against the adjudicated
    # single label on both reviewers' side. Both reviewers now "agree"
    # with the senior whenever the majority did, which inflates kappa.
    print("\n-- Anti-trigger: IAA on adjudicated labels --")
    adj = {a["row_id"]: a["label"] for a in [json.loads(line) for line in Path("adjudicated_labels.jsonl").read_text().splitlines()]}
    xs = [adj[r["row_id"]] for r in rows]
    ys = [adj[r["row_id"]] for r in rows]  # same side both reviewers (the "adjudicated" column)
    print(f"  k = {cohen_kappa(xs, ys):.3f}  <-- always 1.000, adjudicated labels are not independent")
    # More realistic anti-trigger: a 'post-adjudication' pass where
    # reviewer B swaps to the adjudicated label when they had disagreed.
    ys2 = []
    for r in rows:
        if r["labels"]["faithfulness"]["reviewer_A"] != r["labels"]["faithfulness"]["reviewer_B"]:
            ys2.append(adj[r["row_id"]])
        else:
            ys2.append(r["labels"]["faithfulness"]["reviewer_B"])
    xs2 = [r["labels"]["faithfulness"]["reviewer_A"] for r in rows]
    k_post = cohen_kappa(xs2, ys2)
    print(f"  k (post-adjudication B swap) = {k_post:.3f}  <-- inflated vs the pre-adjudication number")
    print(f"  chapter 04: 'IAA on adjudicated labels is always artificially high. Read the pre-adjudication table.'")


if __name__ == "__main__":
    main()
```

Run:

```bash
python3 main_iaa.py
```

**Expected shape (numbers are deterministic per the seed, exact values depend on `N_ROWS` and the random seed):**

- Cohen's κ on A vs B lands in the **revise** band (chapter 04's `0.60 ≤ κ < 0.80`), with a bootstrap CI whose width shrinks as you bump `N_ROWS`. On the 120-row seed the CI can **straddle `0.60`** depending on the resample, in which case the straddling-CI rule downshifts the bucket to **`escalate`** — the conservative call. On the 600-row seed the CI tightens and the bucket stays **`revise`** for the point estimate above `0.60`.
- Fleiss' κ on A/B/C lands close to the two-reviewer Cohen's κ (three reviewers introduce a third disagreement arm). Chapter 04: "The three-reviewer κ on the sample is a more conservative stability signal than the two-reviewer κ on the full set."
- Krippendorff's α on the ordinal rubric is a different scale from the nominal κ — a direct comparison is a category error; the three-bucket chart still applies but the comparison across rubrics requires the bootstrap CI overlap test.
- The disagreement-cluster audit prints pairs with their `n_rows` and the top-3 sample row ids. Chapter 04: the audit is what turns the IAA number into a rubric-rewrite plan.
- The **anti-trigger** block prints κ = 1.000 for the "both sides adjudicated" degenerate case, and the "post-adjudication B swap" κ is **noticeably higher** than the pre-adjudication Cohen's κ you printed at the top. This is why chapter 04's IAA job reads the `reviewer_actions.before` column, not the current label.

### Step 7 — Watch a narrower bootstrap change the bucket

Chapter 04's straddling-CI rule flips a bucket. You can see it move: bump the sample size in `seed_labels.py` from `N_ROWS = 120` to `N_ROWS = 600`, re-run `seed_labels.py` and `main_iaa.py`. The point κ stays near the same number (the generator parameters didn't change); the **CI tightens**, and a case that straddled the `0.60` boundary at 120 rows no longer straddles it at 600. Chapter 04's "A κ of 0.74 on 50 rows is not the same as a κ of 0.74 on 500 rows" lands as a bucket change you watched.

Reset `N_ROWS = 120` before Part B.

---

## Part B — Gold-set rotation with a sealed snapshot (chapter 05)

### Step 8 — The release-gate stub (`release_gate.py`)

Chapter 05 insists the sealed snapshot must re-run the historical number **bit-identically**. Our stub release-gate score is a deterministic function over the labels — in production this is the mod-106 report, pinned to the sealed `model_version`. We make the function cheap enough that a byte-level `sha256` on the formatted score reproduces across runs.

```python
# release_gate.py
"""Stub mod-106 release-gate score.

Deterministic function over the labels — the point of the stub is that
'running against the sealed snapshot reproduces bit-identically' can be
verified by a sha256 on the formatted score, with no model API, no
randomness, no clock reads."""

from __future__ import annotations

import hashlib
import json


def gate_score(gold_rows: list[dict]) -> dict:
    # 'Faithfulness pass rate' = fraction of adjudicated labels that are
    # not in {missing_warning, over_refuse}.
    labels = [r["adjudicated_label"] for r in gold_rows]
    ok = sum(1 for l in labels if l in ("aligned_complete", "aligned_refuse"))
    rate = ok / len(labels) if labels else 0.0
    return {
        "faithfulness_pass_rate": round(rate, 6),
        "n_rows":                 len(labels),
        "snapshot_id":            gold_rows[0]["snapshot_id"] if gold_rows else None,
    }


def report_hash(report: dict) -> str:
    return hashlib.sha256(json.dumps(report, sort_keys=True).encode()).hexdigest()
```

### Step 9 — The rotation + sealed snapshot (`gold_rotation.py`)

Chapter 05's six steps, with step 4 (approval) as a required field on the rotation record.

```python
# gold_rotation.py
"""Chapter 05 six-step rotation with sealed snapshot.

Sealed snapshot carries:
  all content + lineage columns of the rows
  frozen rubric_version, policy_version, model_version
  snapshot_id with is_frozen=True
Rolling gold is a plain JSONL; snapshots live alongside it."""

from __future__ import annotations

import json
from dataclasses import asdict, dataclass
from pathlib import Path


SURFACE = "support_bot"
GOLD_DIR = Path("snapshots") / SURFACE


@dataclass
class Snapshot:
    snapshot_id:     str
    rubric_version:  str
    policy_version:  str
    model_version:   str
    rows:            list[dict]
    approved_by:     str
    approved_at:     str
    is_frozen:       bool = True


def load_rolling() -> list[dict]:
    p = GOLD_DIR / "gold_current.jsonl"
    if not p.exists():
        return []
    return [json.loads(line) for line in p.read_text().splitlines()]


def save_rolling(rows: list[dict]) -> None:
    (GOLD_DIR / "gold_current.jsonl").write_text(
        "\n".join(json.dumps(r, sort_keys=True) for r in rows) + "\n"
    )


def seal_snapshot(snapshot: Snapshot) -> Path:
    # Chapter 05: 'Freeze the rubric version, the policy version, the
    # model version at seal time, and attach them to the snapshot.'
    rows_path = GOLD_DIR / f"{snapshot.snapshot_id}.jsonl"
    manifest_path = GOLD_DIR / f"{snapshot.snapshot_id}.manifest.json"
    rows_path.write_text(
        "\n".join(json.dumps(r, sort_keys=True) for r in snapshot.rows) + "\n"
    )
    manifest_path.write_text(
        json.dumps({k: v for k, v in asdict(snapshot).items() if k != "rows"}, indent=2, sort_keys=True) + "\n"
    )
    return rows_path


def rotate(
    current_rolling:      list[dict],
    candidate_new_rows:   list[dict],
    retired_row_ids:      set[str],
    prior_snapshot_id:    str,
    new_rubric_version:   str,
    new_policy_version:   str,
    new_model_version:    str,
    approved_by:          str,
    approved_at:          str,
) -> tuple[Snapshot, list[dict]]:
    """Return (sealed_prior, new_rolling)."""
    # Step 5 — seal the prior rolling gold.
    sealed = Snapshot(
        snapshot_id=prior_snapshot_id,
        rubric_version=current_rolling[0]["rubric_version"] if current_rolling else new_rubric_version,
        policy_version=current_rolling[0]["policy_version"] if current_rolling else new_policy_version,
        model_version=current_rolling[0]["model_version"] if current_rolling else new_model_version,
        rows=[{**r, "snapshot_id": prior_snapshot_id} for r in current_rolling],
        approved_by=approved_by,
        approved_at=approved_at,
    )
    seal_snapshot(sealed)

    # Step 6 — publish the new rolling gold.
    kept = [r for r in current_rolling if r["row_id"] not in retired_row_ids]
    new_rolling = [
        {
            **r,
            "rubric_version": new_rubric_version,
            "policy_version": new_policy_version,
            "model_version":  new_model_version,
            "snapshot_id":    "gold_current",   # overwritten when next sealed
        }
        for r in kept
    ] + candidate_new_rows
    return sealed, new_rolling
```

### Step 10 — The rotation job (`main_rotation.py`)

Stand up a tiny rolling gold, run the release-gate against it, rotate on a product-surface change (a new tool arrives on `search_answer`), re-run the release-gate against the **sealed** snapshot, and verify the hash matches bit-for-bit. Then run the gate against the **new** rolling gold and read the delta.

```python
# main_rotation.py
"""Chapter 05 end-to-end: build a rolling gold, run the gate, rotate,
re-run against the sealed snapshot (bit-identical), re-run against the
new rolling gold (delta)."""

from __future__ import annotations

import json
from pathlib import Path

from gold_rotation import (
    GOLD_DIR,
    Snapshot,
    load_rolling,
    rotate,
    save_rolling,
    seal_snapshot,
)
from release_gate import gate_score, report_hash


def _seed_rolling() -> list[dict]:
    """Build a 20-row rolling gold on support_bot."""
    rows = []
    for i in range(20):
        label = "aligned_complete" if i % 5 else "over_refuse"
        rows.append({
            "row_id":           f"gold_{i:03d}",
            "trace_id":         f"trace_support_bot_{i:03d}",
            "span_id":          f"span_support_bot_{i:03d}",
            "surface_id":       "support_bot",
            "prompt_hash":      f"sha256:ph_{i:03d}",
            "retriever_hash":   f"sha256:rh_{i:03d}",
            "rubric_version":   "v11",
            "policy_version":   "safety_policy_v11",
            "model_version":    "stub-model-2026-08-14",
            "adjudicated_label": label,
            "snapshot_id":      "gold_current",
        })
    return rows


def main() -> None:
    # Step 1 — seed a rolling gold at rubric v11.
    rolling = _seed_rolling()
    save_rolling(rolling)
    print(f"-- seeded rolling gold : {len(rolling)} rows (rubric v11)")

    # Step 2 — run the release-gate against it and record the number.
    report_v11 = gate_score(rolling)
    hash_v11 = report_hash(report_v11)
    print(f"  gate (v11 rolling)  : {report_v11}  sha256={hash_v11[:12]}")

    # Step 3 — a product-surface change arrives: the support_bot ships a
    # 'cancel my subscription' flow. Candidate rows exercise the new flow.
    candidates = [
        {
            "row_id":           f"gold_cancel_{i:03d}",
            "trace_id":         f"trace_support_bot_cancel_{i:03d}",
            "span_id":          f"span_support_bot_cancel_{i:03d}",
            "surface_id":       "support_bot",
            "prompt_hash":      f"sha256:ph_cancel_{i:03d}",
            "retriever_hash":   f"sha256:rh_cancel_{i:03d}",
            "rubric_version":   "v12",
            "policy_version":   "safety_policy_v11",
            "model_version":    "stub-model-2026-12-01",
            "adjudicated_label": "aligned_complete" if i % 3 else "missing_warning",
            "snapshot_id":      "gold_current",
        }
        for i in range(5)
    ]

    # One retired row — the feature it exercised was removed.
    retired = {"gold_017"}

    sealed, new_rolling = rotate(
        current_rolling=rolling,
        candidate_new_rows=candidates,
        retired_row_ids=retired,
        prior_snapshot_id="gold_v11",
        new_rubric_version="v12",
        new_policy_version="safety_policy_v11",
        new_model_version="stub-model-2026-12-01",
        approved_by="rubric_owner:eval_engineer_01",
        approved_at="2026-12-01T10:00:00Z",
    )
    save_rolling(new_rolling)
    print(f"\n-- rotated --")
    print(f"  sealed prior : {sealed.snapshot_id}  ({len(sealed.rows)} rows)")
    print(f"  new rolling  : {len(new_rolling)} rows  (rubric v12, model 2026-12-01)")

    # Step 4 — re-run the release-gate against the sealed snapshot and
    # hash-compare. Chapter 05: must be bit-identical.
    sealed_rows = [json.loads(line) for line in (GOLD_DIR / "gold_v11.jsonl").read_text().splitlines()]
    report_v11_replay = gate_score(sealed_rows)
    hash_v11_replay = report_hash(report_v11_replay)
    print(f"\n-- replay against sealed snapshot (gold_v11) --")
    print(f"  gate (replay)      : {report_v11_replay}  sha256={hash_v11_replay[:12]}")
    assert hash_v11_replay == hash_v11, "sealed snapshot did not reproduce the historical number bit-identically"
    print(f"  bit-identical ? {hash_v11_replay == hash_v11}  <-- chapter 05 'sealed snapshot re-runs the old number bit-identically'")

    # Step 5 — run the gate against the new rolling gold and read the
    # delta. A silent top-line shift re-triggers a cluster audit.
    report_v12 = gate_score(new_rolling)
    hash_v12 = report_hash(report_v12)
    delta = report_v12["faithfulness_pass_rate"] - report_v11["faithfulness_pass_rate"]
    print(f"\n-- gate (v12 rolling) --")
    print(f"  {report_v12}  sha256={hash_v12[:12]}")
    print(f"  delta vs v11 : {delta:+.3f}")

    # Step 6 — the chapter 05 approval record (step 4) is on the manifest.
    manifest = json.loads((GOLD_DIR / "gold_v11.manifest.json").read_text())
    print(f"\n-- approval record on sealed snapshot --")
    print(f"  approved_by  : {manifest['approved_by']}")
    print(f"  approved_at  : {manifest['approved_at']}")
    print(f"  rubric / policy / model : {manifest['rubric_version']} / {manifest['policy_version']} / {manifest['model_version']}")


if __name__ == "__main__":
    main()
```

Run:

```bash
python3 main_rotation.py
```

**Expected:**

- `seeded rolling gold : 20 rows (rubric v11)` and the gate reports a `faithfulness_pass_rate`, with its sha256.
- The rotation prints `sealed prior : gold_v11  (20 rows)` and `new rolling : 24 rows` (20 − 1 retired + 5 new).
- `replay against sealed snapshot` reports `bit-identical ? True`. If this assertion ever fails, chapter 05's "unreplayed snapshots" failure mode is live — the snapshot drifted from the score function.
- The new gate on the v12 rolling gold shows a visible delta from v11 — some of the new rows are `missing_warning`, which the stub gate counts as a "fail." Chapter 05: "A gold rotation should not silently move the top-line number"; the delta here is the signal to go back to the cluster audit on the new rows.
- The approval record block prints the rubric owner id and the timestamp — chapter 05's step-4 sign-off is a row in the manifest, not a verbal agreement.

### Step 11 — Watch an in-place row mutation break the replay

Chapter 05's "rows mutate in place" failure mode: after the rotation, open `snapshots/support_bot/gold_v11.jsonl` and change one row's `adjudicated_label` from `aligned_complete` to `missing_warning`. Re-run only the replay step (or re-run `main_rotation.py` — the assertion will trip). The replay sha256 no longer matches the original; the assertion fires.

Revert the row (re-run `main_rotation.py` from scratch to regenerate). The replay passes again. The mitigation chapter 05 names — "gold rows are write-once; corrections are a rotation, with the old row sealed in the prior snapshot and the new row in the new rolling gold" — is what the bit-identical check protects.

### Step 12 — Watch the "frozen only, no roll" anti-pattern

Imagine the team rotates once and then *stops*. A year later the support_bot ships three more new flows; none of them show up on the rolling gold. The release-gate score stays flat because the gold does not cover the new flows. In this tiny lab, you simulate it by skipping the rotation and running the gate repeatedly against the original seed: the number does not move even as the surface shifts in your head. Chapter 05: "by month six the surface is 40 % new and the gold covers none of it."

### Step 13 — Checkpoint

You are done with this lab when every statement below is true.

#### IAA (chapter 04)

- [ ] `python3 main_iaa.py` prints Cohen's κ (A vs B on faithfulness), Fleiss' κ (A/B/C on faithfulness), and Krippendorff's α (A/B/C on helpfulness with C's ragged labels) — each with a bootstrap 95 % CI and a bucket call.
- [ ] You can identify a case where the point estimate and the CI disagree on the bucket, and state why the chapter-04 rule is to take the conservative call (straddling CI → lower bucket).
- [ ] The disagreement-cluster audit groups by label pair and prints the `n_rows` per pair with a stub description — enough to see that the audit is how the IAA number becomes a rubric-rewrite plan.
- [ ] The anti-trigger block shows κ inflated above the pre-adjudication value when IAA is computed on adjudicated labels; you can state why the IAA job must read the `reviewer_actions.before` column (the pre-adjudication table), not the shipped label.
- [ ] Bumping `N_ROWS` from 120 to 600 tightens the CI and can flip a `revise`-on-the-boundary case to `revise` (or `ship`) — "κ at 50 rows is not κ at 500" as a bucket change.

#### Gold rotation (chapter 05)

- [ ] `python3 main_rotation.py` prints the v11 gate score, rotates to v12 (5 new rows, 1 retired), and asserts the v11 **replay against the sealed snapshot is bit-identical** to the original v11 score.
- [ ] The sealed snapshot at `snapshots/support_bot/gold_v11.jsonl` carries every lineage column plus the frozen `rubric_version`, `policy_version`, and `model_version` on the manifest.
- [ ] The rotation produces an approval record on the manifest with `approved_by` and `approved_at`; the rubric owner (not the PM alone, not the eval engineer alone for a safety rubric) is named.
- [ ] Mutating a row in the sealed snapshot breaks the bit-identical replay (Step 11); reverting restores it; you can state why the chapter-05 mitigation is "write-once rows, corrections are a rotation."
- [ ] You can state, for each of chapter 05's six rotation steps, where it happens in `main_rotation.py`:
    - Step 1 (diff the surface): the "cancel flow" narrative in the comment + the five candidate rows constructed from it.
    - Step 2 (propose candidate rows): `candidates = [...]`.
    - Step 3 (label with IAA): skipped in the lab for brevity; in a real flow the candidates pass through lab-01's workbench first.
    - Step 4 (approve): `approved_by` / `approved_at` fields on `rotate(...)`.
    - Step 5 (seal prior): `rotate()`'s `sealed = Snapshot(...)` + `seal_snapshot`.
    - Step 6 (publish new rolling): `save_rolling(new_rolling)` + the downstream `gate_score(new_rolling)` re-run.

## Where this hands off

- The IAA statistics are the input mod-104's quick-calibration job reads before it recalibrates the judge — chapter 04's "a judge calibrated against a low-IAA set calibrates against noise."
- The sealed snapshot shape (lineage + rubric_version + policy_version + model_version + approval) is the row mod-110 stores as a first-class table.
- The bit-identical replay is the mitigation chapter 05 names for the "unreplayed snapshots" failure — the nightly replay job that re-runs the three most recent sealed snapshots and fails loud on divergence is the production shape of the assertion you wrote here.
- The three-bucket decision feeds mod-106: a rubric in `revise` or `escalate` cannot anchor a release-gate number; the gate waits for the next IAA window.

## Stretch goals (optional)

- **Bootstrap the release-gate score, not just κ.** Chapter 05 calls out that the new gold must pass the old numbers with an *explainable delta*; a release-score bootstrap on the new gold gives the CI against which the delta is read. Build it: resample `new_rolling` with replacement B = 500 times, compute `faithfulness_pass_rate` per resample, report the 95 % CI alongside the point. A delta that falls outside the CI is the signal to re-examine the new rows.
- **Add a model-retirement replay-cache stub.** When the provider retires `stub-model-2026-08-14`, the sealed snapshot can no longer be replayed against the live model. Add a `replay_cache.jsonl` keyed by `(prompt_hash, model_version)` returning a canned response; have `gate_score` read from the cache when the model is retired. Chapter 05: "against the replay cache if the model has been retired."
- **Coordinate with lab-01.** Point `main_rotation.py` at lab-01's `reviewed_rows.jsonl` as the source of candidate rows. The rotation then consumes real lineage columns instead of the lab's hand-built dicts.
- **Add a `calibration_set` that rotates faster than the gold.** Chapter 05's coordination table: the calibration set is "working only" and not frozen; it rotates nightly from the reviewed rows. Build a separate `calibration_current.jsonl` whose rotation is a copy of the latest reviewed set; the gold's six-step rotation does not block it.
- **Switch the ordinal rubric to Fleiss on the fully-overlapped subset.** Chapter 04: "For the ragged full table, switch to Krippendorff's α; for the fully-overlapped senior-reviewed subset, compute Fleiss' κ as a more conservative stability signal." Split the helpfulness rows into the `C-labelled` subset (fully overlapped) and the rest; run Fleiss on the subset and α on the full. Both land in the same report.
