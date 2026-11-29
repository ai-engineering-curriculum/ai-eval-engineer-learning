# lab-03: Drive the Three-Stage Deploy Gate and a Rehearsed Rollback With Canned Traces

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 06 of this module.

## Objective

Internalise chapter 06's three deploy-gate stages — **offline pass on the built artefact**, **canary (shadow + live-slice)**, and **progressive rollout** — by building three small gate scripts against a canned trace file. The scripts implement the chapter 06 interface: each exits 0 on pass and non-zero on blocker, each writes the same `schema.json`-shaped JSON result the platform team's deploy pipeline consumes, and each reads the chapter-03 threshold file from lab-01 for the pass/fail decision.

You then **force an artificial regression** on the canary cohort, watch the canary gate fire with the correct `verdict`, pick the right one of chapter 06's three rollback shapes from the runbook, and execute a stub `rollback.sh` idempotently. At the end you can read any JSON verdict and name the stage, the metric, the top offending trace ids, the rollback shape, and the runbook link without opening the chapter.

This lab deliberately does *not* duplicate the module's exercises:

- Exercise-05 wires real `offline.sh` / `canary.sh` / `rollout-stage.sh` against the real mod-102 trace backend, a real deploy pipeline (Argo / Spinnaker / LaunchDarkly), and a real `deploy-interface.md` for the platform team.
- Exercise-05 also runs a rollback rehearsal against real production-shaped traffic.

This lab gives you a canned JSONL trace file (fake cohort tags, fake per-trace faithfulness, fake refusal flags), asks you to write only the **gate decision scripts** and the **rollback-shape decision tree**, and lets you rehearse a rollback by editing a flag file on disk — no deploy pipeline, no feature flag service, no model API keys.

## Prerequisites

- Chapter 06 read.
- Labs 01 and 02 completed. The `thresholds.yaml` and `runbooks/` from lab-01, and the `apply_thresholds.py` + `render_report.py` from lab-02, are the substrate.
- Python 3.10+ on `$PATH`. Stdlib only plus `pyyaml`.
- A working directory you can write files into. **No internet, no model API keys.**

## Layout you will build

```
mod-106-lab-03/
  (carried from lab-01 / lab-02)
  thresholds.yaml
  runbooks/
    faithfulness_mean.md
    faithfulness_p05.md
    cost_per_query_delta.md
    refusal_rate.md
    deploy-gate.md             # NEW — the chapter-06 on-call runbook
  apply_thresholds.py
  render_report.py

  (new in this lab)
  traces/
    canary-release-r42.jsonl   # canned "trace backend" for the canary slice
    canary-regressed-r43.jsonl # synthetic regression cohort
  schema.json                  # the platform-team-facing JSON contract
  deploy-gates/
    offline.sh                 # stage 1 — the built-artefact gate
    canary.sh                  # stage 2 — the canary-cohort gate
    rollout_stage.sh           # stage 3 — the per-stage rollout gate
    rollback.sh                # the rehearsed rollback command
  release-state/               # a stub "platform team" state dir
    current_release_id         # file the rollback flips
    image_pin                  # file the rollback restores
```

---

## Steps

### Step 1 — Carry over labs 01/02 and create the lab tree

```bash
mkdir -p mod-106-lab-03/traces mod-106-lab-03/deploy-gates mod-106-lab-03/release-state mod-106-lab-03/out
cd mod-106-lab-03
# Copy thresholds.yaml, runbooks/, apply_thresholds.py, render_report.py from lab-02.
```

Verify:

```bash
ls
```

**Expected:** at minimum `thresholds.yaml`, `runbooks/`, `apply_thresholds.py`, `render_report.py`, `traces/`, `deploy-gates/`, `release-state/`, `out/`.

### Step 2 — Author the canary trace file (`canary-release-r42.jsonl`)

Chapter 06's canary stage reads the trace backend for the canary cohort. We stub the backend as JSONL — one line per trace, with the mod-102 attributes needed for aggregation:

- `trace_id`
- `release_id` — which deploy the trace belongs to (mod-102 + chapter 06's `app.release_id` attribute).
- `cohort` — `baseline` or `canary` (chapter 06's `app.cohort` attribute).
- `timestamp_ms` — unix millis, used for the `WINDOW_MIN` filter.
- `faithfulness` — judge score (from the mod-107 online judge; stubbed here).
- `refused` — did the surface refuse?
- `cost_usd`, `latency_ms`.
- `pin_fingerprint` — the four pins from chapter 02.

Create `traces/canary-release-r42.jsonl` with 100 baseline traces + 100 canary traces, both scoring in the same distribution (healthy canary):

```bash
python3 - <<'PY'
import json, random
random.seed(42)

now_ms = 1_764_000_000_000     # pinned timestamp — chapter-06 reproducibility rule
pin = {
    "model": "gpt-4o-2024-11-20",
    "system_fingerprint": "fp_a1b2c3d4e5",
    "retrieval_index_hash": "sha256:d34db33f",
    "judge_model": "gpt-4o-2024-11-20",
}

def row(i, cohort, release_id):
    # Both cohorts drawn from the same distribution — healthy canary.
    faith = round(min(1.0, max(0.0, random.gauss(0.83, 0.07))), 3)
    refused = faith < 0.60 and random.random() < 0.4   # refusal when uncertain
    return {
        "trace_id": f"t-{cohort}-{i:04d}",
        "release_id": release_id,
        "cohort": cohort,
        "timestamp_ms": now_ms - random.randint(0, 25 * 60 * 1000),  # last 25 min
        "faithfulness": faith,
        "refused": refused,
        "cost_usd": round(0.0015 + random.gauss(0.0, 0.0002), 5),
        "latency_ms": int(2000 + random.gauss(0, 400)),
        "pin_fingerprint": pin,
    }

with open("traces/canary-release-r42.jsonl", "w") as f:
    for i in range(100):
        f.write(json.dumps(row(i, "baseline", "r41")) + "\n")
    for i in range(100):
        f.write(json.dumps(row(i, "canary", "r42")) + "\n")
print("wrote traces/canary-release-r42.jsonl")
PY
```

**Expected:** `wrote traces/canary-release-r42.jsonl`. Confirm with `wc -l` → 200 lines.

### Step 3 — Author the regressed canary trace file

A regression cohort: the new candidate under-emphasises the "cite the source documents" instruction, so faithfulness drops on a quarter of the canary traces, the refusal rate climbs, and p05 falls below 0.60.

```bash
python3 - <<'PY'
import json, random
random.seed(43)

now_ms = 1_764_000_000_000
pin = {
    "model": "gpt-4o-2024-11-20",
    "system_fingerprint": "fp_a1b2c3d4e5",
    "retrieval_index_hash": "sha256:d34db33f",
    "judge_model": "gpt-4o-2024-11-20",
}

def row(i, cohort, release_id):
    if cohort == "baseline":
        faith = round(min(1.0, max(0.0, random.gauss(0.83, 0.07))), 3)
    else:
        # ~30% of canary traces take a large faithfulness hit; p05 crashes.
        if random.random() < 0.3:
            faith = round(min(1.0, max(0.0, random.gauss(0.35, 0.10))), 3)
        else:
            faith = round(min(1.0, max(0.0, random.gauss(0.82, 0.07))), 3)
    refused = faith < 0.60 and random.random() < 0.6
    return {
        "trace_id": f"t-{cohort}-{i:04d}",
        "release_id": release_id,
        "cohort": cohort,
        "timestamp_ms": now_ms - random.randint(0, 25 * 60 * 1000),
        "faithfulness": faith,
        "refused": refused,
        "cost_usd": round(0.0017 + random.gauss(0.0, 0.0002), 5),
        "latency_ms": int(2200 + random.gauss(0, 500)),
        "pin_fingerprint": pin,
    }

with open("traces/canary-regressed-r43.jsonl", "w") as f:
    for i in range(100):
        f.write(json.dumps(row(i, "baseline", "r41")) + "\n")
    for i in range(100):
        f.write(json.dumps(row(i, "canary", "r43")) + "\n")
print("wrote traces/canary-regressed-r43.jsonl")
PY
```

### Step 4 — Define the `schema.json` the platform team consumes

Chapter 06's rule: the interface the eval program hands the platform team is **a JSON result schema** that the deploy pipeline reads. Exit code gates promotion; the body supplies the context.

Create `schema.json` (JSON Schema draft-07):

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DeployGateResult",
  "type": "object",
  "required": ["verdict", "stage", "release_id", "pin_fingerprint", "metrics", "failures", "runbook_urls", "timestamp_ms", "gate_config_version"],
  "properties": {
    "verdict": {"enum": ["pass", "fail", "warn"]},
    "stage": {"enum": ["offline", "canary", "rollout"]},
    "release_id": {"type": "string"},
    "cohort_size": {"type": "integer"},
    "window_min": {"type": "integer"},
    "pin_fingerprint": {"type": "object"},
    "pin_diff": {"type": "object"},
    "metrics": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "value", "baseline", "delta", "threshold", "severity", "pass"],
        "properties": {
          "name": {"type": "string"},
          "value": {"type": ["number", "null"]},
          "baseline": {"type": ["number", "null"]},
          "delta": {"type": ["number", "null"]},
          "threshold": {"type": "string"},
          "severity": {"enum": ["block", "warn"]},
          "pass": {"type": "boolean"}
        }
      }
    },
    "failures": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["metric", "top_trace_ids"],
        "properties": {
          "metric": {"type": "string"},
          "top_trace_ids": {"type": "array", "items": {"type": "string"}}
        }
      }
    },
    "runbook_urls": {"type": "array", "items": {"type": "string"}},
    "timestamp_ms": {"type": "integer"},
    "gate_config_version": {"type": "integer"}
  }
}
```

The schema is the chapter-06 interface. The platform team's deploy pipeline reads `verdict` for the rollback decision and surfaces `metrics`, `failures`, `pin_diff`, and `runbook_urls` on the deploy status page.

### Step 5 — Write the canary gate (`canary.sh`)

A ~70-line stdlib Python script wrapped in a tiny shell entry point. The shell script is what the deploy pipeline invokes; the Python does the work.

Create `deploy-gates/canary.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${RELEASE_ID:?RELEASE_ID required}"
: "${TRACE_FILE:?TRACE_FILE required}"
: "${WINDOW_MIN:=30}"
: "${NOW_MS:=1764000000000}"   # pinned clock for reproducibility — chapter 06 note
: "${OUT_JSON:=out/canary-gate.json}"

