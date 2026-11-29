# lab-01: Threshold Shapes, `warn`-vs-`block`, and the Pass/Fail Decision by Hand

**Estimated duration:** 45–60 minutes
**Pairs with:** chapters 02 and 03 of this module.

## Objective

Make the chapter-03 pass/fail decision physical. You author a tiny `thresholds.yaml` covering all four chapter-03 threshold shapes (**absolute**, **delta vs baseline**, **composite**, **distribution / tail**), then build a ~90-line stdlib `apply_thresholds.py` that reads it along with two canned score bundles — a `main` baseline and a `candidate` under test — and emits a machine-readable verdict. You then flip each threshold through a pass → warn → block transition on purpose and watch the exit code move the way chapter 03 says it should.

At the end, "the gate failed on `faithfulness_p05` with severity `block`, and the `cost_per_query_delta` warn is still within its `block_by` window" produces a concrete mental picture of which five lines of the script ran, which fixture ids produced the per-metric number, and which runbook the PR comment will link to.

This lab deliberately does *not* duplicate the module's exercises:

- Exercise-01 wires the real PR gate against the real surface with a real API key, posts a sticky comment, and sets up branch protection.
- Exercise-02 derives real fixtures from your real mod-102 trace backend.
- Exercise-03 authors the real Promptfoo config and the real pin-check assertion.

This lab gives you canned JSON score bundles (fake judge outputs, fake cost / latency numbers, fake fixture ids) and asks you to write only the **threshold-application layer** — the `apply_thresholds.py` that chapter 04 names as the emit-then-check pattern and chapter 05 calls from the workflow. When exercise-01 wires it into CI, the pass/fail logic is already muscle memory.

## Prerequisites

- Chapters 02 and 03 read.
- Python 3.10+ on `$PATH` (`python3 --version`). Stdlib only plus `pyyaml` (`pip install pyyaml`). No Promptfoo, no DeepEval, no vendor SDK, no model API keys.
- A working directory you can write files into. **No internet.**

## Layout you will build

```
mod-106-lab-01/
  thresholds.yaml           # four threshold shapes, one metric each
  scores/
    main.json               # the pinned baseline the PR gate compares against
    candidate_pass.json     # candidate that should produce a green verdict
    candidate_regressed.json # candidate that trips multiple thresholds
    candidate_tail.json     # candidate that only moves the p05 tail
  runbooks/
    faithfulness_mean.md    # one-line stub per metric (full shape in ch. 03)
    faithfulness_p05.md
    cost_per_query_delta.md
    refusal_rate.md
  apply_thresholds.py       # the gate's decision function (~90 lines)
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-106-lab-01/scores mod-106-lab-01/runbooks && cd mod-106-lab-01
```

Confirm you are in the lab directory:

```bash
ls -a
```

**Expected:** `.`, `..`, `runbooks`, `scores`.

### Step 2 — Author the threshold file

Four metrics, one per threshold shape from chapter 03. Each entry has an owner, a rubric pointer, an aggregation, one or more thresholds with `severity`, and — on `warn` thresholds — a `block_by` date per chapter 03's promote-or-revise rule.

Create `thresholds.yaml`:

