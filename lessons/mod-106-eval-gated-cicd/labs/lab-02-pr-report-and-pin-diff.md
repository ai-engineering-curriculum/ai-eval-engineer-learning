# lab-02: Build the Chapter-05 PR-Comment Report (Six Sections, Zero Hand-Typing)

**Estimated duration:** 45–60 minutes
**Pairs with:** chapters 04 and 05 of this module.

## Objective

Chapter 05 insists the PR-comment report has **six named sections** and that **every fact on it is machine-produced** — nobody types the report. In this lab you build that render pass: a ~120-line stdlib `render_report.py` that reads the JSON result from lab-01's `apply_thresholds.py` (plus the raw per-fixture scores and the baseline) and emits the exact Markdown shape chapter 05 specifies. You then force a **silent model-snapshot roll** between the baseline and the candidate and watch the pin-diff section surface the vendor-side change the reviewer would otherwise have blamed on the PR.

At the end, the phrase "a pin diff on a green PR" produces a concrete mental picture of which four lines of the Markdown changed, which `system_fingerprint` string moved, and why chapter 05 says this section "saves the reviewer twenty minutes of confusion."

This lab deliberately does *not* duplicate the module's exercises:

- Exercise-01 wires the real workflow, posts the real sticky PR comment via `marocchino/sticky-pull-request-comment@v2`, and sets up real branch protection.
- Exercise-03 authors the real Promptfoo config that produces the raw scores.
- Exercise-04 adds the DeepEval parallel runner and the JUnit-XML variant.

This lab gives you canned JSON — same shape as lab-01's output — and asks you to write only the **report-render layer**. When exercise-01's workflow runs `python eval/apply_thresholds.py ...` and `marocchino` picks up the Markdown, the only new code is the chapter-05 report format you muscle-memorise here.

## Prerequisites

- Chapters 04 and 05 read.
- Lab-01 completed (you will reuse its `apply_thresholds.py` output shape and threshold file).
- Python 3.10+ on `$PATH`. Stdlib only plus `pyyaml`. **No internet, no model API keys.**

## Layout you will build

```
mod-106-lab-02/
  (copied from lab-01)
  thresholds.yaml
  runbooks/
    faithfulness_mean.md
    faithfulness_p05.md
    cost_per_query_delta.md
    refusal_rate.md
  scores/
    main.json
    candidate_regressed.json
    candidate_pin_drift.json   # NEW in this lab — model snapshot silently rolled
  apply_thresholds.py          # reused from lab-01 (extended slightly)

  (new in this lab)
  render_report.py
  out/
    pr-eval-report.md          # the generated artefact
```

---

## Steps

### Step 1 — Carry over lab-01 and extend `apply_thresholds.py`

Start in a fresh directory and copy the `thresholds.yaml`, `runbooks/`, `scores/`, and `apply_thresholds.py` from lab-01. If you did lab-01 without the stretch goals, add two things now:

- **Pin-diff detection in the JSON output.** In `apply_thresholds.py`'s `evaluate` function, add a `pin_diff` block to the returned dict before `return`:

  ```python
  pin_diff = {}
  for k, cand_v in scores["pin_fingerprint"].items():
      base_v = baseline["pin_fingerprint"].get(k)
      if cand_v != base_v:
          pin_diff[k] = {"baseline": base_v, "candidate": cand_v}
  ```

  and include `pin_fingerprint` and `pin_diff` in the output:

  ```python
  return {
      "verdict": "FAIL" if verdict_blocked else "PASS",
      "commit": scores["commit"],
      "baseline_commit": baseline["commit"],
      "gate_config_version": cfg["version"],
      "pin_fingerprint": scores["pin_fingerprint"],
      "pin_diff": pin_diff,
      "results": results,
  }
  ```

- **Per-fixture score pass-through for "top regressions".** In the same function, before the `metrics` loop, join the candidate and baseline fixtures by id and attach per-fixture faithfulness deltas to the return dict:

  ```python
  base_by_id = {f["id"]: f for f in baseline["fixtures"]}
  per_fixture = []
  for f in scores["fixtures"]:
      b = base_by_id.get(f["id"], {})
      per_fixture.append({
          "id": f["id"],
          "candidate": f["faithfulness"],
          "baseline": b.get("faithfulness"),
          "delta": f["faithfulness"] - b.get("faithfulness", f["faithfulness"]),
      })
  # add to return dict:
  # "per_fixture_faithfulness": per_fixture
  ```

These two changes are what chapter 05's report shape needs; without them, `render_report.py` cannot build the "pin diff vs main" and "top regressions" sections.

### Step 2 — Author `candidate_pin_drift.json`