mkdir -p "$(dirname "$OUT_JSON")"

python3 deploy-gates/_canary.py \
  --release-id "$RELEASE_ID" \
  --trace-file "$TRACE_FILE" \
  --window-min "$WINDOW_MIN" \
  --now-ms "$NOW_MS" \
  --thresholds thresholds.yaml \
  --out "$OUT_JSON"
```

Create the Python it calls — `deploy-gates/_canary.py`:

```python
# deploy-gates/_canary.py
"""Chapter-06 canary gate.

Reads a trace file (JSONL stubbing the mod-102 backend), restricts to the
`canary` cohort in the last WINDOW_MIN minutes, aggregates the chapter-03
metrics, applies thresholds, and writes schema.json-shaped JSON.

Chapter 06 rule: a p05 on 20 requests is noise. If the cohort size is
below MIN_TRACES, emit `verdict: warn` (insufficient signal) rather than
pretending to have a verdict. Deploy pipeline reads verdict for promotion.
"""

from __future__ import annotations

import argparse
import json
import statistics
import sys
from collections import defaultdict
from pathlib import Path

import yaml

MIN_TRACES = 100   # chapter 06: "cohort has >= 100 traces before a verdict"


def _load_traces(path: Path, cohort: str, now_ms: int, window_min: int) -> list[dict]:
    start = now_ms - window_min * 60 * 1000
    out = []
    for line in path.read_text().splitlines():
        if not line.strip():
            continue
        t = json.loads(line)
        if t["cohort"] != cohort:
            continue
        if not (start <= t["timestamp_ms"] <= now_ms):
            continue
        out.append(t)
    return out


def _aggregate(traces: list[dict]) -> dict:
    faith = [t["faithfulness"] for t in traces]
    sorted_faith = sorted(faith)
    p05_idx = max(0, int(round(0.05 * (len(sorted_faith) - 1))))
    return {
        "faithfulness_mean": statistics.fmean(faith) if faith else None,
        "faithfulness_p05": sorted_faith[p05_idx] if sorted_faith else None,
        "cost_per_query_mean": statistics.fmean(t["cost_usd"] for t in traces) if traces else None,
        "refusal_rate": sum(1 for t in traces if t["refused"]) / len(traces) if traces else None,
    }


