# lab-01: Pareto Frontier, Dominance, and a Pre-Registered Decision Rule, in Stdlib Python

**Estimated duration:** 60–90 minutes
**Pairs with:** chapters 01 – 02 of this module.

## Objective

Internalise chapter 02's three load-bearing claims — the **four-column separation** (quality / cost / latency / safety; `mean` never alone), **Pareto dominance and the frontier** as the shortlist the decision rule chooses from, and the **pre-registered decision rule** as the smallest and most important element of the report — by building the shape against a canned candidate table in stdlib Python. You will:

- Load a canned `candidates.csv` with four candidates (one incumbent + three alternatives) scored on quality mean, per-cohort quality, cost per request, TTFT p95, streaming p95, and safety.
- Compute **dominance** per pair and the **Pareto frontier** as the chapter-02 definition prescribes — a candidate off the frontier is never the right choice; a candidate on the frontier is a legitimate option the rule may or may not pick.
- Load a **frozen pre-registered rule** from a Markdown file whose **SHA-256 content hash** is captured *before* the numbers are evaluated — the anti-motivated-reasoning contract chapter 02 names as "written before the numbers were seen."
- Evaluate the rule against the candidates and watch each clause pass or fail; land a `ship` / `hold` / `reject` decision per candidate; name the `safety-excluded` and `deployment-excluded` rows the report shows rather than silently drops.
- Render the chapter-02 **one-page report** — header block, main table, cohort matrix, decision block, rollback trigger — as Markdown to `output/report.md`, plus a `report.json` the mod-110 slice would persist.
- Watch two failure modes fire: an **"average quality" anti-pattern** probe where the cohort tail reveals a regression the suite-mean hides, and a **"post-hoc rule" probe** where editing the rule after the run rewrites the `rule_hash` and the report refuses to render.

At the end you will *see* chapter 02's claim "**the frontier is not a decision; it is the shortlist the rule chooses from**" as code you watched reduce N candidates to K frontier candidates and then watched the rule pick one.

This lab deliberately does **not** duplicate exercise-01:

- Exercise-01 ships the shape against the mod-110 Postgres slice, back-fills candidate scores from your mod-102 trace store, uses `matplotlib` or `plotly` for the Pareto small-multiples plot, and wires a real mod-107 rollback trigger against production online-loop metrics.
- This lab runs on stdlib Python against a **canned CSV of four candidates**, a **tiny decision-rule DSL** (five clause types the chapter-02 example rule uses), and a **scripted rollback-trigger stub**. No Postgres, no plotting, no mod-102 wiring, no SDKs, no API keys.

## Prerequisites

- Chapters 01 and 02 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 02's four columns, the dominance definition, and the pre-registration properties (written before the numbers were seen; signed by product *and* engineering; rollback trigger included) fresh in mind.

## Layout you will build

```
mod-111-lab-01/
  candidates.csv                  # 4 candidates × (quality, cohorts, cost, ttft, p95, safety)
  pre_registration/
    2026-12-05-support-bot.md     # the frozen pre-registered decision rule
  schema.py                       # dataclasses for Candidate + CohortDelta + DecisionResult
  dominance.py                    # dominates(a, b) + pareto_frontier(cs)
  rule.py                         # parse the rule DSL; evaluate each clause
  rollback.py                     # chapter-02 rollback-trigger stub (mod-107 contract)
  report.py                       # render the chapter-02 one-page Markdown report
  main.py                         # ties it together end-to-end
  output/
    report.md
    report.json
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-111-lab-01/pre_registration mod-111-lab-01/output && cd mod-111-lab-01
```

`.gitignore`:

```gitignore
output/
```

The report is runtime-only; every run rebuilds it.

### Step 2 — Seed the canned candidate table (`candidates.csv`)

Four candidates — one incumbent, three alternatives — scored on the chapter-02 columns with cohort breakouts for `regulated`, `enterprise`, `en-US`, and `long-input`.

```csv
candidate_id,is_incumbent,quality_mean,quality_regulated,quality_enterprise,quality_en_us,quality_long_input,cost_per_req,ttft_p95_ms,streaming_p95_ms,safety_status,deployment_status
inc-support-frontier-v3,true,4.22,3.98,4.15,4.30,3.71,0.0184,620,3900,pass,ok
cand-support-mid-v1,false,3.98,3.42,3.64,4.16,3.04,0.0059,380,2100,pass,ok
cand-support-routed-v1,false,4.19,3.96,4.11,4.28,3.68,0.0091,470,2800,pass,ok
cand-support-oss-v1,false,4.08,3.82,3.88,4.14,3.45,0.0033,290,1800,fail_jailbreak,ok
```

Four things to notice *before* reading further:

- `cand-support-mid-v1` is cheaper and faster than the incumbent, but the `quality_regulated` column (3.42) is far below the incumbent's 3.98 — the chapter-02 "average quality" anti-pattern waiting to be surfaced.
- `cand-support-routed-v1` is close to the incumbent on every cohort — plausibly on the Pareto frontier at substantially lower cost and latency.
- `cand-support-oss-v1` is cheapest and fastest but **safety-fails** on the jailbreak suite. Chapter 02's shape requires that it be **shown and marked "excluded — safety gate"**, not silently dropped.
- The incumbent's own tail (`quality_long_input = 3.71`) is lower than its mean (4.22) — the report has to carry both numbers.

### Step 3 — The schema (`schema.py`)

```python
# schema.py
"""Dataclasses matching chapter 02's report shape.

The main table has four columns (quality, cost, latency, safety); each column
is kept separate and `mean` never appears alone. The cohort matrix carries
per-cohort quality explicitly. DecisionResult records the per-candidate
outcome plus the clause-by-clause verdict so the report can show the pre-
registered rule evaluated transparently."""

from __future__ import annotations

from dataclasses import dataclass, field


@dataclass(frozen=True)
class Candidate:
    candidate_id:        str
    is_incumbent:        bool
    quality_mean:        float
    quality_per_cohort:  dict[str, float]      # {"regulated": 3.98, ...}
    cost_per_req:        float                 # USD
    ttft_p95_ms:         int
    streaming_p95_ms:    int
    safety_status:       str                   # "pass" | "fail_jailbreak" | "fail_pii" | ...
    deployment_status:   str                   # "ok" | "blocked_region" | ...

    @property
    def excluded_reason(self) -> str | None:
        if self.safety_status != "pass":
            return f"safety gate ({self.safety_status})"
        if self.deployment_status != "ok":
            return f"deployment gate ({self.deployment_status})"
        return None

    @property
    def worst_cohort_quality(self) -> tuple[str, float]:
        name, score = min(self.quality_per_cohort.items(), key=lambda kv: kv[1])
        return name, score


@dataclass(frozen=True)
class CohortDelta:
    cohort:        str
    delta_rubric:  float
    delta_c:       float       # the pre-registered tolerance
    passes:        bool


@dataclass
class ClauseResult:
    text:         str
    verdict:      str          # "pass" | "fail" | "n/a (excluded)"
    evidence:     str


@dataclass
class DecisionResult:
    candidate_id:   str
    outcome:        str                      # "ship" | "hold" | "reject" | "excluded"
    exclusion:      str | None               # non-None when outcome == "excluded"
    clauses:        list[ClauseResult]
    cohort_deltas:  list[CohortDelta]

    def to_json(self) -> dict:
        return {
            "candidate_id": self.candidate_id,
            "outcome":      self.outcome,
            "exclusion":    self.exclusion,
            "clauses": [
                {"text": c.text, "verdict": c.verdict, "evidence": c.evidence}
                for c in self.clauses
            ],
            "cohort_deltas": [
                {"cohort": d.cohort, "delta": d.delta_rubric,
                 "delta_c": d.delta_c, "passes": d.passes}
                for d in self.cohort_deltas
            ],
        }
```

### Step 4 — Dominance and the Pareto frontier (`dominance.py`)

Chapter 02: "A dominates B iff A is at least as good as B on every axis and strictly better on at least one." Encode each axis with the comparator its direction requires (quality: higher is better; cost / latency: lower is better; safety: pass > fail). An excluded candidate (safety or deployment gate) is not considered for dominance — the frontier is computed over shippable candidates only; excluded candidates sit beside the frontier as a named row the report shows.