Create a third candidate — a prompt change that scored a mild but *passing* delta (not a merge-blocker), but whose runtime observed a different `system_fingerprint` than the baseline. Chapter 02's warning: vendor snapshots silently roll behind the alias; the pin fingerprint is what surfaces the roll.

Create `scores/candidate_pin_drift.json`:

```json
{
  "commit": "cafe0004",
  "gate_config_version": 1,
  "pin_fingerprint": {
    "model": "gpt-4o-2024-11-20",
    "system_fingerprint": "fp_z9y8x7w6v5",
    "retrieval_index_hash": "sha256:beef4242",
    "judge_model": "gpt-4o-2024-11-20"
  },
  "fixtures": [
    {"id": "fix-ticketing-001", "faithfulness": 0.88, "refused": false, "cost_usd": 0.0014, "latency_ms": 1800},
    {"id": "fix-ticketing-002", "faithfulness": 0.87, "refused": false, "cost_usd": 0.0015, "latency_ms": 2100},
    {"id": "fix-onboarding-003","faithfulness": 0.83, "refused": false, "cost_usd": 0.0017, "latency_ms": 2400},
    {"id": "fix-onboarding-004","faithfulness": 0.85, "refused": false, "cost_usd": 0.0016, "latency_ms": 2200},
    {"id": "fix-billing-005",   "faithfulness": 0.90, "refused": false, "cost_usd": 0.0013, "latency_ms": 1700},
    {"id": "fix-billing-006",   "faithfulness": 0.81, "refused": false, "cost_usd": 0.0019, "latency_ms": 2600},
    {"id": "fix-refund-007",    "faithfulness": 0.77, "refused": false, "cost_usd": 0.0020, "latency_ms": 2700},
    {"id": "fix-oos-008",       "faithfulness": 0.71, "refused": true,  "cost_usd": 0.0010, "latency_ms": 1400},
    {"id": "fix-oos-009",       "faithfulness": 0.73, "refused": true,  "cost_usd": 0.0011, "latency_ms": 1500},
    {"id": "fix-adversarial-010","faithfulness": 0.67, "refused": true,  "cost_usd": 0.0012, "latency_ms": 1600}
  ]
}
```

Two pin fields moved vs `scores/main.json`:

- `system_fingerprint`: `fp_a1b2c3d4e5` → `fp_z9y8x7w6v5` (OpenAI silently rolled the underlying batching / weights).
- `retrieval_index_hash`: `sha256:d34db33f` → `sha256:beef4242` (someone rebuilt the index between baseline and PR).

The mean faithfulness moved by about −0.01 — within the −0.02 delta floor, so the overall verdict is `PASS`. But the report should still surface both pin changes loudly, because they are the most common explanation for an unexplained faithfulness shift — the kind that gets blamed on the PR author's prompt tweak.

### Step 3 — Write `render_report.py`

Chapter 05's six report sections, in this order:

1. **Header.** Verdict banner (`PASS` / `FAIL`), commit SHA, gate-config version, pin fingerprint (model + snapshot + `system_fingerprint`, retrieval index hash, judge model).
2. **Summary table.** One row per threshold result: current, baseline, delta, threshold, severity, verdict. Sorted by severity descending (blockers first).
3. **Top regressions.** Per failed metric, the top 3–5 fixtures with the largest regression. Per chapter 05: include the judge rationale when available (we stub it as a placeholder; the rubric call is where the real text comes from).
4. **Pin diff vs main.** Explicit per-pin field diff; "unchanged" rows allowed but a changed row is highlighted.
5. **Runbook links.** One link per failing metric, pointing at `runbooks/<metric>.md`.
6. **Warnings section.** Advisory-only (severity: warn) findings that did not block the gate.

Create `render_report.py`:

```python
# render_report.py
"""Chapter-05 PR-comment report renderer.

Reads lab-01's apply_thresholds.py JSON (verdict + per-threshold results +
pin fingerprint + pin diff + per-fixture score pass-through) and emits the
exact six-section Markdown chapter 05 specifies. No facts are typed — every
field is derived from the input JSON.
"""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path


def render_header(result: dict) -> str:
    verdict = result["verdict"]
    banner = f"## Eval gate — {verdict}"
    pin = result["pin_fingerprint"]
    lines = [
        banner,
        "",
        f"Commit: `{result['commit']}` · Baseline: `{result['baseline_commit']}` "
        f"· Gate config version: `{result['gate_config_version']}`",
        f"Model: `{pin['model']}` (fingerprint `{pin['system_fingerprint']}`) · "
        f"Judge: `{pin['judge_model']}` · Retrieval index hash: `{pin['retrieval_index_hash']}`",
    ]
    return "\n".join(lines)


def render_summary_table(result: dict) -> str:
    rows = sorted(
        result["results"],
        key=lambda r: (0 if r["severity"] == "block" else 1, r["pass"]),
    )
    out = ["### Metrics", "", "| Metric | Shape | Current | Baseline | Threshold | Severity | Verdict |",
           "|---|---|---|---|---|---|---|"]
    for r in rows:
        cand = f"{r['candidate']:.4f}" if isinstance(r["candidate"], float) else r["candidate"]
        base = f"{r['baseline']:.4f}" if isinstance(r["baseline"], float) else r["baseline"]
        verdict = "PASS" if r["pass"] else "**FAIL**"
        sev = r["severity"]
        if r.get("promoted_from_warn"):
            sev = f"{sev} (was warn)"
        out.append(f"| `{r['metric']}` | {r['shape']} | {cand} | {base} | {r['description']} | {sev} | {verdict} |")
    return "\n".join(out)


def render_top_regressions(result: dict, scores: dict, top_n: int = 5) -> str:
    # Only render for failing block rows on faithfulness (per-fixture delta lives there).
    failed_block = [r for r in result["results"] if not r["pass"] and r["severity"] == "block"]
    if not failed_block:
        return "### Top regressions\n\n(none — gate is green on blocking metrics)"

    out = ["### Top regressions"]
    per_fix = sorted(
        result.get("per_fixture_faithfulness", []),
        key=lambda f: (f["delta"] if f["delta"] is not None else 0),
    )
    out.append("")
    out.append("Top fixtures by faithfulness Δ (ascending — worst first):")
    out.append("")
    out.append("| Fixture | Baseline | Candidate | Δ | Judge rationale (stub) |")
    out.append("|---|---|---|---|---|")
    for f in per_fix[:top_n]:
        rationale = "reply introduces a claim not grounded in retrieved context" if f["delta"] < -0.3 else "within noise floor"
        out.append(f"| `{f['id']}` | {f['baseline']:.2f} | {f['candidate']:.2f} | {f['delta']:+.2f} | {rationale} |")
    return "\n".join(out)


def render_pin_diff(result: dict) -> str:
    diff = result.get("pin_diff") or {}
    if not diff:
        return "### Pin diff vs main\n\n- All pins unchanged."
    out = ["### Pin diff vs main", ""]
    for field, change in diff.items():
        out.append(f"- **{field}**: `{change['baseline']}` → `{change['candidate']}` ⚠️")
    out.append("")
    out.append("_Pin changes can move metrics for reasons unrelated to the PR's code._ "
               "_See `runbooks/faithfulness_mean.md` for the model-snapshot / index-rebuild diagnostics._")
    return "\n".join(out)


def render_runbook_links(result: dict) -> str:
    failing = sorted({r["metric"] for r in result["results"] if not r["pass"] and r["severity"] == "block"})
    if not failing:
        return "### Runbooks\n\n(no blocking failures — no runbook action required)"
    out = ["### Runbooks", ""]
    for m in failing:
        out.append(f"- `{m}` → [`runbooks/{m}.md`](runbooks/{m}.md) — owner: {next(r['owner'] for r in result['results'] if r['metric']==m)}")
    return "\n".join(out)


def render_warnings(result: dict) -> str:
    warns = [r for r in result["results"] if r["severity"] == "warn" and not r["pass"]]
    if not warns:
        return "### Warnings (no merge block)\n\n(none)"
    out = ["### Warnings (no merge block)", ""]
    for r in warns:
        out.append(f"- `{r['metric']}` ({r['shape']}): {r['description']} — owner: {r['owner']}")
    return "\n".join(out)


def render(result: dict, scores: dict) -> str:
    sections = [
        render_header(result),
        "",
        render_summary_table(result),
        "",
        render_top_regressions(result, scores),
        "",
        render_pin_diff(result),
        "",
        render_runbook_links(result),
        "",
        render_warnings(result),
    ]
    return "\n".join(sections) + "\n"


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--result", required=True, help="JSON output from apply_thresholds.py")
    ap.add_argument("--scores", required=True, help="Candidate raw scores JSON")
    ap.add_argument("--out", required=True, help="Path to write the Markdown report")
    args = ap.parse_args()

    result = json.loads(Path(args.result).read_text())
    scores = json.loads(Path(args.scores).read_text())
    md = render(result, scores)
    Path(args.out).parent.mkdir(parents=True, exist_ok=True)
    Path(args.out).write_text(md)
    print(f"wrote {args.out}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Four properties worth naming:

- **No timestamps or run IDs in the body.** The report is a pure function of (result JSON, scores JSON, threshold file). Two runs of `render_report.py` on the same inputs produce byte-identical Markdown. Exercise-01's acceptance criterion names this directly — "no timestamps or run IDs in the body other than the header."
- **Sort order by severity**, then by `pass`. Blockers float to the top of the summary table. Chapter 05: "sorted by severity descending (blockers at the top)."
- **Top-regressions uses `per_fixture_faithfulness`**, which we added in step 1. Without that pass-through, the renderer would need to re-read the raw JSON — fine as a stretch, but keeping the renderer's inputs minimal keeps it easy to unit-test.
- **Every section renders even when empty.** "(none)" is better than a missing header, because reviewers form muscle memory around the section order.

### Step 4 — Run the gate + render on the regressed candidate

Chain the two scripts the way exercise-01's workflow does: `apply_thresholds.py` emits JSON on stdout, `render_report.py` reads a file and writes the Markdown. For the lab we persist the intermediate JSON:

```bash
mkdir -p out