def _check_metrics(canary_agg: dict, baseline_agg: dict, cfg: dict) -> tuple[bool, list[dict], list[dict]]:
    verdict_blocked = False
    rows = []
    failures_by_metric: dict[str, list[str]] = defaultdict(list)

    for metric, spec in cfg["metrics"].items():
        # Map metric name to aggregation key.
        agg_key = {
            "faithfulness_mean": "faithfulness_mean",
            "faithfulness_p05": "faithfulness_p05",
            "cost_per_query_delta": "cost_per_query_mean",
            "refusal_rate": "refusal_rate",
        }.get(metric)
        if agg_key is None:
            continue
        v = canary_agg[agg_key]
        b = baseline_agg[agg_key]
        delta = (v - b) if (v is not None and b is not None) else None

        # Collect threshold descriptions (one per clause) — use the strictest severity.
        thresholds = spec["thresholds"]
        for shape, t in thresholds.items():
            severity = t["severity"]
            passed = True
            desc = ""
            if shape == "absolute":
                if "min" in t and v is not None and v < t["min"]:
                    passed = False; desc = f"abs {v:.3f} < {t['min']}"
                elif "max" in t and v is not None and v > t["max"]:
                    passed = False; desc = f"abs {v:.3f} > {t['max']}"
                else:
                    desc = f"abs {v:.3f} within {t}"
            elif shape == "delta_vs_main":
                if delta is not None and "min" in t and delta < t["min"]:
                    passed = False; desc = f"delta {delta:+.3f} < {t['min']}"
                else:
                    desc = f"delta {(delta or 0):+.3f} within bounds"
            elif shape == "mean_delta_ratio":
                ratio = (v - b) / b if (v is not None and b) else 0.0
                if "max" in t and ratio > t["max"]:
                    passed = False; desc = f"ratio {ratio:+.3%} > {t['max']:.1%}"
                else:
                    desc = f"ratio {ratio:+.3%} within bounds"
            elif shape == "composite":
                # Simplified: both clauses must pass.
                desc_parts = []
                for c in t["clauses"]:
                    if c["kind"] == "delta_vs_main":
                        if delta is not None and "max" in c and delta > c["max"]:
                            passed = False
                            desc_parts.append(f"delta {delta:+.3f} > max {c['max']}")
                        else:
                            desc_parts.append(f"delta {(delta or 0):+.3f} ok")
                    elif c["kind"] == "absolute":
                        if v is not None and "max" in c and v > c["max"]:
                            passed = False
                            desc_parts.append(f"abs {v:.3f} > max {c['max']}")
                        else:
                            desc_parts.append(f"abs {(v or 0):.3f} ok")
                desc = "; ".join(desc_parts)
            rows.append({
                "name": f"{metric}/{shape}",
                "value": v,
                "baseline": b,
                "delta": delta,
                "threshold": desc,
                "severity": severity,
                "pass": passed,
            })
            if not passed and severity == "block":
                verdict_blocked = True
                failures_by_metric[metric]  # ensure key exists

    failures = [{"metric": m, "top_trace_ids": []} for m in failures_by_metric]
    return verdict_blocked, rows, failures


def _top_trace_ids(traces: list[dict], metric: str, k: int = 5) -> list[str]:
    if metric.startswith("faithfulness"):
        return [t["trace_id"] for t in sorted(traces, key=lambda t: t["faithfulness"])[:k]]
    if metric == "refusal_rate":
        return [t["trace_id"] for t in traces if t["refused"]][:k]
    if metric == "cost_per_query_delta":
        return [t["trace_id"] for t in sorted(traces, key=lambda t: -t["cost_usd"])[:k]]
    return []


def _pin_diff(traces: list[dict], baseline: list[dict]) -> dict:
    # In a real backend we would compare against a persisted baseline fingerprint.
    # Here we compare the canary cohort's majority fingerprint to the baseline cohort's.
    def majority(coh):
        tally: dict = {}
        for t in coh:
            key = json.dumps(t["pin_fingerprint"], sort_keys=True)
            tally[key] = tally.get(key, 0) + 1
        return json.loads(max(tally, key=tally.get)) if tally else {}
    c, b = majority(traces), majority(baseline)
    return {k: {"baseline": b.get(k), "candidate": c.get(k)} for k in set(c) | set(b) if c.get(k) != b.get(k)}


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--release-id", required=True)
    ap.add_argument("--trace-file", required=True)
    ap.add_argument("--window-min", type=int, default=30)
    ap.add_argument("--now-ms", type=int, required=True)
    ap.add_argument("--thresholds", required=True)
    ap.add_argument("--out", required=True)
    args = ap.parse_args()

    cfg = yaml.safe_load(Path(args.thresholds).read_text())
    canary = _load_traces(Path(args.trace_file), "canary", args.now_ms, args.window_min)
    baseline = _load_traces(Path(args.trace_file), "baseline", args.now_ms, args.window_min)

    # Chapter 06: insufficient-signal → warn, not fail.
    if len(canary) < MIN_TRACES:
        result = {
            "verdict": "warn",
            "stage": "canary",
            "release_id": args.release_id,
            "cohort_size": len(canary),
            "window_min": args.window_min,
            "pin_fingerprint": {},
            "pin_diff": {},
            "metrics": [],
            "failures": [{"metric": "insufficient_signal", "top_trace_ids": []}],
            "runbook_urls": ["runbooks/deploy-gate.md"],
            "timestamp_ms": args.now_ms,
            "gate_config_version": cfg["version"],
        }
        Path(args.out).write_text(json.dumps(result, indent=2))
        print(json.dumps(result, indent=2))
        return 0   # warn is not a block

    canary_agg = _aggregate(canary)
    baseline_agg = _aggregate(baseline)
    blocked, rows, failures = _check_metrics(canary_agg, baseline_agg, cfg)

    for f in failures:
        f["top_trace_ids"] = _top_trace_ids(canary, f["metric"], k=5)

    pin_fp = canary[0]["pin_fingerprint"]
    pin_diff = _pin_diff(canary, baseline)

    result = {
        "verdict": "fail" if blocked else "pass",
        "stage": "canary",
        "release_id": args.release_id,
        "cohort_size": len(canary),
        "window_min": args.window_min,
        "pin_fingerprint": pin_fp,
        "pin_diff": pin_diff,
        "metrics": rows,
        "failures": failures,
        "runbook_urls": ["runbooks/deploy-gate.md"] + [f"runbooks/{f['metric']}.md" for f in failures],
        "timestamp_ms": args.now_ms,
        "gate_config_version": cfg["version"],
    }
    Path(args.out).write_text(json.dumps(result, indent=2))
    print(json.dumps(result, indent=2))
    return 0 if not blocked else 1