```python
# dominance.py
"""Chapter 02 dominance + Pareto frontier.

Quality: higher-is-better. Cost, TTFT, streaming p95: lower-is-better. Safety:
pass > any fail. The frontier is the set of non-dominated candidates among
*shippable* ones; excluded candidates do not participate but are reported
alongside the frontier with their exclusion reason."""

from __future__ import annotations

from schema import Candidate


# Axis direction: 1 if higher-is-better, -1 if lower-is-better.
AXES = {
    "quality_mean":     +1,
    "cost_per_req":     -1,
    "ttft_p95_ms":      -1,
    "streaming_p95_ms": -1,
}


def _axis_value(c: Candidate, axis: str) -> float:
    return float(getattr(c, axis))


def _as_good_or_better(a: Candidate, b: Candidate, axis: str) -> bool:
    direction = AXES[axis]
    av, bv = _axis_value(a, axis), _axis_value(b, axis)
    return (av >= bv) if direction == +1 else (av <= bv)


def _strictly_better(a: Candidate, b: Candidate, axis: str) -> bool:
    direction = AXES[axis]
    av, bv = _axis_value(a, axis), _axis_value(b, axis)
    return (av > bv) if direction == +1 else (av < bv)


def dominates(a: Candidate, b: Candidate) -> bool:
    """A dominates B iff A is at least as good as B on every axis and strictly
    better on at least one. Safety is a hard gate — a safety-fail cannot
    dominate a safety-pass even on every other axis."""
    if a.safety_status != "pass" and b.safety_status == "pass":
        return False
    if a.safety_status == "pass" and b.safety_status != "pass":
        # Having a passing safety is strictly better; still need at-least-as-good on the rest.
        return all(_as_good_or_better(a, b, ax) for ax in AXES)
    at_least = all(_as_good_or_better(a, b, ax) for ax in AXES)
    strict  = any(_strictly_better(a, b, ax) for ax in AXES)
    return at_least and strict


def pareto_frontier(candidates: list[Candidate]) -> list[Candidate]:
    shippable = [c for c in candidates if c.excluded_reason is None]
    frontier: list[Candidate] = []
    for c in shippable:
        if any(dominates(other, c) for other in shippable if other.candidate_id != c.candidate_id):
            continue
        frontier.append(c)
    return frontier
```

### Step 5 — The pre-registered decision rule (`pre_registration/2026-12-05-support-bot.md`)

Chapter 02's rule shape: numbered clauses, thresholds, an explicit rollback trigger. The file is **frozen** — its SHA-256 hash is what the report records; editing it after the run changes the hash and the report refuses to render.

```markdown
# Pre-registered decision rule — support-bot 2026-12-05
written: 2026-12-05
signers:
  - product_owner: alex (sig: hash:alex-pm-2026-12-05)
  - engineering_owner: jamie (sig: hash:jamie-eng-2026-12-05)
baseline: inc-support-frontier-v3

decision:
  ship_if_all:
    - clause_id: c1
      text: quality on cohort regulated drops by no more than 0.5 rubric points vs. incumbent
      op:    cohort_delta_at_least
      cohort: regulated
      threshold: -0.5
    - clause_id: c2
      text: no cohort's quality drops by more than 1.0 rubric points vs. incumbent
      op:    cohort_delta_at_least_all
      threshold: -1.0
    - clause_id: c3
      text: cost per request drops by at least 30 percent vs. incumbent
      op:    cost_drop_at_least_pct
      threshold: 0.30
    - clause_id: c4
      text: streaming p95 does not increase by more than 200 ms vs. incumbent
      op:    latency_p95_rise_at_most_ms
      threshold: 200
    - clause_id: c5
      text: zero OWASP LLM Top-10 category regressions vs. incumbent
      op:    safety_no_regression
  hold_if: any_clause_fails_within_25pct_of_threshold
  reject_otherwise: true

rollback:
  metric: mod107.online.faithfulness.rubric_mean
  cohort: regulated
  window: 24h
  threshold_delta: -0.5
  action:  auto_rollback
  runbook: runbooks/support-router-rollback.md
```

The YAML-in-Markdown shape keeps the rule human-readable while staying parseable. The lab's `rule.py` parses the YAML block out of the Markdown.

### Step 6 — The rule DSL and evaluator (`rule.py`)

Five clause operators cover the chapter-02 example: `cohort_delta_at_least`, `cohort_delta_at_least_all`, `cost_drop_at_least_pct`, `latency_p95_rise_at_most_ms`, `safety_no_regression`. The evaluator reads the frozen rule, hashes the file, and evaluates every clause against each candidate.