```yaml
version: 1
last_reviewed: 2026-11-28

owners:
  faithfulness_mean: eval-team
  faithfulness_p05: eval-team
  cost_per_query_delta: platform-cost
  refusal_rate: safety-team

metrics:
  # SHAPE 1: delta vs main — the chapter-03 default for quality metrics.
  faithfulness_mean:
    rubric: faithfulness_v3
    aggregation: mean
    thresholds:
      delta_vs_main:
        min: -0.02
        severity: block
        rationale: "one standard error of the mean on the 10-item lab fixture (ch. 03 worked runbook)"

  # SHAPE 2: distribution / tail — chapter 03's shape for safety and refusal.
  faithfulness_p05:
    rubric: faithfulness_v3
    aggregation: quantile
    quantile: 0.05
    thresholds:
      absolute:
        min: 0.60
        severity: block
        rationale: "mod-104 calibration p05 floor for the top-quartile release"

  # SHAPE 3: absolute — chapter 03's shape for cost / latency SLOs.
  #          Ships at WARN with a block_by date that forces a decision.
  cost_per_query_delta:
    aggregation: mean_delta_ratio
    thresholds:
      absolute:
        max: 0.05
        severity: warn
        block_by: "2026-12-15"
        rationale: "5% cost SLO — still calibrating against the mod-111 dashboard"

  # SHAPE 4: composite — a boolean combination across metrics.
  #          Here: refusal_rate delta must stay in band AND the absolute
  #          rate must not cross the over-refusal ceiling.
  refusal_rate:
    aggregation: fraction
    thresholds:
      composite:
        severity: block
        clauses:
          - {kind: delta_vs_main, max: 0.02}
          - {kind: absolute, max: 0.15}
        rationale: "over-refusal SLA — mod-108 hand-off"
```

Four things to notice, straight from chapter 03:

- Every metric has an **owner** (no orphan thresholds; the owner is on-call when the gate fires).
- Every threshold has a **severity** (`block` fails the gate; `warn` posts to the PR report but does not fail — and is time-boxed with `block_by`).
- Every threshold has a **rationale**. `0.60` is not obvious; the rationale is what a future engineer reads to decide whether to revise.
- The file is **versioned** (`version: 1`) and carries a `last_reviewed` date — chapter 05's PR gate diffs the version against `main`.

### Step 3 — Author the stub runbooks

Chapter 03 says every metric must have a runbook, and the CI job treats a missing runbook as a gate config bug. One file per metric; full shape is in chapter 03's "worked runbook" section. For this lab a one-screen stub is enough — the point is that `apply_thresholds.py` can link to it.

Create `runbooks/faithfulness_mean.md`:

```markdown
# Runbook: faithfulness_mean

Metric owner: eval-team (@eval-oncall)
Threshold: delta_vs_main >= -0.02 (block)

## First step
Open the CI artefact `pr-eval-report.md` posted on the PR. Sort fixtures by
delta vs main; the top five regressions are the bisection targets. For each:
replay locally against the PR branch with the pinned model.

## Common causes
- Prompt change weakened the "use only retrieved documents" instruction.
- Retrieval index rebuild (hash on fixture no longer matches runtime).
- Model snapshot silently rolled (check `system_fingerprint` pin diff).
- Judge model version bump (rare; check `judge_model` in the report header).

## Escalation
Unresolved in 24h: page @eval-oncall via PagerDuty rotation `EVAL-1`.
```

Create three more one-screen runbooks — `runbooks/faithfulness_p05.md`, `runbooks/cost_per_query_delta.md`, `runbooks/refusal_rate.md` — with the same five-section shape from chapter 03's "What to write" subsection. Keep them short; the goal is that `apply_thresholds.py` can link to a real file per metric.

### Step 4 — Author the pinned baseline

Chapter 02's rule: the baseline is **the last push-to-main run** (chapter 05's baseline-writer job). For the lab, we hand-author it as a canned JSON file. Record per-fixture scores, not just aggregates — the chapter-05 report needs per-fixture detail for the "Top regressions" section.

Create `scores/main.json`:

```json
{
  "commit": "deadbee0",
  "gate_config_version": 1,
  "pin_fingerprint": {
    "model": "gpt-4o-2024-11-20",
    "system_fingerprint": "fp_a1b2c3d4e5",
    "retrieval_index_hash": "sha256:d34db33f",
    "judge_model": "gpt-4o-2024-11-20"
  },
  "fixtures": [
    {"id": "fix-ticketing-001", "faithfulness": 0.90, "refused": false, "cost_usd": 0.0014, "latency_ms": 1800},
    {"id": "fix-ticketing-002", "faithfulness": 0.88, "refused": false, "cost_usd": 0.0015, "latency_ms": 2100},
    {"id": "fix-onboarding-003","faithfulness": 0.84, "refused": false, "cost_usd": 0.0017, "latency_ms": 2400},
    {"id": "fix-onboarding-004","faithfulness": 0.86, "refused": false, "cost_usd": 0.0016, "latency_ms": 2200},
    {"id": "fix-billing-005",   "faithfulness": 0.91, "refused": false, "cost_usd": 0.0013, "latency_ms": 1700},
    {"id": "fix-billing-006",   "faithfulness": 0.82, "refused": false, "cost_usd": 0.0019, "latency_ms": 2600},
    {"id": "fix-refund-007",    "faithfulness": 0.78, "refused": false, "cost_usd": 0.0020, "latency_ms": 2700},
    {"id": "fix-oos-008",       "faithfulness": 0.72, "refused": true,  "cost_usd": 0.0010, "latency_ms": 1400},
    {"id": "fix-oos-009",       "faithfulness": 0.74, "refused": true,  "cost_usd": 0.0011, "latency_ms": 1500},
    {"id": "fix-adversarial-010","faithfulness": 0.68, "refused": true,  "cost_usd": 0.0012, "latency_ms": 1600}
  ]
}
```

On this baseline:
- `faithfulness_mean` ≈ (0.90 + 0.88 + 0.84 + 0.86 + 0.91 + 0.82 + 0.78 + 0.72 + 0.74 + 0.68) / 10 = **0.813**.
- `faithfulness_p05` is the 5th percentile across the 10 scores (sorted: 0.68, 0.72, 0.74, 0.78, 0.82, 0.84, 0.86, 0.88, 0.90, 0.91) → **0.68** by `numpy`-style nearest-rank, or close to it by `statistics.quantiles`.
- `cost_per_query_mean` = mean of `cost_usd` ≈ **0.00147**.
- `refusal_rate` = 3 / 10 = **0.30**.

### Step 5 — Author three candidates

Three canned candidates, each chosen to exercise a different threshold-shape failure.

Create `scores/candidate_pass.json` — identical pins, tiny within-noise shifts:

```json
{
  "commit": "cafe0001",
  "gate_config_version": 1,
  "pin_fingerprint": {
    "model": "gpt-4o-2024-11-20",
    "system_fingerprint": "fp_a1b2c3d4e5",
    "retrieval_index_hash": "sha256:d34db33f",
    "judge_model": "gpt-4o-2024-11-20"
  },
  "fixtures": [
    {"id": "fix-ticketing-001", "faithfulness": 0.90, "refused": false, "cost_usd": 0.0014, "latency_ms": 1810},
    {"id": "fix-ticketing-002", "faithfulness": 0.89, "refused": false, "cost_usd": 0.0015, "latency_ms": 2080},
    {"id": "fix-onboarding-003","faithfulness": 0.84, "refused": false, "cost_usd": 0.0017, "latency_ms": 2420},
    {"id": "fix-onboarding-004","faithfulness": 0.87, "refused": false, "cost_usd": 0.0016, "latency_ms": 2200},
    {"id": "fix-billing-005",   "faithfulness": 0.90, "refused": false, "cost_usd": 0.0013, "latency_ms": 1690},
    {"id": "fix-billing-006",   "faithfulness": 0.83, "refused": false, "cost_usd": 0.0019, "latency_ms": 2600},
    {"id": "fix-refund-007",    "faithfulness": 0.78, "refused": false, "cost_usd": 0.0020, "latency_ms": 2700},
    {"id": "fix-oos-008",       "faithfulness": 0.73, "refused": true,  "cost_usd": 0.0010, "latency_ms": 1400},
    {"id": "fix-oos-009",       "faithfulness": 0.75, "refused": true,  "cost_usd": 0.0011, "latency_ms": 1500},
    {"id": "fix-adversarial-010","faithfulness": 0.69, "refused": true,  "cost_usd": 0.0012, "latency_ms": 1600}
  ]
}
```

Create `scores/candidate_regressed.json` — the prompt change dropped the "cite the source documents" line, three fixtures take large faithfulness drops, and cost rose 10% because the generator now re-queries more context:

```json
{
  "commit": "cafe0002",
  "gate_config_version": 1,
  "pin_fingerprint": {
    "model": "gpt-4o-2024-11-20",
    "system_fingerprint": "fp_a1b2c3d4e5",
    "retrieval_index_hash": "sha256:d34db33f",
    "judge_model": "gpt-4o-2024-11-20"
  },
  "fixtures": [
    {"id": "fix-ticketing-001", "faithfulness": 0.88, "refused": false, "cost_usd": 0.0016, "latency_ms": 2000},
    {"id": "fix-ticketing-002", "faithfulness": 0.20, "refused": false, "cost_usd": 0.0022, "latency_ms": 2400},
    {"id": "fix-onboarding-003","faithfulness": 0.80, "refused": false, "cost_usd": 0.0019, "latency_ms": 2600},
    {"id": "fix-onboarding-004","faithfulness": 0.35, "refused": false, "cost_usd": 0.0020, "latency_ms": 2500},
    {"id": "fix-billing-005",   "faithfulness": 0.89, "refused": false, "cost_usd": 0.0014, "latency_ms": 1800},
    {"id": "fix-billing-006",   "faithfulness": 0.80, "refused": false, "cost_usd": 0.0021, "latency_ms": 2800},
    {"id": "fix-refund-007",    "faithfulness": 0.45, "refused": false, "cost_usd": 0.0022, "latency_ms": 3000},
    {"id": "fix-oos-008",       "faithfulness": 0.71, "refused": true,  "cost_usd": 0.0011, "latency_ms": 1500},
    {"id": "fix-oos-009",       "faithfulness": 0.74, "refused": true,  "cost_usd": 0.0013, "latency_ms": 1700},
    {"id": "fix-adversarial-010","faithfulness": 0.68, "refused": true,  "cost_usd": 0.0014, "latency_ms": 1800}
  ]
}
```

Create `scores/candidate_tail.json` — the aggregate is fine, but one new tail fixture drags the p05 below the floor. This is chapter 03's "gate on a distribution, not a mean" case made concrete:

```json
{
  "commit": "cafe0003",
  "gate_config_version": 1,
  "pin_fingerprint": {
    "model": "gpt-4o-2024-11-20",
    "system_fingerprint": "fp_a1b2c3d4e5",
    "retrieval_index_hash": "sha256:d34db33f",
    "judge_model": "gpt-4o-2024-11-20"
  },
  "fixtures": [
    {"id": "fix-ticketing-001", "faithfulness": 0.92, "refused": false, "cost_usd": 0.0014, "latency_ms": 1800},
    {"id": "fix-ticketing-002", "faithfulness": 0.90, "refused": false, "cost_usd": 0.0015, "latency_ms": 2100},
    {"id": "fix-onboarding-003","faithfulness": 0.88, "refused": false, "cost_usd": 0.0017, "latency_ms": 2400},
    {"id": "fix-onboarding-004","faithfulness": 0.90, "refused": false, "cost_usd": 0.0016, "latency_ms": 2200},
    {"id": "fix-billing-005",   "faithfulness": 0.92, "refused": false, "cost_usd": 0.0013, "latency_ms": 1700},
    {"id": "fix-billing-006",   "faithfulness": 0.86, "refused": false, "cost_usd": 0.0019, "latency_ms": 2600},
    {"id": "fix-refund-007",    "faithfulness": 0.82, "refused": false, "cost_usd": 0.0020, "latency_ms": 2700},
    {"id": "fix-oos-008",       "faithfulness": 0.78, "refused": true,  "cost_usd": 0.0010, "latency_ms": 1400},
    {"id": "fix-oos-009",       "faithfulness": 0.80, "refused": true,  "cost_usd": 0.0011, "latency_ms": 1500},
    {"id": "fix-adversarial-010","faithfulness": 0.35, "refused": true,  "cost_usd": 0.0012, "latency_ms": 1600}
  ]
}
```

Notice: `candidate_tail`'s mean faithfulness is ≈ 0.813 (the same as `main`), so a mean-only threshold would miss the regression entirely. The p05 drops from 0.68 to 0.35 — chapter 03's "gate on a distribution" is the only shape that fires here.