if __name__ == "__main__":
    sys.exit(main())
```

Make the shell script executable:

```bash
chmod +x deploy-gates/canary.sh
```

Four chapter-06 properties encoded above:

- **Env-driven inputs, no coupling to the deploy pipeline.** `RELEASE_ID`, `TRACE_FILE`, `WINDOW_MIN`, `NOW_MS`, `OUT_JSON`. Any pipeline shape (Argo, Spinnaker, a bash script) can call this.
- **Exit code is the contract.** 0 = pass, 1 = fail, 0-on-warn (insufficient signal does not block — chapter 06's rule).
- **`schema.json`-shaped JSON on every run**, including on warn. The platform team's status page always has something to show.
- **`top_trace_ids` per failing metric.** The runbook's "first step" (chapter 03's rule) is to open the top trace in the backend — this list is where the runbook sends the on-call.

### Step 6 — Run the canary gate on the healthy cohort

```bash
export RELEASE_ID=r42
export TRACE_FILE=traces/canary-release-r42.jsonl
export NOW_MS=1764000000000
export OUT_JSON=out/canary-r42.json
./deploy-gates/canary.sh
```

**Expected:** `"verdict": "pass"`, exit code **0**, `metrics[]` with every row `pass: true`, `failures: []`, `cohort_size: 100`, `pin_diff: {}`. The deploy pipeline reads the exit code and **promotes** to the next rollout stage.

### Step 7 — Run the canary gate on the regressed cohort

```bash
export RELEASE_ID=r43
export TRACE_FILE=traces/canary-regressed-r43.jsonl
export NOW_MS=1764000000000
export OUT_JSON=out/canary-r43.json
./deploy-gates/canary.sh || echo "exit code: $?"
```

**Expected:** `"verdict": "fail"`, exit code **1**. `failures[]` lists at least `faithfulness_mean` and `faithfulness_p05` (and possibly `refusal_rate` composite) with `top_trace_ids[]` naming five low-faithfulness trace ids from the `t-canary-*` series. `runbook_urls` points at `runbooks/deploy-gate.md` plus one per failing metric. The deploy pipeline reads exit code **1** and **halts / rolls back**.

### Step 8 — Test the insufficient-signal → warn path

Chapter 06: *"A p05 on 20 requests is noise. Set `WINDOW_MIN` such that the cohort has ≥ 100 traces before the gate emits a verdict; return `warn` (not `fail`) if the traffic is insufficient."*

Rerun with a 3-minute window — too short to collect 100 traces:

```bash
export RELEASE_ID=r43
export TRACE_FILE=traces/canary-regressed-r43.jsonl
export WINDOW_MIN=3
export NOW_MS=1764000000000
export OUT_JSON=out/canary-r43-short.json
./deploy-gates/canary.sh
unset WINDOW_MIN
```

**Expected:** `"verdict": "warn"`, exit code **0**, `cohort_size` below 100, `failures: [{"metric": "insufficient_signal", "top_trace_ids": []}]`. The deploy pipeline treats this as "wait longer and re-run"; it is explicitly **not** a merge-blocking failure. This is the chapter-06 rule that an under-sampled gate must not auto-rollback a healthy change on noise.

### Step 9 — Author the deploy-gate on-call runbook

Chapter 06's rule: "every gate has a runbook; the runbook is executable cold by an on-call who did not write the code." For the lab the runbook is short; in exercise-05 it is the full chapter-03 five-section shape plus the deploy-pipeline specifics.

Create `runbooks/deploy-gate.md`:

```markdown
# Runbook: deploy-gate (canary and rollout stages)