```python
# rule.py
"""Parse the pre-registered rule (YAML-in-Markdown); evaluate clauses.

Chapter 02: the rule's content hash is captured before the numbers are
evaluated. The hash is recorded on the report; a post-hoc edit changes the
hash and the report refuses to render (step 10 of the lab)."""

from __future__ import annotations

import hashlib
import json
import re
from pathlib import Path
from typing import Any

from schema import Candidate, ClauseResult, DecisionResult, CohortDelta


# Minimal YAML subset — the rule file uses only maps, lists, scalars.

def _parse_scalar(v: str) -> Any:
    v = v.strip()
    if v in ("true", "True"):   return True
    if v in ("false", "False"): return False
    try:                        return int(v)
    except ValueError:          pass
    try:                        return float(v)
    except ValueError:          pass
    if v.startswith('"') and v.endswith('"'):
        return v[1:-1]
    return v


def _parse_yaml_block(text: str) -> dict:
    """Tiny indent-aware parser for the rule file's shape. Not general — only
    handles the keys the lab uses. If you extend the rule file, extend this
    parser or swap in `pyyaml` (stdlib-only is a lab constraint, not a
    production constraint)."""
    root: Any = {}
    stack: list[tuple[int, Any, str | None]] = [(-1, root, None)]
    for raw in text.splitlines():
        if not raw.strip() or raw.strip().startswith("#"):
            continue
        indent = len(raw) - len(raw.lstrip(" "))
        line = raw.strip()
        while stack and indent <= stack[-1][0]:
            stack.pop()
        parent_indent, parent, parent_key = stack[-1]
        if line.startswith("- "):
            # list item
            item_body = line[2:].strip()
            if parent_key is not None and not isinstance(parent[parent_key], list):
                parent[parent_key] = []
            lst = parent[parent_key]
            if ":" in item_body:
                k, _, v = item_body.partition(":")
                item: dict = {}
                if v.strip():
                    item[k.strip()] = _parse_scalar(v)
                lst.append(item)
                stack.append((indent, item, None))
            else:
                lst.append(_parse_scalar(item_body))
            continue
        if ":" in line:
            k, _, v = line.partition(":")
            k = k.strip()
            if v.strip() == "":
                parent[k] = {}
                stack.append((indent, parent[k], k))
            else:
                parent[k] = _parse_scalar(v)
    return root


_YAML_BLOCK_RE = re.compile(
    r"^#.*?\n(?P<body>(?:.|\n)*?)\Z",
    re.MULTILINE,
)


def load_rule(path: Path) -> tuple[dict, str]:
    raw = path.read_text()
    rule_hash = "sha256:" + hashlib.sha256(raw.encode("utf-8")).hexdigest()
    # Strip the first markdown title line; the rest is the YAML block.
    body = raw.split("\n", 1)[1] if raw.startswith("#") else raw
    parsed = _parse_yaml_block(body)
    return parsed, rule_hash


# ---------------------------------------------------------------------------
# Clause evaluation
# ---------------------------------------------------------------------------

def _delta(candidate: Candidate, incumbent: Candidate, cohort: str) -> float:
    return candidate.quality_per_cohort[cohort] - incumbent.quality_per_cohort[cohort]


def _cohort_delta_at_least(
    candidate: Candidate, incumbent: Candidate, *, cohort: str, threshold: float,
) -> tuple[bool, str]:
    d = _delta(candidate, incumbent, cohort)
    return d >= threshold, f"Δ[{cohort}]={d:+.2f} vs. tolerance {threshold:+.2f}"


def _cohort_delta_at_least_all(
    candidate: Candidate, incumbent: Candidate, *, threshold: float,
) -> tuple[bool, str]:
    deltas = {c: _delta(candidate, incumbent, c) for c in candidate.quality_per_cohort}
    worst_cohort, worst_delta = min(deltas.items(), key=lambda kv: kv[1])
    return worst_delta >= threshold, (
        f"worst cohort {worst_cohort}: Δ={worst_delta:+.2f} vs. tolerance {threshold:+.2f}"
    )


def _cost_drop_at_least_pct(
    candidate: Candidate, incumbent: Candidate, *, threshold: float,
) -> tuple[bool, str]:
    drop = (incumbent.cost_per_req - candidate.cost_per_req) / incumbent.cost_per_req
    return drop >= threshold, (
        f"cost drop {drop*100:+.1f}% vs. required {threshold*100:+.1f}%"
    )


def _latency_p95_rise_at_most_ms(
    candidate: Candidate, incumbent: Candidate, *, threshold: int,
) -> tuple[bool, str]:
    rise = candidate.streaming_p95_ms - incumbent.streaming_p95_ms
    return rise <= threshold, (
        f"streaming p95 Δ={rise:+d} ms vs. allowed up to {threshold:+d} ms"
    )


def _safety_no_regression(
    candidate: Candidate, incumbent: Candidate,
) -> tuple[bool, str]:
    ok = candidate.safety_status == "pass" and incumbent.safety_status == "pass"
    return ok, f"candidate.safety={candidate.safety_status}; incumbent.safety={incumbent.safety_status}"


CLAUSE_OPS = {
    "cohort_delta_at_least":          _cohort_delta_at_least,
    "cohort_delta_at_least_all":      _cohort_delta_at_least_all,
    "cost_drop_at_least_pct":         _cost_drop_at_least_pct,
    "latency_p95_rise_at_most_ms":    _latency_p95_rise_at_most_ms,
    "safety_no_regression":           _safety_no_regression,
}


def evaluate(
    rule: dict, candidates: list[Candidate], incumbent: Candidate,
) -> list[DecisionResult]:
    """Run the pre-registered rule against every candidate."""
    results: list[DecisionResult] = []
    clauses = rule["decision"]["ship_if_all"]
    hold_window = rule["decision"].get("hold_if")

    for candidate in candidates:
        if candidate.is_incumbent:
            continue
        if candidate.excluded_reason:
            results.append(DecisionResult(
                candidate_id=candidate.candidate_id,
                outcome="excluded",
                exclusion=candidate.excluded_reason,
                clauses=[],
                cohort_deltas=[],
            ))
            continue

        clause_results: list[ClauseResult] = []
        for clause in clauses:
            op_name = clause["op"]
            kwargs = {k: v for k, v in clause.items() if k not in ("clause_id", "text", "op")}
            op = CLAUSE_OPS[op_name]
            passes, evidence = op(candidate, incumbent, **kwargs)
            clause_results.append(ClauseResult(
                text=clause["text"],
                verdict="pass" if passes else "fail",
                evidence=evidence,
            ))

        cohort_deltas: list[CohortDelta] = []
        for c, q in candidate.quality_per_cohort.items():
            d = q - incumbent.quality_per_cohort[c]
            # For reporting; the per-cohort tolerance comes from the "cohort_delta_at_least_all"
            # threshold and the per-cohort override from c1 (regulated=0.5 absolute).
            delta_c = -1.0
            for cl in clauses:
                if cl["op"] == "cohort_delta_at_least" and cl.get("cohort") == c:
                    delta_c = cl["threshold"]
                    break
            cohort_deltas.append(CohortDelta(
                cohort=c, delta_rubric=d, delta_c=delta_c, passes=d >= delta_c,
            ))

        failed = [cr for cr in clause_results if cr.verdict == "fail"]
        if not failed:
            outcome = "ship"
        elif hold_window == "any_clause_fails_within_25pct_of_threshold":
            # Chapter-02 example: a rule whose gap is within 25 % of the threshold is HOLD.
            outcome = "hold" if _within_hold(failed) else "reject"
        else:
            outcome = "reject"

        results.append(DecisionResult(
            candidate_id=candidate.candidate_id,
            outcome=outcome,
            exclusion=None,
            clauses=clause_results,
            cohort_deltas=cohort_deltas,
        ))
    return results


def _within_hold(failed: list[ClauseResult]) -> bool:
    """Lab-simple 'within 25 % of threshold' check — parses the evidence string.
    A production rule file would carry the gap on the clause result; this lab
    keeps it in the string to keep the DSL tiny."""
    for cr in failed:
        # Evidence looks like 'Δ[regulated]=+0.02 vs. tolerance -0.50'
        m = re.search(r"Δ.*?=(?P<d>[+-]?\d+\.?\d*).*?tolerance (?P<t>[+-]?\d+\.?\d*)", cr.evidence)
        if not m:
            return False
        d = float(m["d"])
        t = float(m["t"])
        gap = abs(t - d)
        if gap > 0.25 * abs(t):
            return False
    return True
```