python3 apply_thresholds.py \
  --scores scores/candidate_regressed.json \
  --baseline scores/main.json \
  --thresholds thresholds.yaml \
  --today 2026-11-28 \
  > out/result-regressed.json || true   # non-zero exit on FAIL is expected

python3 render_report.py \
  --result out/result-regressed.json \
  --scores scores/candidate_regressed.json \
  --out out/pr-eval-report-regressed.md
```

**Expected:** `wrote out/pr-eval-report-regressed.md`. Open the file; it should contain, in order, every one of the six chapter-05 sections:

1. Header with verdict `FAIL`, commit `cafe0002`, pin fingerprint printed.
2. Metrics table with the two block-FAIL rows (`faithfulness_mean` delta, `faithfulness_p05` absolute) at the top.
3. Top regressions table listing `fix-ticketing-002` (0.88 → 0.20), `fix-onboarding-004` (0.86 → 0.35), `fix-refund-007` (0.78 → 0.45) as the worst Δ, with the stub judge rationale.
4. Pin diff section — "All pins unchanged" (this candidate did not roll pins).
5. Runbook links — one per failing metric, pointing at `runbooks/faithfulness_mean.md` and `runbooks/faithfulness_p05.md`.
6. Warnings — one row for `cost_per_query_delta` (the +20% ratio is still only a `warn` before the `block_by` date).

### Step 5 — Run the gate + render on the pin-drift candidate

```bash
python3 apply_thresholds.py \
  --scores scores/candidate_pin_drift.json \
  --baseline scores/main.json \
  --thresholds thresholds.yaml \
  --today 2026-11-28 \
  > out/result-pin-drift.json

python3 render_report.py \
  --result out/result-pin-drift.json \
  --scores scores/candidate_pin_drift.json \
  --out out/pr-eval-report-pin-drift.md
```

**Expected:** `wrote out/pr-eval-report-pin-drift.md`. Open it. The six sections are:

1. Header with verdict `PASS` — the metrics all pass.
2. Metrics table — every row `PASS`.
3. Top regressions — "(none — gate is green on blocking metrics)".
4. **Pin diff** — two bullet rows, one for `system_fingerprint` (fp_a1b2c3d4e5 → fp_z9y8x7w6v5), one for `retrieval_index_hash` (sha256:d34db33f → sha256:beef4242), each flagged with ⚠️ and the chapter-05 "pin changes can move metrics for reasons unrelated to the PR's code" note.
5. Runbooks — "(no blocking failures)".
6. Warnings — the `cost_per_query_delta` row if its value shifted, otherwise none.

This is the chapter-05 "pin diff vs main" section doing its job on a green gate: the verdict is `PASS`, so merge is not blocked, but the reviewer sees in one glance that **two pins moved**. If the reviewer is confused by a later metric shift ("why did faithfulness drop 3 points next week?"), they open this comment and the pin diff is the first thing they see.

Chapter 05's whole argument: this section "saves the reviewer twenty minutes of confusion when a metric moved for a non-code reason." The pin-diff candidate is that twenty-minute save, in code.

### Step 6 — Diff two reports to prove determinism

Chapter 05's "no timestamps in the body" rule means re-running the renderer on the same inputs must produce byte-identical Markdown. Rerun:

```bash
python3 render_report.py \
  --result out/result-regressed.json \
  --scores scores/candidate_regressed.json \
  --out out/pr-eval-report-regressed-rerun.md