Metric owner: eval-team (@eval-oncall) + platform (@platform-oncall)
Fires: non-zero exit from `deploy-gates/canary.sh` or `deploy-gates/rollout_stage.sh`

## First step
1. Read `out/canary-<release>.json`. The `verdict` and `failures[].metric` name the shape of the regression.
2. For each failing metric, pull the first `top_trace_ids[0]` from the trace backend (here: `grep` the JSONL):

   ```bash
   grep '"trace_id": "t-canary-0003"' traces/*.jsonl | jq
   ```

3. If `pin_diff` is non-empty, a pin moved between the baseline cohort and the canary cohort — *the regression may not be your code*. Chapter 02 rule: log the fingerprint diff first.

## Picking the rollback shape (chapter 06)

- The change was a **prompt / chain / tool-schema edit** (no model pin change, no index rebuild) → **code-only rollback**: revert the merge commit and redeploy the previous image. Run `./deploy-gates/rollback.sh --shape code-only --release-id <id>`.
- The change was a **model snapshot pin bump** (new `-YYYY-MM-DD` suffix) → **model-version rollback**: flip the pin to the previous snapshot and redeploy. Prerequisite: the platform team holds the previous snapshot's pin as an artefact. Run `./deploy-gates/rollback.sh --shape model-version --release-id <id>`.
- The change was an **index rebuild** (new chunker, embedder, or ANN config) → **retrieval-index rollback**: point the index pointer at the previous build. Prerequisite: the previous build still exists (retention policy: keep the last 3). Run `./deploy-gates/rollback.sh --shape retrieval-index --release-id <id>`.

If `pin_diff` surfaces a vendor-side snapshot roll that *no PR caused*, do **not** rollback the code — the regression is not yours. File with the platform team to pin the previous snapshot while the eval team re-calibrates.

## Escalation
Unresolved in 60 min: page `@eval-oncall` via PagerDuty rotation `EVAL-1`. Platform contact for an emergency pin or flag flip: `@platform-oncall` rotation `PLAT-2`.
```

### Step 10 — Write `rollback.sh` and the state files

Chapter 06's rule: the rollback command is **idempotent** and **rehearsed** — safe to re-run, and tested at least once outside of prod. The platform team runs this one command.

Create `release-state/current_release_id`:

```
r43
```

Create `release-state/image_pin` (the previous image pin):

```
registry.example.com/myapp:r42
```

Create `deploy-gates/rollback.sh`:

```bash
#!/usr/bin/env bash
# Chapter-06 rollback contract. Idempotent — safe to re-run.
# Covers all three rollback shapes; the runbook decides which one.

set -euo pipefail

SHAPE=""
RELEASE_ID=""
while [[ $# -gt 0 ]]; do
  case "$1" in
    --shape) SHAPE="$2"; shift 2;;
    --release-id) RELEASE_ID="$2"; shift 2;;
    *) echo "unknown arg: $1" >&2; exit 64;;
  esac
done

: "${SHAPE:?--shape required (code-only | model-version | retrieval-index)}"
: "${RELEASE_ID:?--release-id required}"

STATE_DIR="${STATE_DIR:-release-state}"
LOG="${STATE_DIR}/rollback.log"
mkdir -p "$STATE_DIR"

PREVIOUS_IMAGE="$(cat "$STATE_DIR/image_pin")"
CURRENT="$(cat "$STATE_DIR/current_release_id")"

if [[ "$CURRENT" != "$RELEASE_ID" ]]; then
  echo "[$(date +%s)] no-op: current_release_id is $CURRENT, requested rollback for $RELEASE_ID" | tee -a "$LOG"
  exit 0   # idempotent: do not double-roll-back
fi

case "$SHAPE" in
  code-only)
    echo "[$(date +%s)] CODE-ONLY: pinning image to $PREVIOUS_IMAGE, release becomes previous" | tee -a "$LOG"
    # In prod this is kubectl set image / argo rollouts undo / etc.
    echo "$PREVIOUS_IMAGE" > "$STATE_DIR/image_pin"
    echo "r42" > "$STATE_DIR/current_release_id"
    ;;
  model-version)
    echo "[$(date +%s)] MODEL-VERSION: restoring model snapshot pin from previous release" | tee -a "$LOG"
    # In prod: edit the prompt/chain config's `model:` field and redeploy.
    echo "r42" > "$STATE_DIR/current_release_id"
    ;;
  retrieval-index)
    echo "[$(date +%s)] RETRIEVAL-INDEX: pointing index alias at previous build" | tee -a "$LOG"
    # In prod: flip the index alias at the vector-DB side.
    echo "r42" > "$STATE_DIR/current_release_id"
    ;;
  *)
    echo "unknown shape: $SHAPE (expected one of: code-only, model-version, retrieval-index)" >&2
    exit 64
    ;;