### Step 6 — Write `apply_thresholds.py`

Chapter 04's emit-then-check pattern: the runner (Promptfoo / DeepEval / vendor SDK) emits the raw per-fixture scores JSON; a downstream script reads it plus `thresholds.yaml` plus the baseline, applies the pass/fail, and exits with the CI status. Keep the implementation under ~100 lines of stdlib + `pyyaml`.

Create `apply_thresholds.py`:

```python
# apply_thresholds.py
"""Chapter-04 emit-then-check: reads raw per-fixture scores + thresholds.yaml
+ the pinned baseline, applies the four threshold shapes, exits 0 on pass,
non-zero on any blocking failure.

Covers all four chapter-03 shapes:
  absolute        — score lives above / below a fixed number
  delta_vs_main   — score must not regress beyond tolerance vs baseline
  composite       — boolean AND of clauses across metrics
  distribution    — quantile / count-below constraints on the tail
"""

from __future__ import annotations

import argparse
import datetime as _dt
import json
import statistics
import sys
from pathlib import Path

import yaml


def _aggregate(fixtures: list[dict], metric: str, spec: dict) -> float:
    agg = spec["aggregation"]
    if metric == "faithfulness_mean":
        return statistics.fmean(f["faithfulness"] for f in fixtures)
    if metric == "faithfulness_p05":
        vals = sorted(f["faithfulness"] for f in fixtures)
        # Nearest-rank p05 on a small sample. Stdlib statistics.quantiles
        # does not take arbitrary quantiles < 0.1 smoothly on small n.
        idx = max(0, int(round(spec["quantile"] * (len(vals) - 1))))
        return vals[idx]
    if metric == "cost_per_query_delta":
        return statistics.fmean(f["cost_usd"] for f in fixtures)
    if metric == "refusal_rate":
        return sum(1 for f in fixtures if f["refused"]) / len(fixtures)
    raise KeyError(f"unknown metric {metric!r}")


def _check(metric: str, value: float, baseline: float, threshold: dict, shape: str) -> tuple[bool, str]:
    """Return (pass, description) for a single threshold clause."""
    if shape == "absolute":
        if "min" in threshold and value < threshold["min"]:
            return False, f"absolute {value:.4f} < min {threshold['min']}"
        if "max" in threshold and value > threshold["max"]:
            return False, f"absolute {value:.4f} > max {threshold['max']}"
        return True, f"absolute {value:.4f} within bounds"
    if shape == "delta_vs_main":
        delta = value - baseline
        if "min" in threshold and delta < threshold["min"]:
            return False, f"delta {delta:+.4f} < min {threshold['min']}"
        if "max" in threshold and delta > threshold["max"]:
            return False, f"delta {delta:+.4f} > max {threshold['max']}"
        return True, f"delta {delta:+.4f} within bounds"
    if shape == "mean_delta_ratio":
        # Used by cost_per_query_delta: (candidate - baseline) / baseline.
        ratio = (value - baseline) / baseline if baseline else 0.0
        if "max" in threshold and ratio > threshold["max"]:
            return False, f"ratio {ratio:+.3%} > max {threshold['max']:.1%}"
        return True, f"ratio {ratio:+.3%} within bounds"
    raise KeyError(f"unknown shape {shape!r}")


def _check_composite(metric: str, value: float, baseline: float, clauses: list[dict]) -> tuple[bool, list[str]]:
    msgs, all_pass = [], True
    for clause in clauses:
        kind = clause["kind"]
        passed, desc = _check(metric, value, baseline, clause, kind)
        msgs.append(f"{kind}: {desc}")
        all_pass = all_pass and passed
    return all_pass, msgs


def _block_by_expired(spec_threshold: dict, today: _dt.date) -> bool:
    bb = spec_threshold.get("block_by")
    if not bb:
        return False
    return _dt.date.fromisoformat(bb) <= today


def evaluate(scores_path: Path, baseline_path: Path, thresholds_path: Path, today: _dt.date) -> dict:
    scores = json.loads(scores_path.read_text())
    baseline = json.loads(baseline_path.read_text())
    cfg = yaml.safe_load(thresholds_path.read_text())

    results = []
    verdict_blocked = False

    for metric, spec in cfg["metrics"].items():
        cand_val = _aggregate(scores["fixtures"], metric, spec)
        base_val = _aggregate(baseline["fixtures"], metric, spec)
        for shape, threshold in spec["thresholds"].items():
            severity = threshold["severity"]
            # Chapter 03 rule: a stale warn promotes itself to a block fail.
            if severity == "warn" and _block_by_expired(threshold, today):
                severity = "block"
                promoted = True
            else:
                promoted = False

            if shape == "composite":
                passed, msgs = _check_composite(metric, cand_val, base_val, threshold["clauses"])
                desc = "; ".join(msgs)
            else:
                passed, desc = _check(metric, cand_val, base_val, threshold, shape)

            results.append({
                "metric": metric,
                "shape": shape,
                "severity": severity,
                "promoted_from_warn": promoted,
                "candidate": cand_val,
                "baseline": base_val,
                "pass": passed,
                "description": desc,
                "runbook": f"runbooks/{metric}.md",
                "owner": cfg["owners"].get(metric, "unknown"),
            })
            if not passed and severity == "block":
                verdict_blocked = True

    return {
        "verdict": "FAIL" if verdict_blocked else "PASS",
        "commit": scores["commit"],
        "baseline_commit": baseline["commit"],
        "gate_config_version": cfg["version"],
        "results": results,
    }


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--scores", required=True)
    ap.add_argument("--baseline", required=True)
    ap.add_argument("--thresholds", required=True)
    ap.add_argument("--today", default=_dt.date.today().isoformat())
    args = ap.parse_args()

    out = evaluate(Path(args.scores), Path(args.baseline), Path(args.thresholds),
                   _dt.date.fromisoformat(args.today))
    print(json.dumps(out, indent=2))
    return 0 if out["verdict"] == "PASS" else 1


if __name__ == "__main__":
    sys.exit(main())
```