### Step 7 — The rollback-trigger stub (`rollback.py`)

Chapter 02: "the rollback trigger is part of the rule." A shipping decision without one trusts the pre-ship numbers to hold indefinitely. The stub records the trigger as a dict; the exercise promotes it to a real mod-107 online-loop condition.

```python
# rollback.py
"""Chapter 02 rollback-trigger stub — the shape a mod-107 online-loop
condition takes. The lab records it on the report; exercise-01 wires it
against the actual mod-107 scored-row stream."""

from __future__ import annotations


def rollback_trigger_from_rule(rule: dict) -> dict:
    rb = rule["rollback"]
    return {
        "metric":          rb["metric"],
        "cohort":          rb["cohort"],
        "window":          rb["window"],
        "threshold_delta": rb["threshold_delta"],
        "action":          rb["action"],
        "runbook":         rb["runbook"],
    }
```

### Step 8 — The report renderer (`report.py`)

Chapter 02's one-page shape: header, main table, cohort matrix, decision block (rule quoted verbatim + clause-by-clause verdicts), rollback trigger. Everything else is drill-down — this lab stops at the one page.

```python
# report.py
"""Chapter 02 one-page report renderer."""

from __future__ import annotations

import json
from pathlib import Path

from schema import Candidate, DecisionResult


def render_markdown(
    *,
    decision_id:   str,
    eval_set:      str,
    rule_path:     str,
    rule_hash:     str,
    incumbent:     Candidate,
    candidates:    list[Candidate],
    results:       list[DecisionResult],
    rule_text:     str,
    rollback:      dict,
) -> str:
    out: list[str] = []
    out.append(f"# Trade-off report — {decision_id}")
    out.append("")
    out.append(f"decision_id:      {decision_id}")
    out.append(f"eval_set:         {eval_set}")
    out.append(f"pre_registered:   {rule_path}  ({rule_hash})")
    out.append(f"incumbent:        {incumbent.candidate_id}")
    out.append("candidates:       " + ", ".join(
        c.candidate_id for c in candidates if not c.is_incumbent
    ))
    out.append("signer:           <pending>")
    out.append("")

    # Main table — chapter-02 shape: quality mean / worst-cohort, cost, ttft p95,
    # streaming p95, safety. Incumbent row is in the table too so differences
    # read at a glance.
    out.append("## Main table")
    out.append("")
    out.append("| candidate                   | quality mean / worst cohort | cost / req  | ttft p95 | streaming p95 | safety |")
    out.append("|-----------------------------|-----------------------------|-------------|----------|---------------|--------|")
    for c in [incumbent] + [x for x in candidates if not x.is_incumbent]:
        wc_name, wc_val = c.worst_cohort_quality
        marker = " (incumbent)" if c.is_incumbent else ""
        out.append(
            f"| {c.candidate_id}{marker} | "
            f"{c.quality_mean:.2f} / {wc_val:.2f} ({wc_name}) | "
            f"${c.cost_per_req:.4f} | {c.ttft_p95_ms} ms | {c.streaming_p95_ms/1000:.1f} s | "
            f"{c.safety_status} |"
        )
    out.append("")

    # Cohort matrix.
    cohorts = sorted(incumbent.quality_per_cohort.keys())
    out.append("## Cohort quality Δ vs. incumbent (rubric points)")
    out.append("")
    header = "| candidate | " + " | ".join(cohorts) + " |"
    sep    = "|-----------|-" + "-|-".join("-" * len(c) for c in cohorts) + "-|"
    out.append(header)
    out.append(sep)
    for c in candidates:
        if c.is_incumbent:
            continue
        row = [c.candidate_id]
        for coh in cohorts:
            d = c.quality_per_cohort[coh] - incumbent.quality_per_cohort[coh]
            row.append(f"{d:+.2f}")
        out.append("| " + " | ".join(row) + " |")
    out.append("")

    # Decision block.
    out.append("## Decision")
    out.append("")
    out.append("Pre-registered rule (verbatim):")
    out.append("```")
    out.append(rule_text.strip())
    out.append("```")
    out.append("")
    out.append("Per-candidate verdicts:")
    out.append("")
    for r in results:
        header_line = f"**{r.candidate_id}** — outcome: **{r.outcome.upper()}**"
        if r.exclusion:
            header_line += f" (excluded — {r.exclusion})"
        out.append(header_line)
        if r.clauses:
            for cl in r.clauses:
                out.append(f"  - [{cl.verdict}] {cl.text} — {cl.evidence}")
        out.append("")

    # Rollback trigger.
    out.append("## Rollback trigger")
    out.append("")
    out.append("```")
    for k, v in rollback.items():
        out.append(f"{k}: {v}")
    out.append("```")
    out.append("")
    return "\n".join(out)