esac

echo "[$(date +%s)] rollback complete; current_release_id=$(cat $STATE_DIR/current_release_id)" | tee -a "$LOG"
```

Make it executable:

```bash
chmod +x deploy-gates/rollback.sh
```

### Step 11 — Rehearse the rollback end-to-end

Chapter 06's rule: "a rollback path that is only tested in prod is a rollback path that will not work in prod." The rehearsal is not a stretch goal — it is a required part of the deploy-gate work.

Run the canary gate on the regressed release — verdict fails:

```bash
export RELEASE_ID=r43
export TRACE_FILE=traces/canary-regressed-r43.jsonl
export WINDOW_MIN=30
export NOW_MS=1764000000000
export OUT_JSON=out/canary-r43.json
./deploy-gates/canary.sh || true

cat release-state/current_release_id
```

**Expected:** `r43` — the release is still in flight.

Now the on-call reads `out/canary-r43.json`, reads the runbook, identifies the change shape (prompt tweak → code-only rollback), and executes:

```bash
./deploy-gates/rollback.sh --shape code-only --release-id r43

cat release-state/current_release_id
cat release-state/rollback.log
```

**Expected:** `current_release_id` is now `r42`; the rollback log line records the action with a timestamp and "CODE-ONLY".

Now exercise idempotence:

```bash
./deploy-gates/rollback.sh --shape code-only --release-id r43
```

**Expected:** `no-op: current_release_id is r42, requested rollback for r43` and exit code 0. The script does not double-roll-back; running it twice is safe. Chapter 06: "the rollback must be idempotent."

Re-run the canary gate — this time against the healthy `r42` cohort to simulate the post-rollback state:

```bash
export RELEASE_ID=r42
export TRACE_FILE=traces/canary-release-r42.jsonl
export OUT_JSON=out/canary-post-rollback.json
./deploy-gates/canary.sh
```

**Expected:** verdict `pass`, exit code 0 — the cohort recovered. In exercise-05, you confirm the trace backend's per-metric aggregates return to baseline within the next window; here, the healthy trace file already represents that recovery.

### Step 12 — Write the offline gate (`offline.sh`) in one screen

Chapter 06's offline stage runs the *full* replay set against the built artefact. For the lab, we stub this: the "artefact" is a release id, and the "replay set" is the fixture score JSON from lab-02. The gate is a four-line wrapper around lab-02's existing `apply_thresholds.py`.

Create `deploy-gates/offline.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${ARTEFACT_REF:?ARTEFACT_REF required (release id / image tag)}"
: "${SCORES_JSON:?SCORES_JSON required (path to replay-set raw scores)}"
: "${BASELINE_JSON:?BASELINE_JSON required (path to main baseline)}"
: "${THRESHOLDS:=thresholds.yaml}"
: "${OUT_JSON:=out/offline-${ARTEFACT_REF}.json}"

mkdir -p "$(dirname "$OUT_JSON")"

if ! python3 apply_thresholds.py \
    --scores "$SCORES_JSON" \
    --baseline "$BASELINE_JSON" \
    --thresholds "$THRESHOLDS" \
    > "$OUT_JSON"; then
  echo "offline gate FAIL for $ARTEFACT_REF — see $OUT_JSON" >&2
  exit 1
fi