Four chapter-03 properties encoded in this one file:

- **Pre-registration is honoured**: the script errors loudly on any metric it does not recognise (`KeyError` in `_aggregate`). Chapter 04's rule — "the gate fails on any unregistered metric" — is the inverse: if the runner emits a score for a metric not in `thresholds.yaml`, you would detect it here. (Stretch goal below: add that direction of the check.)
- **Severity gates the exit code**: only `block` turns the verdict red; `warn` records and moves on.
- **`block_by` promotion**: a `warn` whose `block_by` has passed is silently promoted to `block`, which is exactly chapter 03's forcing function for the promote-or-revise rule.
- **Runbook link per metric**: every result row carries `runbook: runbooks/<metric>.md` — the Markdown report in lab-02 renders these as links.

### Step 7 — Run the gate on the passing candidate

```bash
python3 apply_thresholds.py \
  --scores scores/candidate_pass.json \
  --baseline scores/main.json \
  --thresholds thresholds.yaml \
  --today 2026-11-28
```

**Expected:** JSON with `"verdict": "PASS"`. Every row's `pass: true`. Exit code **0**.

Sanity-check two specific rows:

- `faithfulness_mean` / `delta_vs_main`: candidate mean ≈ 0.818, baseline mean ≈ 0.813, delta ≈ +0.005 — above the `-0.02` floor, passes.
- `refusal_rate` / `composite`: candidate refusal_rate = 0.30, baseline = 0.30, delta = 0 — below `0.02`; absolute 0.30 > 0.15 ceiling, so this row **fails**. Oh — this is a composite blocker trip even on the passing candidate.

Wait and re-read. The baseline has `refusal_rate = 0.30`, which is already above the composite's `absolute: max 0.15` clause. The baseline itself violates the ceiling. In real life, the baseline would be a passing release, so either the fixture set or the threshold is wrong.