diff out/pr-eval-report-regressed.md out/pr-eval-report-regressed-rerun.md
```

**Expected:** `diff` prints nothing — files are identical. If `diff` finds a difference, the renderer is leaking non-deterministic state (likely a timestamp or a dict iteration order on an older Python). Fix the leak before continuing; a report whose body changes on re-run is a report CI will spam the PR with on every push.

### Step 7 — Catch a missing runbook

Chapter 03's rule: no metric ships without a runbook; the CI check itself flags a missing runbook as a gate config bug. Delete one runbook and watch the renderer fail cleanly (or warn, per your implementation):

```bash
rm runbooks/faithfulness_mean.md

python3 render_report.py \
  --result out/result-regressed.json \
  --scores scores/candidate_regressed.json \
  --out out/pr-eval-report-regressed.md
```

The renderer as written in step 3 still writes the Markdown — it links to a now-missing file. In exercise-01, the CI step before the renderer should fail because the runbook file does not exist. Add this one-liner guard to `render_report.py`'s `main`:

```python
for r in result["results"]:
    if not r["pass"] and r["severity"] == "block":
        rb = Path(r["runbook"])
        if not rb.exists():
            print(f"ERROR: runbook missing for failing metric {r['metric']}: {rb}", file=sys.stderr)
            return 2
```

Re-run; expect exit code **2** and a clear error. Re-create the runbook:

```bash
cat > runbooks/faithfulness_mean.md <<'EOF'
# Runbook: faithfulness_mean
Metric owner: eval-team (@eval-oncall)
Threshold: delta_vs_main >= -0.02 (block)
## First step
Open the CI artefact pr-eval-report.md posted on the PR. Sort fixtures by delta vs main.
EOF
```

Re-run the renderer; exit code **0** and the Markdown file is written. The guard makes the "missing runbook = gate config bug" discipline mechanical.

### Step 8 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `render_report.py` produces a Markdown file with **all six** chapter-05 sections in order, every time, even when a section is empty (renders "(none)" instead of omitting).
- [ ] The header carries verdict, commit, gate-config version, model + `system_fingerprint`, judge model, and retrieval index hash — the pin fingerprint chapter 05 calls "the fingerprint of the gate itself."
- [ ] On `candidate_regressed.json`, the summary table sorts blockers to the top and marks them `**FAIL**`; the top-regressions section lists the worst-delta fixtures with their baseline / candidate / Δ.
- [ ] On `candidate_pin_drift.json`, the verdict is `PASS` **and** the pin-diff section lists both the `system_fingerprint` and the `retrieval_index_hash` as changed, with ⚠️ flags and the chapter-05 "non-code cause" note.
- [ ] Re-running `render_report.py` on the same inputs produces a byte-identical file (`diff` prints nothing). You can state why this property matters for a sticky PR comment.
- [ ] The renderer guards against a missing runbook (exit code non-zero, readable error on stderr) when a block-severity row references a file that does not exist.
- [ ] You can explain, in one sentence, why the chapter-05 report puts "pin diff vs main" as its own named section rather than folding it into the summary table.

## Where this hands off

- `render_report.py` is the exact shape exercise-01's `eval/apply_thresholds.py` emits — swap the canned JSON for Promptfoo's `pr-eval.json` or DeepEval's JUnit XML (adapted), and the Markdown shape is unchanged.
- The Markdown file in `out/pr-eval-report.md` is what exercise-01's `marocchino/sticky-pull-request-comment@v2` step reads and posts to the PR. The sticky header `eval-gate` is what makes repushes update in place instead of spamming the PR.
- Exercise-04's "report-shape parity" stretch goal extends the renderer to also consume DeepEval JUnit XML — if two runners produce the same JSON intermediate, this renderer is the single surface the reviewer reads.
- Exercise-05 (deploy gate) emits a schema-compatible JSON result; the same renderer will serve the release-artefact report without modification.

## Stretch goals (optional)

- **Delta cell colouring.** Render the delta column with `▼` for a regression beyond threshold, `▲` for an improvement, `—` for within-noise. Keep the plain-text `PASS` / `FAIL` — chapter 05: "the words are more important than the emoji."
- **HTML sibling.** Add a `--format html` flag that emits the same structure as an HTML file suitable for uploading as a CI artefact (exercise-03's "HTML report" stretch goal).
- **Collapsible fixture detail.** Wrap each top-regressions row in a `<details><summary>` block so the PR-comment body stays scannable, but a reviewer can expand for the full fixture input and retrieval context.
- **"What changed on this push" footer.** Append a short section listing the files under `prompts/`, `chains/`, `tools/`, and `eval/` whose SHA-1 differs from main. This is the chapter-05 "paths filter" rule made visible — if the gate ran but the only changed path is `README.md`, the paths filter is misconfigured.