echo "offline gate PASS for $ARTEFACT_REF — see $OUT_JSON"
```

```bash
chmod +x deploy-gates/offline.sh
```

Run it against the lab-02 regressed candidate:

```bash
export ARTEFACT_REF=r43
export SCORES_JSON=scores/candidate_regressed.json
export BASELINE_JSON=scores/main.json
./deploy-gates/offline.sh || echo "exit code: $?"
```

**Expected:** exit code **1**, error message names the offline-gate failure. The chapter-06 rule: a regression that passed the PR gate but fails the offline-artefact gate is caught here — most often because a build-time dependency drifted or the vendor silently rolled `system_fingerprint` between PR merge and artefact build.

### Step 13 — Progressive rollout stage (sketch, optional for lab)

`rollout_stage.sh` is the same shape as `canary.sh` with one difference: it reads `STAGE_PERCENT` and only scores traces whose `release_id` matches the current stage. If you build it, start from a `cp deploy-gates/canary.sh deploy-gates/rollout_stage.sh` and change the cohort filter from `cohort == "canary"` to a `release_id == <current_release>` check — the per-stage cohort is a time-slice of the same release, not a separate cohort id.

For the lab's main checkpoint, lab 03 demonstrates the canary stage; exercise-05 extends to the per-stage gate.

### Step 14 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `deploy-gates/canary.sh` runs to completion on both trace files, emits `schema.json`-shaped JSON, and returns exit code 0 on the healthy cohort and 1 on the regressed cohort.
- [ ] On the regressed cohort, the output JSON names `faithfulness_mean` and `faithfulness_p05` as failing block metrics and lists five `top_trace_ids` per failure — all drawn from the canary cohort, none from baseline.
- [ ] With `WINDOW_MIN=3`, the gate returns `verdict: warn` (not fail) and exit code 0 — chapter 06's insufficient-signal rule.
- [ ] `deploy-gates/rollback.sh` is idempotent: running `--shape code-only --release-id r43` twice flips the state file exactly once; the second call logs a no-op.
- [ ] `runbooks/deploy-gate.md` names the three chapter-06 rollback shapes and prescribes a specific decision rule for picking between them — not "investigate", but "if X then code-only, if Y then model-version, if Z then retrieval-index".
- [ ] `deploy-gates/offline.sh` chains `apply_thresholds.py` and exits non-zero on a regressed replay set, naming the artefact ref in the error.
- [ ] You can state, in one sentence per stage, what each of the chapter-06 three stages catches that the prior stage missed (offline catches build-time drift the PR gate did not see; canary catches real-distribution regressions the replay set did not represent; rollout stages catch per-cohort regressions as the exposure expands).
- [ ] You can state, in one sentence per rollback shape, the prerequisite chapter 06 insists on for that shape to be viable (code-only: previous image still deployable; model-version: previous snapshot pin held by platform; retrieval-index: previous build still retained).

## Where this hands off

- `deploy-gates/canary.sh` is the exact shape exercise-05's `eval/deploy-gates/canary.sh` asks you to productionise — swap the canned JSONL for a real trace-backend query (Phoenix / Langfuse / Weave / Braintrust API), swap the stub judge for the mod-107 online judge, and the gate logic is unchanged.
- `schema.json` is the chapter-06 JSON interface the platform team's deploy pipeline reads — exercise-05's `eval/deploy-gates/schema.json` has the same shape; the acceptance criterion there is schema-validated.
- `deploy-gates/rollback.sh` is the rehearsed, idempotent command exercise-05 requires. The lab's state-file surrogate is a stub; in exercise-05 the same command edits the real image pin, the real flag state, or the real index alias.
- `runbooks/deploy-gate.md` is the deploy-side on-call runbook exercise-05 asks for, with the three rollback shapes made mechanical.

## Stretch goals (optional)

- **Shadow eval vs live-slice eval distinction.** Author a second trace file where the canary cohort is marked `shadow: true` — these traces were mirrored but their replies were *not* returned to users. Your gate should still score shadow traces for quality but should **not** assert on their user-visible latency (chapter 06: "shadow eval does not observe user-visible latency"). Document the distinction in `deploy-interface.md`.
- **Auto-rollback wiring.** Add a flag `AUTO_ROLLBACK=1` to `canary.sh` that, on non-zero exit, invokes `rollback.sh` directly with a sensible default shape (chapter 06: "auto-rollback is safer; auto-halt-and-page is more common early"). Log the auto-rollback event with the failing-metric names so the eval-program dashboard can surface the count.
- **Feature-flag canary.** Replace the cohort-tag canary with a flag-on / flag-off cohort: add a `flag_state` field to each trace, filter for `flag_state == "on"` as the canary. The rollback becomes a single flag-flip write (`echo off > release-state/flag_state`) instead of an image pin. Chapter 06 names the trade-off: "flag rollback is faster but the deploy artefact does not roll back — the *next* deploy still contains the change."
- **Schema validator.** Use the `jsonschema` library to validate every gate's output JSON against `schema.json` in a `validate.sh` step. Chapter 06 and exercise-05 both treat invalid JSON as a gate config bug — a schema-lint failure is itself a required check.
- **Cost / latency at canary.** Extend `_canary.py` to assert `cost_per_query_mean` and p95 latency against baseline. Chapter 06: "cost and latency regressions are as ship-blocking as quality regressions."