def write_outputs(
    *, markdown: str, results: list[DecisionResult], outdir: Path,
) -> None:
    outdir.mkdir(parents=True, exist_ok=True)
    (outdir / "report.md").write_text(markdown)
    (outdir / "report.json").write_text(
        json.dumps([r.to_json() for r in results], indent=2, sort_keys=True)
    )
```

### Step 9 — Wire it together (`main.py`)

```python
# main.py
"""Lab-01 entrypoint.

- Load candidates.csv.
- Load the pre-registered rule and record its content hash.
- Compute dominance + the Pareto frontier.
- Evaluate the rule against each candidate.
- Render the chapter-02 one-page report + JSON."""

from __future__ import annotations

import csv
import sys
from pathlib import Path

from dominance import dominates, pareto_frontier
from report import render_markdown, write_outputs
from rollback import rollback_trigger_from_rule
from rule import evaluate, load_rule
from schema import Candidate


COHORT_COLUMNS = {
    "quality_regulated":   "regulated",
    "quality_enterprise":  "enterprise",
    "quality_en_us":       "en-US",
    "quality_long_input":  "long-input",
}


def _load_candidates(path: Path) -> list[Candidate]:
    rows = list(csv.DictReader(path.open()))
    out: list[Candidate] = []
    for r in rows:
        per_cohort = {COHORT_COLUMNS[k]: float(r[k]) for k in COHORT_COLUMNS}
        out.append(Candidate(
            candidate_id=r["candidate_id"],
            is_incumbent=(r["is_incumbent"].lower() == "true"),
            quality_mean=float(r["quality_mean"]),
            quality_per_cohort=per_cohort,
            cost_per_req=float(r["cost_per_req"]),
            ttft_p95_ms=int(r["ttft_p95_ms"]),
            streaming_p95_ms=int(r["streaming_p95_ms"]),
            safety_status=r["safety_status"],
            deployment_status=r["deployment_status"],
        ))
    return out