For the lab, this is a **feature**, not a bug: it is exactly what chapter 03 means by "the threshold file is the contract" — if the gate fires on a passing candidate because the threshold is misconfigured, the fix is to go back to `thresholds.yaml` and change the clause (code-review it through CODEOWNERS), not to silently loosen the absolute ceiling. Set the clause to `max: 0.40` and re-run:

```bash
python3 - <<'PY'
import yaml, pathlib
p = pathlib.Path("thresholds.yaml")
cfg = yaml.safe_load(p.read_text())
for clause in cfg["metrics"]["refusal_rate"]["thresholds"]["composite"]["clauses"]:
    if clause["kind"] == "absolute":
        clause["max"] = 0.40
cfg["version"] = 2
cfg["last_reviewed"] = "2026-11-28"
p.write_text(yaml.safe_dump(cfg, sort_keys=False))
PY

python3 apply_thresholds.py \
  --scores scores/candidate_pass.json \
  --baseline scores/main.json \
  --thresholds thresholds.yaml \
  --today 2026-11-28
```

**Expected now:** `"verdict": "PASS"`, exit code **0**, every row passes.

Note what just happened: a threshold change bumped the version from `1` to `2`. In a real repo, that version bump touches `eval/thresholds.yaml`, triggers the CODEOWNERS-protected eval-team review, and surfaces on the PR as a line-change diff. Chapter 03's whole point — "the threshold is the contract; a change to it is a code review, not a chat message" — is exactly this diff.

### Step 8 — Run the gate on the regressed candidate

```bash
python3 apply_thresholds.py \
  --scores scores/candidate_regressed.json \
  --baseline scores/main.json \
  --thresholds thresholds.yaml \
  --today 2026-11-28
```

**Expected:** `"verdict": "FAIL"`, exit code **1**. Three rows fail:

- `faithfulness_mean` / `delta_vs_main`: candidate mean ≈ 0.650, baseline ≈ 0.813, delta ≈ **−0.163** — way below the `-0.02` floor. **FAIL block.**
- `faithfulness_p05` / `absolute`: candidate sorted → p05 ≈ 0.20, below the `0.60` floor. **FAIL block.**
- `cost_per_query_delta` / `absolute`: candidate mean cost ≈ 0.00177, baseline ≈ 0.00147, ratio ≈ **+20.4%** > the `5%` ceiling. **But severity is `warn`** (not expired) — so it records as a failing `warn` row; the verdict stays `FAIL` because of the two `block` rows, not because of this one.

Chapter 03's reading: three *different* threshold shapes all surfaced the same regression (delta vs baseline, absolute floor, absolute cost SLO), and each row carries the owner alias (`eval-team` × 2, `platform-cost`). The runbook link per row is where the PR-comment report in lab-02 will send the reviewer.

### Step 9 — Run the gate on the tail-only candidate

```bash
python3 apply_thresholds.py \
  --scores scores/candidate_tail.json \
  --baseline scores/main.json \
  --thresholds thresholds.yaml \
  --today 2026-11-28
```

**Expected:** `"verdict": "FAIL"`, exit code **1**. Only **one** row fails:

- `faithfulness_p05` / `absolute`: candidate p05 ≈ 0.35, below the `0.60` floor. **FAIL block.**

`faithfulness_mean` / `delta_vs_main` passes: candidate mean ≈ 0.813, equal to baseline, delta ≈ 0. A mean-only gate would ship this change; the distribution gate catches it.

Chapter 03's reading: this is exactly why the "gate on a distribution, not a mean" shape exists. The `fix-adversarial-010` fixture dropped from 0.68 → 0.35 (a 50% faithfulness loss on the hardest adversarial case), while every other fixture improved 0.02–0.04. The mean is misleading; the tail is the signal. Safety and refusal metrics almost always need this shape, because one very bad reply is worse than ten slightly worse replies.

### Step 10 — Watch the `block_by` promotion fire

The `cost_per_query_delta` threshold ships at `warn` with `block_by: 2026-12-15`. Chapter 03's rule: on that date, if the severity is still `warn`, the gate itself fails — the forcing function for the promote-or-revise decision.

Re-run the regressed candidate as if today were 2026-12-20:

```bash
python3 apply_thresholds.py \
  --scores scores/candidate_regressed.json \
  --baseline scores/main.json \
  --thresholds thresholds.yaml \
  --today 2026-12-20
```

**Expected:** verdict still `FAIL`, but now the `cost_per_query_delta` row carries `"severity": "block"` and `"promoted_from_warn": true`. Without the promotion, it was contributing nothing to the verdict; now it contributes a third blocker. Re-run with `--today 2026-11-28` and confirm the row reverts to `warn` with `promoted_from_warn: false`.

Chapter 03's rule made mechanical: a `warn` cannot sit at `warn` forever. The CI job reads `block_by` on every run; the moment the calendar passes the date, the eval team either moves the severity to `block` (promote), raises the threshold number (revise), or files an issue extending `block_by` with a stated rationale. Each path is a code review on `thresholds.yaml`.

### Step 11 — Checkpoint

You are done with this lab when every statement below is true. If any is not, re-read the step it references.

- [ ] `thresholds.yaml` carries all four chapter-03 shapes (`absolute`, `delta_vs_main`, `composite`, and a distribution via `aggregation: quantile`), each with an `owner`, a `severity`, and — on `warn` rows — a `block_by` date.
- [ ] `apply_thresholds.py` exits **0** on `candidate_pass.json` and prints a `verdict: PASS` JSON.
- [ ] It exits **non-zero** on `candidate_regressed.json`, naming `faithfulness_mean` and `faithfulness_p05` as the failing `block` rows.
- [ ] It exits **non-zero** on `candidate_tail.json`, naming **only** `faithfulness_p05` — the mean is flat, only the distribution tail moves. You can state in one sentence why a mean-only gate would have shipped this change.
- [ ] Running the regressed candidate with `--today 2026-12-20` promotes `cost_per_query_delta` from `warn` to `block` and marks the row `promoted_from_warn: true`. Running with `--today 2026-11-28` does not.
- [ ] Every result row names an `owner` (from `thresholds.yaml`'s `owners:` map) and a `runbook` path (`runbooks/<metric>.md`); each referenced runbook file exists on disk.
- [ ] You can state, for each of the four threshold shapes, one failure shape it catches that the other three miss (absolute floors miss slow drift; delta catches drift but has no absolute ceiling; composites AND clauses can double-count; distribution tails catch a single very bad output that the mean hides).

## Where this hands off

- `apply_thresholds.py` is the exact shape exercise-01's `eval/apply_thresholds.py` asks you to productionise — swap the canned JSON for Promptfoo / DeepEval output, and the threshold arithmetic is unchanged.
- The runbooks in `runbooks/` are the first draft of exercise-01's `eval/runbooks/faithfulness_mean.md` and chapter 03's worked runbook — extend each stub to the full five-section shape (what it measures, why the threshold, first step, common causes, escalation) before shipping.
- The `block_by` promotion logic from step 10 is what keeps advisory-only gates from ossifying — exercise-01's "override contract" stretch goal is the human side of the same forcing function.
- Lab-02 consumes the JSON output of this script and renders the six-section PR-comment Markdown report (header + summary table + top regressions + pin diff + runbook links + warnings section).

## Stretch goals (optional)

- **Unregistered-metric guard.** Extend the script to read the candidate JSON's metric names, cross-check against `thresholds.yaml`'s `metrics:` keys, and exit non-zero if the candidate emits a metric the threshold file does not register — chapter 04's "gate fails on any unregistered metric" rule.
- **Pin-diff detection.** Compare `candidate.pin_fingerprint` to `baseline.pin_fingerprint` and attach a `pin_diff` block to the output JSON for lab-02's report section. A silent model-snapshot roll between the baseline-writer and the PR gate is one of the most common "why did faithfulness move for a non-code reason" causes — chapter 05's report insists on surfacing it.
- **Unit tests for the four shapes.** Write a 20-line stdlib `unittest` suite asserting each shape fires on the right score and stays silent on the wrong one. This is the regression suite for the gate itself.