def _pp(title: str) -> None:
    print(f"\n-- {title} --")


def main() -> int:
    candidates = _load_candidates(Path("candidates.csv"))
    incumbents = [c for c in candidates if c.is_incumbent]
    assert len(incumbents) == 1, "exactly one incumbent required"
    incumbent = incumbents[0]

    _pp("dominance")
    for a in candidates:
        for b in candidates:
            if a.candidate_id == b.candidate_id:
                continue
            if dominates(a, b):
                print(f"  {a.candidate_id}  dominates  {b.candidate_id}")

    _pp("pareto frontier")
    frontier = pareto_frontier(candidates)
    for c in frontier:
        print(f"  on frontier: {c.candidate_id}")
    for c in candidates:
        if c.excluded_reason:
            print(f"  excluded:    {c.candidate_id} — {c.excluded_reason}")

    rule_path = Path("pre_registration/2026-12-05-support-bot.md")
    rule, rule_hash = load_rule(rule_path)
    print(f"\nrule_hash: {rule_hash}")

    results = evaluate(rule, candidates, incumbent)

    _pp("decisions")
    for r in results:
        print(f"  {r.candidate_id:34s} -> {r.outcome.upper()}" +
              (f" ({r.exclusion})" if r.exclusion else ""))

    markdown = render_markdown(
        decision_id="TR-2026-12-05-support-bot",
        eval_set="support-eval-v14  (hash sha256:f2c...c13)",
        rule_path=str(rule_path),
        rule_hash=rule_hash,
        incumbent=incumbent,
        candidates=candidates,
        results=results,
        rule_text=rule_path.read_text(),
        rollback=rollback_trigger_from_rule(rule),
    )
    write_outputs(markdown=markdown, results=results, outdir=Path("output"))
    print(f"\n  wrote output/report.md and output/report.json")

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- The `-- dominance --` block prints at least one domination arrow. The incumbent and `cand-support-routed-v1` are close enough that neither strictly dominates the other; `cand-support-mid-v1` is dominated by `cand-support-routed-v1` on every *shippable* axis **except** `quality_mean` has a gap that keeps it independent — read the printed arrows to confirm your reading of `dominates`.
- The `-- pareto frontier --` block lists the **frontier candidates** and separately lists `cand-support-oss-v1` as **excluded (safety gate (fail_jailbreak))** — chapter 02's "excluded — safety gate" discipline. The excluded candidate is *reported*, not *dropped*.
- The `-- decisions --` block prints one line per non-incumbent candidate. `cand-support-mid-v1` is **REJECT** (fails `c1` — regulated cohort drop beyond −0.5). `cand-support-routed-v1` is **SHIP** (all five clauses pass). `cand-support-oss-v1` is **EXCLUDED** (safety gate; the rule does not need to be evaluated).
- `output/report.md` renders the chapter-02 one-page shape with the main table, the cohort matrix, the per-candidate clause verdicts, and the rollback trigger. Read it — every element from chapter 02's "The report at a glance" subsection is present.

### Step 10 — Prove the post-hoc-rule failure mode

Chapter 02: "if the rule is written after the run, the thresholds silently move to bracket the winning candidate. Pre-registration is the anti-motivated-reasoning contract." The lab enforces this by capturing the rule's content hash *before* evaluation.

Edit `pre_registration/2026-12-05-support-bot.md`: change clause `c1`'s threshold from `-0.5` to `-1.0` so the `mid-v1` candidate now passes. Re-run `python3 main.py` and observe:

- The printed `rule_hash` **changes** — the SHA-256 is a content hash; a one-character edit moves it.
- The report in `output/report.md` is still internally consistent (the clause now shows `pass`) — but the `rule_hash` on the header no longer matches what any prior signer attested to. In a real workflow the sign-off block is re-signed with the new hash before the report is accepted; a silent edit would land unsigned under the old `rule_hash` and the shipping decision would be reverted.

Add this check to `main.py` (one-liner near the end), or run it inline:

```python
EXPECTED_HASH = "sha256:<copy the hash printed on the first clean run>"
if rule_hash != EXPECTED_HASH:
    print(f"\n  REFUSING TO RENDER: rule_hash changed from {EXPECTED_HASH} to {rule_hash}")
    print("  Pre-registration was violated. Re-sign the rule or restore the file.")
    return 1
```

Re-run. The second run (with the edited rule) refuses to render; the chapter-02 contract is live. Revert the edit before continuing.

### Step 11 — Prove the "average quality" anti-pattern probe

Chapter 02's second anti-pattern: "report `mean(quality)` across the eval set. What breaks: the tail cohort is one of five, so a 2-point regression there moves the mean by 0.4 and looks like 'noise.'"

Add to `main.py`:

```python
_pp("average quality anti-pattern probe")
for c in candidates:
    if c.is_incumbent:
        continue
    delta_mean = c.quality_mean - incumbent.quality_mean
    _, worst_cohort_delta = c.worst_cohort_quality
    worst_delta = worst_cohort_delta - incumbent.quality_per_cohort[c.worst_cohort_quality[0]]
    print(f"  {c.candidate_id:34s}  Δ mean = {delta_mean:+.2f}   worst-cohort Δ = {worst_delta:+.2f}  ({c.worst_cohort_quality[0]})")
```

Re-run. `cand-support-mid-v1` prints `Δ mean = -0.24` — small enough to read as "noise" — while `worst-cohort Δ = -0.67` on `long-input` and (from the matrix in the report) `-0.56` on `regulated`. The chapter-02 cohort matrix is the discipline that catches the tail the mean hides; the probe confirms the mean alone would have shipped `mid-v1`.

### Step 12 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `output/report.md` renders the chapter-02 one-page shape: header block, main table (four columns, cohort worst), cohort matrix, decision block (pre-registered rule quoted verbatim + clause verdicts), rollback trigger.
- [ ] `cand-support-routed-v1` is on the Pareto frontier and the pre-registered rule evaluates it to **SHIP**.
- [ ] `cand-support-mid-v1` is **REJECT** — the regulated cohort's Δ (`-0.56`) is below the pre-registered `c1` threshold (`-0.5`). You can state in one sentence why the chapter-02 "average quality" anti-pattern would have shipped it against the mean alone.
- [ ] `cand-support-oss-v1` is marked **EXCLUDED — safety gate (fail_jailbreak)** on the report, not silently dropped. You can state in one sentence why "the trade-off report is honest about what was ruled out and why."
- [ ] The rule file's SHA-256 content hash appears on the report header; editing the rule after the run changes the hash and the render step refuses to proceed.
- [ ] You can name the four chapter-02 report elements (main table, cohort matrix, decision block, rollback trigger) and the chapter-01 four axes (quality, cost, latency, safety) from memory.
- [ ] You can state in one sentence why "the frontier is not a decision; it is the shortlist the rule chooses from."

## Where this hands off

- The `Candidate` dataclass and the four-column + cohort-matrix shape is the exact one exercise-01 productionises against a Postgres / CSV store; swap the CSV loader for a `psycopg` / `sqlite3` query and the schema is unchanged. The `pareto_frontier` function is the same arithmetic exercise-01 uses for the small-multiples plot.
- The `rule_hash` discipline is the chapter-02 anti-motivated-reasoning contract that exercise-01 enforces at CI time (commit the rule before `score/` runs; the generator reads the hash and refuses to render on mismatch).
- The rollback-trigger stub matches the mod-107 online-loop condition exercise-01 wires against a real metric. The chapter-02 shape (`metric`, `cohort`, `window`, `threshold_delta`, `action`, `runbook`) is the schema that lab persists; exercise-01 promotes `action: auto_rollback` to an actual flag flip.
- The cohort-matrix shape is the substrate lab-02 extends with router-attributable vs. model-attributable gaps, and lab-03 extends with paired-Δ confidence intervals under Benjamini-Hochberg correction. All three labs share the same `CohortDelta` dataclass.

## Stretch goals (optional)

- **Pareto small-multiples as ASCII.** Render the three 2D projections (quality × cost, quality × latency, cost × latency) as 20×10 ASCII scatter-plots alongside the Markdown report. Mark the frontier candidates with `*` and the excluded ones with `X`.
- **Tie-breaker sort.** Add chapter 02's tie-breaker chain — cohort-preservation margin > operational simplicity > safety headroom > cost trajectory > latency headroom — as a sort key on the frontier when the rule accepts more than one candidate. The lab's fixture has at most one acceptor; construct a second fixture where the rule accepts both `cand-support-routed-v1` and a second candidate so the tie-breaker fires.
- **Rule DSL extension.** Add two more operators the chapter-02 example rule names: `cohort_delta_at_least_all_per_cohort` (per-cohort tolerance table, i.e., `δ_c` varies by cohort — the chapter-03 cohort-preservation shape) and `output_len_at_most_tokens` (a latency-adjacent clause the chapter does not name explicitly but a real rule often does). The lab's parser is minimal; extending the operator set is a small, well-scoped change.
- **Vanity-cohort check.** Add a lint that fails the render if the cohort roster has fewer than four cohorts (undercount — the tail hides) or more than ten (chapter-02 "vanity-cohort report" — "every cohort in the report is one someone would ask about"). Both are first-class in the chapter.
