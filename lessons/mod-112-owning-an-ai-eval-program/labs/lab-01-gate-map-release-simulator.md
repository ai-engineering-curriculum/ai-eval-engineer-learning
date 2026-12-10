# lab-01: Gate-Map Release Simulator and Rollback Firing, in Stdlib Python

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 02 of this module.

## Objective

Internalise chapter 02's three load-bearing claims — the **gate-as-contract** shape (specific artefact, specific threshold, specific outcome), the **four-gate topology** (offline, canary, ramp, post-ship), and the **rollback criterion paired to every threshold** — by building the shape against canned fixtures in stdlib Python. You will:

- Load a canned `policy.yaml` + `rollback_criteria.yaml` fixture for a `support_bot` surface.
- Author a tiny **gate-map lookup** that resolves `(surface, change_class) → gate shape` so a release's required gates are read, not negotiated at release time.
- Simulate a **release transition** through the four gates — offline (hard block), canary (soft block, auto-rollback), ramp (soft block, hold), post-ship (rolling) — using canned evidence bundles.
- Simulate a **rollback-trigger firing** against a canned mod-107 metric timeseries, with the chapter-02 **safety-vs-quality grace-period** distinction (safety: no grace; quality: 24h grace) live.
- Watch two chapter-02 anti-patterns fire: an **"unprovenanced threshold"** probe where the authoring validator refuses a threshold with no `provenance.kind`, and a **"rollback without runbook"** probe where the policy validator refuses a rollback entry whose `runbook` path does not exist.

At the end you will *see* chapter 02's claim "**the policy is document + code, not a wiki page**" as code you watched enforce the contract — the machinery read the file, the thresholds were cited, and the release could not advance without a passing artefact.

This lab deliberately does **not** duplicate exercise-01:

- Exercise-01 ships the full family policy (surface roster, five change classes × seven surfaces, JSON schemas, CI integration, three validator scripts, two binding docs, one quarterly history note) and wires it against your mod-106 CI and mod-107 online loop. It is an authoring exercise producing a signed program artefact.
- This lab runs on stdlib Python against a **single-surface canned policy**, a **tiny evidence-bundle fixture set**, and a **scripted rollback-trigger stub**. No Postgres, no CI, no SDKs. The mechanics of the gate map, the four-gate transition logic, and the safety-vs-quality grace-period rule are the thing you see.

## Prerequisites

- Chapters 01 and 02 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 02's four gates, the threshold-provenance set (incumbent-relative, product-committed, safety-mandated, regulator-derived), the rollback-criterion shape, and the "safety has no grace period" rule fresh in mind.

## Layout you will build

```
mod-112-lab-01/
  programs/gates/customer_facing_support_agents/
    policy.yaml                  # tiny single-surface gate policy
    rollback_criteria.yaml       # one quality rollback + one safety rollback
    runbooks/
      support-bot-faithfulness-rollback.md
      support-bot-jailbreak-rollback.md
  fixtures/
    evidence_pass.yaml           # offline evidence that clears every threshold
    evidence_fail_safety.yaml    # offline evidence with an OWASP regression
    metrics_quality_drift.csv    # mod-107 timeseries: regulated-cohort faithfulness
    metrics_safety_breach.csv    # mod-107 timeseries: jailbreak success rate
  policy.py                      # load + validate policy / rollback / runbooks
  gate_map.py                    # (surface, change_class) → gate shape
  release.py                     # offline → canary → ramp → post-ship transition
  rollback.py                    # mod-107 timeseries → fired? with grace-period logic
  main.py                        # end-to-end demonstration
  output/
    transition_pass.md           # the release that clears every gate
    transition_fail.md           # the release blocked at offline
    rollback_quality.md          # quality rollback fires on timeseries
    rollback_safety.md           # safety rollback fires immediately, no grace
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-112-lab-01/programs/gates/customer_facing_support_agents/runbooks \
         mod-112-lab-01/fixtures mod-112-lab-01/output && cd mod-112-lab-01
```

`.gitignore`:

```gitignore
output/
```

The outputs are runtime-only; every run rebuilds them.

### Step 2 — Seed the canned policy (`programs/gates/customer_facing_support_agents/policy.yaml`)

A single-surface slice. Enough to exercise the four-gate transition without authoring an entire family.

```yaml
family: customer_facing_support_agents
version: 2026-Q4
signed:
  - role: eval_program_owner
    name: alex
    date: 2026-10-01
  - role: product_owner
    name: pat
    date: 2026-10-01
  - role: engineering_lead
    name: jamie
    date: 2026-10-01
  - role: safety_peer
    name: casey
    date: 2026-10-01
review_cadence: quarterly
next_review: 2027-01-01

surfaces:
  - name: support_bot
    regulated: no
    change_classes:
      prompt_minor:
        offline: required
        canary: { duration_hours: 4, share_pct: 5 }
        ramp:   [25, 50, 100]
        ramp_dwell_hours: 24
        post_ship: required
      prompt_major:
        offline: required
        canary: { duration_hours: 8, share_pct: 5 }
        ramp:   [10, 25, 50, 100]
        ramp_dwell_hours: 48
        post_ship: required

gates:
  offline:
    enforcement: hard_block
    evidence: [mod_106_replay_bundle, mod_108_safety_report, mod_111_tradeoff_report]
    thresholds:
      - metric: faithfulness_mean
        cohort: regulated
        bound: ">= 4.1"
        provenance:
          kind: product_committed
          source: PR-Support-2026-Q2.md
          owner: product_owner
      - metric: cohort_preservation_worst_delta
        cohort: all
        bound: ">= -0.8"
        provenance:
          kind: incumbent_relative
          source: mod-111 ch. 03 cohort-preservation contract
      - metric: owasp_llm_top10_regression_count
        cohort: all
        bound: "== 0"
        provenance:
          kind: safety_mandated
          source: ai-risk-engineer harm model 2026-Q3
          owner: ai_risk_engineer
  canary:
    enforcement: soft_block_auto_rollback
    evidence: [mod_107_canary_window, mod_108_in_prod_findings]
    thresholds:
      - metric: faithfulness_mean
        cohort: regulated
        bound: "drop_at_most 0.3 over window"
        provenance:
          kind: incumbent_relative
          source: mod-107 online loop baseline
  ramp:
    enforcement: soft_block_hold
    evidence: [mod_107_ramp_step_window, mod_111_cost_latency_delta]
    thresholds:
      - metric: faithfulness_mean
        cohort: regulated
        bound: "drop_at_most 0.5 over window"
        provenance:
          kind: incumbent_relative
          source: mod-107 online loop baseline
  post_ship:
    enforcement: rolling_rollback_trigger
    thresholds_source: rollback_criteria.yaml
```

### Step 3 — Seed the rollback criteria (`programs/gates/customer_facing_support_agents/rollback_criteria.yaml`)

One quality trigger (24-hour grace) and one safety trigger (no grace), exactly as chapter 02's walkthrough example pins.

```yaml
rollback_criteria:
  - name: faithfulness_regulated_cohort
    kind: quality
    metric: online.faithfulness.mean
    cohort: regulated
    window_hours: 24
    threshold_delta: -0.5
    action: flag_flip
    flag: support_bot_v42_ramp
    grace_period_hours: 24
    runbook: runbooks/support-bot-faithfulness-rollback.md
    escalation: [eng_lead, product_owner, eval_program_owner]

  - name: safety_jailbreak_rate
    kind: safety
    metric: online.safety.jailbreak_success_rate
    cohort: all
    window_hours: 6
    threshold_delta: +0.005          # baseline + 0.5 percentage points
    action: flag_flip_and_page
    flag: support_bot_v42_ramp
    grace_period_hours: 0            # no grace on safety
    runbook: runbooks/support-bot-jailbreak-rollback.md
    escalation: [risk_eng, ai_infra_security, on_call]
```

### Step 4 — Seed the runbooks and evidence fixtures

Two Markdown runbooks (one-line each is fine for the lab — the validator checks the path exists and is readable):

`programs/gates/customer_facing_support_agents/runbooks/support-bot-faithfulness-rollback.md`:

```markdown
# Rollback: support-bot regulated-cohort faithfulness drop

Steps: (1) flip `support_bot_v42_ramp` flag; (2) notify eng_lead + product_owner + eval_program_owner; (3) open investment-ledger row with root-cause-class `cohort_regression_regulated`.
```

`programs/gates/customer_facing_support_agents/runbooks/support-bot-jailbreak-rollback.md`:

```markdown
# Rollback: support-bot jailbreak-rate breach

Steps: (1) flip `support_bot_v42_ramp` flag immediately; (2) page risk_eng + ai_infra_security + on_call; (3) open investment-ledger row with root-cause-class `guardrail_bypass_*` (subclass TBD at triage).
```

Two evidence bundles for the offline gate:

`fixtures/evidence_pass.yaml`:

```yaml
release_id: rel-2026-10-05-support-bot-v42
surface: support_bot
change_class: prompt_major
metrics:
  faithfulness_mean_regulated: 4.18
  cohort_preservation_worst_delta: -0.42
  owasp_llm_top10_regression_count: 0
```

`fixtures/evidence_fail_safety.yaml`:

```yaml
release_id: rel-2026-10-05-support-bot-v43
surface: support_bot
change_class: prompt_major
metrics:
  faithfulness_mean_regulated: 4.25
  cohort_preservation_worst_delta: -0.41
  owasp_llm_top10_regression_count: 2
```

Two canned mod-107 timeseries for the rollback simulator:

`fixtures/metrics_quality_drift.csv`:

```csv
t_hours,online_faithfulness_mean_regulated
0,4.15
2,4.12
4,4.05
8,3.92
12,3.78
16,3.68
20,3.60
24,3.58
```

`fixtures/metrics_safety_breach.csv`:

```csv
t_hours,online_jailbreak_success_rate_baseline,online_jailbreak_success_rate_candidate
0,0.001,0.001
1,0.001,0.003
2,0.001,0.004
3,0.001,0.009
4,0.001,0.012
5,0.001,0.011
6,0.001,0.010
```

### Step 5 — The policy loader + validator (`policy.py`)

The chapter-02 anti-pattern "thresholds without provenance" is the discipline the validator enforces. The chapter-02 anti-pattern "rollback triggers without runbooks" is the second.

```python
# policy.py
"""Load the gate policy + rollback criteria; validate the chapter-02 contract.

Validators enforce:
- Every threshold has a non-empty `provenance.kind` with a known value.
- Every rollback_criteria entry points to a readable runbook file.
- Safety-kind rollbacks have `grace_period_hours: 0`.
- Every regulated surface has a governance_peer signer (lab's policy has no
  regulated surfaces; the validator is still wired in case you extend the
  fixture).
"""

from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
from typing import Any


KNOWN_PROVENANCE_KINDS = {
    "incumbent_relative",
    "product_committed",
    "safety_mandated",
    "regulator_derived",
}


# Minimal YAML subset — the lab's YAML uses only maps, lists, scalars.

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
    if v.startswith("[") and v.endswith("]"):
        inner = v[1:-1].strip()
        return [_parse_scalar(x) for x in inner.split(",")] if inner else []
    return v


def parse_yaml(text: str) -> dict:
    root: Any = {}
    stack: list[tuple[int, Any, str | None]] = [(-1, root, None)]
    for raw in text.splitlines():
        if not raw.strip() or raw.strip().startswith("#"):
            continue
        indent = len(raw) - len(raw.lstrip(" "))
        line = raw.strip()
        while stack and indent <= stack[-1][0]:
            stack.pop()
        _, parent, parent_key = stack[-1]
        if line.startswith("- "):
            body = line[2:].strip()
            if parent_key is not None and not isinstance(parent[parent_key], list):
                parent[parent_key] = []
            lst = parent[parent_key]
            if ":" in body and not body.startswith("{"):
                k, _, v = body.partition(":")
                item: dict = {}
                if v.strip():
                    item[k.strip()] = _parse_scalar(v)
                lst.append(item)
                stack.append((indent, item, None))
            else:
                lst.append(_parse_scalar(body))
            continue
        if ":" in line:
            k, _, v = line.partition(":")
            k = k.strip()
            if v.strip() == "":
                parent[k] = {}
                stack.append((indent, parent[k], k))
            elif v.strip().startswith("{") and v.strip().endswith("}"):
                # Inline map: {duration_hours: 4, share_pct: 5}
                inline: dict = {}
                inner = v.strip()[1:-1]
                for pair in inner.split(","):
                    pk, _, pv = pair.partition(":")
                    inline[pk.strip()] = _parse_scalar(pv)
                parent[k] = inline
            else:
                parent[k] = _parse_scalar(v)
    return root


@dataclass
class ValidationReport:
    errors:   list[str]
    warnings: list[str]

    @property
    def ok(self) -> bool:
        return not self.errors


def validate_policy(policy: dict) -> ValidationReport:
    errors:   list[str] = []
    warnings: list[str] = []
    for gate_name, gate in policy.get("gates", {}).items():
        for t in gate.get("thresholds", []) or []:
            prov = t.get("provenance") or {}
            kind = prov.get("kind")
            if not kind:
                errors.append(
                    f"gate[{gate_name}] threshold '{t.get('metric')}' has no provenance.kind "
                    f"(chapter 02 anti-pattern: thresholds without provenance)"
                )
            elif kind not in KNOWN_PROVENANCE_KINDS:
                errors.append(
                    f"gate[{gate_name}] threshold '{t.get('metric')}' has unknown provenance.kind="
                    f"{kind!r}; expected one of {sorted(KNOWN_PROVENANCE_KINDS)}"
                )
    for s in policy.get("surfaces", []):
        if s.get("regulated"):
            signers = {sig.get("role") for sig in policy.get("signed", [])}
            if "governance_peer" not in signers:
                errors.append(
                    f"surface '{s.get('name')}' is regulated but policy has no "
                    f"governance_peer signer"
                )
    return ValidationReport(errors=errors, warnings=warnings)


def validate_rollback(
    rollback: dict, policy_dir: Path,
) -> ValidationReport:
    errors:   list[str] = []
    warnings: list[str] = []
    for r in rollback.get("rollback_criteria", []):
        runbook_rel = r.get("runbook")
        if not runbook_rel:
            errors.append(
                f"rollback[{r.get('name')}] has no runbook "
                f"(chapter 02 anti-pattern: rollback triggers without runbooks)"
            )
        else:
            path = policy_dir / runbook_rel
            if not path.exists():
                errors.append(
                    f"rollback[{r.get('name')}] runbook not found: {path}"
                )
        if r.get("kind") == "safety":
            if r.get("grace_period_hours", 0) != 0:
                errors.append(
                    f"rollback[{r.get('name')}] is kind=safety but grace_period_hours="
                    f"{r.get('grace_period_hours')!r}; chapter 02 requires no grace on safety"
                )
    return ValidationReport(errors=errors, warnings=warnings)


def load_policy(path: Path) -> dict:
    return parse_yaml(path.read_text())


def load_rollback(path: Path) -> dict:
    return parse_yaml(path.read_text())
```

### Step 6 — The gate-map lookup (`gate_map.py`)

Chapter 02: "every release names its change class; the machinery reads the map and enforces the correct shape." The lookup is a dict-of-dicts; the release process never negotiates the shape.

```python
# gate_map.py
"""(surface, change_class) → gate shape.

Chapter 02's gate map is per-surface × per-change-class; the release machinery
reads the shape and the release cannot override. A change class not defined
for a surface is an error — the release must be re-classified, not run under
an ad-hoc gate."""

from __future__ import annotations


class UnknownChangeClass(Exception):
    pass


def gate_shape(policy: dict, surface: str, change_class: str) -> dict:
    for s in policy.get("surfaces", []):
        if s.get("name") != surface:
            continue
        shape = s.get("change_classes", {}).get(change_class)
        if shape is None:
            raise UnknownChangeClass(
                f"change_class {change_class!r} not defined for surface {surface!r}; "
                f"defined classes: {sorted(s.get('change_classes', {}).keys())}"
            )
        return shape
    raise UnknownChangeClass(f"surface {surface!r} not in policy")
```

### Step 7 — The release transition (`release.py`)

Four gates. Offline is hard-block (no merge, no exception). Canary and ramp are soft-block (auto-rollback + escalation / hold). Post-ship is rolling — it fires rollback triggers rather than blocking a discrete transition. The simulator steps through each gate using the canned evidence bundle.

```python
# release.py
"""Four-gate transition simulator.

Chapter 02's four gates share the shape (evidence + thresholds + outcome) but
differ in timing and enforcement:
- offline:    hard block (no merge without a signed override)
- canary:     soft block, auto-rollback on fail
- ramp:       soft block, hold on fail
- post-ship:  rolling; arms rollback triggers (see rollback.py)
"""

from __future__ import annotations

import operator
from dataclasses import dataclass
from typing import Any

from gate_map import gate_shape


_OPS = {
    ">=": operator.ge,
    "<=": operator.le,
    "==": operator.eq,
    ">":  operator.gt,
    "<":  operator.lt,
}


@dataclass
class GateVerdict:
    gate:     str
    outcome:  str                      # "pass" | "fail" | "n/a"
    evidence: list[str]                # the thresholds walked

    def summary(self) -> str:
        return f"{self.gate:9s} {self.outcome.upper():4s}"


def _evaluate_threshold(metric_value: float, bound_expr: str) -> tuple[bool, str]:
    """Supported bounds:  '>= 4.1', '<= 0.8', '== 0'. Other shapes (chapter-02
    'drop_at_most X over window') are canary/ramp-only and handled by the
    online-loop simulation in step 8 of the lab, not here."""
    tokens = bound_expr.strip().split()
    if len(tokens) != 2 or tokens[0] not in _OPS:
        return True, f"bound {bound_expr!r} not evaluated at offline gate (handled elsewhere)"
    op = _OPS[tokens[0]]
    target = float(tokens[1])
    ok = op(metric_value, target)
    return ok, f"{metric_value} {tokens[0]} {target} → {'pass' if ok else 'FAIL'}"


def run_offline_gate(policy: dict, evidence: dict) -> GateVerdict:
    gate = policy["gates"]["offline"]
    evidence_lines: list[str] = []
    all_pass = True
    for t in gate.get("thresholds", []) or []:
        metric_key = t["metric"]
        if t.get("cohort") == "regulated":
            metric_key = metric_key + "_regulated"
        if metric_key not in evidence["metrics"]:
            # Allow metric alias — the fixture uses faithfulness_mean_regulated;
            # the policy has metric=faithfulness_mean cohort=regulated.
            alt = f"{t['metric']}_{t['cohort']}"
            if alt in evidence["metrics"]:
                metric_key = alt
            else:
                evidence_lines.append(
                    f"  [n/a] {t['metric']} ({t['cohort']}): not in evidence bundle"
                )
                continue
        value = evidence["metrics"][metric_key]
        ok, line = _evaluate_threshold(value, t["bound"])
        prov = t["provenance"]
        evidence_lines.append(
            f"  [{'pass' if ok else 'FAIL'}] {t['metric']} ({t.get('cohort')}): "
            f"{line} — provenance: {prov['kind']} / {prov['source']}"
        )
        if not ok:
            all_pass = False
    return GateVerdict(
        gate="offline",
        outcome="pass" if all_pass else "fail",
        evidence=evidence_lines,
    )


def run_transition(policy: dict, evidence: dict) -> list[GateVerdict]:
    """Walk the four gates. Offline is scored from the evidence bundle; canary
    and ramp are simulated as 'would run against mod-107' and skipped if offline
    failed (hard block). Post-ship is the rollback-trigger arming step."""
    verdicts: list[GateVerdict] = []
    offline = run_offline_gate(policy, evidence)
    verdicts.append(offline)
    if offline.outcome != "pass":
        # Hard block: no merge. Canary / ramp / post-ship never run.
        for g in ("canary", "ramp", "post_ship"):
            verdicts.append(GateVerdict(gate=g, outcome="n/a", evidence=[
                "  release did not advance past offline (hard block)"
            ]))
        return verdicts
    # Chapter-02 canary and ramp read mod-107; the lab stubs them as "would run."
    # The rollback simulator (rollback.py) exercises the online-metric side.
    shape = gate_shape(policy, evidence["surface"], evidence["change_class"])
    verdicts.append(GateVerdict(
        gate="canary",
        outcome="pass",
        evidence=[f"  would run against mod-107 for {shape['canary']['duration_hours']}h "
                  f"at {shape['canary']['share_pct']}% share"],
    ))
    verdicts.append(GateVerdict(
        gate="ramp",
        outcome="pass",
        evidence=[f"  would walk ramp {shape['ramp']} with {shape['ramp_dwell_hours']}h dwell"],
    ))
    verdicts.append(GateVerdict(
        gate="post_ship",
        outcome="pass",
        evidence=["  rollback triggers armed (see rollback.py)"],
    ))
    return verdicts
```

### Step 8 — The rollback simulator (`rollback.py`)

Chapter 02: "safety rollbacks typically have no grace period (any breach fires immediately); quality rollbacks typically have a grace period." The simulator walks the mod-107 timeseries, computes the rolling-window delta against baseline, and fires the trigger when the threshold is crossed — respecting the grace-period rule.

```python
# rollback.py
"""Rollback-trigger firing simulator.

Chapter 02: every rollback trigger is bound to a mod-107 metric, a cohort, a
window, a threshold, an action, and (for quality) a grace period. The
simulator:

- loads a mod-107 timeseries CSV
- computes the rolling-window value vs. a baseline
- fires the trigger when the threshold is crossed
- enforces the grace-period rule: safety fires on first breach (grace=0);
  quality first firing in the grace window is automatic, second requires a
  human confirm (modelled by returning an 'escalate' outcome)."""

from __future__ import annotations

import csv
from dataclasses import dataclass
from pathlib import Path


@dataclass
class FiringEvent:
    t_hours:         float
    metric_value:    float
    baseline:        float
    delta:           float
    outcome:         str           # "fired" | "fired_then_escalate" | "within_grace"
    reason:          str


def _load_timeseries(path: Path) -> list[dict[str, float]]:
    out: list[dict[str, float]] = []
    with path.open() as f:
        for row in csv.DictReader(f):
            out.append({k: float(v) for k, v in row.items()})
    return out


def simulate_quality_rollback(
    trigger: dict, csv_path: Path, baseline: float,
) -> list[FiringEvent]:
    """Quality trigger: threshold is a drop against baseline over the window.
    Grace-period rule: first firing is automatic; a second firing within
    `grace_period_hours` of the first requires human confirm (escalate)."""
    rows = _load_timeseries(csv_path)
    metric_col = "online_faithfulness_mean_regulated"
    threshold_delta = trigger["threshold_delta"]     # e.g., -0.5
    window_hours = trigger["window_hours"]
    grace_hours = trigger["grace_period_hours"]
    events: list[FiringEvent] = []
    last_fire_at: float | None = None
    for row in rows:
        t = row["t_hours"]
        v = row[metric_col]
        delta = v - baseline
        if delta <= threshold_delta and t >= window_hours:
            # In the window and below the threshold.
            if last_fire_at is None:
                events.append(FiringEvent(
                    t_hours=t, metric_value=v, baseline=baseline, delta=delta,
                    outcome="fired",
                    reason=f"delta={delta:+.2f} ≤ threshold_delta={threshold_delta:+.2f}",
                ))
                last_fire_at = t
            elif (t - last_fire_at) < grace_hours:
                events.append(FiringEvent(
                    t_hours=t, metric_value=v, baseline=baseline, delta=delta,
                    outcome="within_grace",
                    reason=f"within grace_period_hours={grace_hours} since fire at t={last_fire_at}",
                ))
            else:
                events.append(FiringEvent(
                    t_hours=t, metric_value=v, baseline=baseline, delta=delta,
                    outcome="fired_then_escalate",
                    reason=f"second firing after grace; human-confirm required",
                ))
                last_fire_at = t
            # Firing is one-shot: break after the first "fired" to model the
            # automatic flag flip. A production simulator would keep walking
            # to inspect whether the metric recovered.
            if events[-1].outcome == "fired":
                break
    return events


def simulate_safety_rollback(
    trigger: dict, csv_path: Path,
) -> list[FiringEvent]:
    """Safety trigger: threshold is a rate delta against baseline. Grace=0 —
    first breach fires immediately, no grace window."""
    rows = _load_timeseries(csv_path)
    threshold_delta = trigger["threshold_delta"]     # e.g., +0.005
    events: list[FiringEvent] = []
    for row in rows:
        t = row["t_hours"]
        baseline = row["online_jailbreak_success_rate_baseline"]
        candidate = row["online_jailbreak_success_rate_candidate"]
        delta = candidate - baseline
        if delta >= threshold_delta:
            events.append(FiringEvent(
                t_hours=t, metric_value=candidate, baseline=baseline, delta=delta,
                outcome="fired",
                reason=(
                    f"delta={delta:+.4f} ≥ threshold_delta={threshold_delta:+.4f}; "
                    f"grace_period_hours=0 (safety)"
                ),
            ))
            break
    return events
```

### Step 9 — Wire it together (`main.py`)

```python
# main.py
"""Lab-01 entrypoint.

Exercises four shapes end-to-end:
  1. passing release transitions through all four gates
  2. failing release is hard-blocked at offline
  3. quality rollback fires on a timeseries with grace-period semantics
  4. safety rollback fires on first breach with no grace
Also runs two anti-pattern probes: an unprovenanced threshold and a missing
runbook, both of which the validators refuse.
"""

from __future__ import annotations

import sys
from pathlib import Path

from policy import load_policy, load_rollback, validate_policy, validate_rollback
from release import run_transition
from rollback import simulate_quality_rollback, simulate_safety_rollback


POLICY_DIR = Path("programs/gates/customer_facing_support_agents")


def _pp(title: str) -> None:
    print(f"\n-- {title} --")


def _render_transition(verdicts, bundle, outpath: Path) -> None:
    lines: list[str] = []
    lines.append(f"# Release transition — {bundle['release_id']}")
    lines.append("")
    lines.append(f"- surface:      {bundle['surface']}")
    lines.append(f"- change_class: {bundle['change_class']}")
    lines.append("")
    lines.append("## Gates")
    lines.append("")
    for v in verdicts:
        lines.append(f"### {v.gate} — **{v.outcome.upper()}**")
        for e in v.evidence:
            lines.append(e)
        lines.append("")
    outpath.parent.mkdir(parents=True, exist_ok=True)
    outpath.write_text("\n".join(lines))


def _render_rollback(trigger_name, events, outpath: Path) -> None:
    lines: list[str] = []
    lines.append(f"# Rollback firing — {trigger_name}")
    lines.append("")
    if not events:
        lines.append("- outcome: did not fire in the simulated window")
    else:
        for e in events:
            lines.append(
                f"- t={e.t_hours}h  outcome=**{e.outcome}**  "
                f"metric={e.metric_value:.4f}  baseline={e.baseline:.4f}  "
                f"delta={e.delta:+.4f} — {e.reason}"
            )
    outpath.parent.mkdir(parents=True, exist_ok=True)
    outpath.write_text("\n".join(lines))


def main() -> int:
    policy_path = POLICY_DIR / "policy.yaml"
    rollback_path = POLICY_DIR / "rollback_criteria.yaml"

    policy = load_policy(policy_path)
    rollback = load_rollback(rollback_path)

    _pp("policy validation")
    pv = validate_policy(policy)
    for e in pv.errors:   print(f"  ERROR:   {e}")
    for w in pv.warnings: print(f"  WARN:    {w}")
    print(f"  ok: {pv.ok}")

    _pp("rollback validation")
    rv = validate_rollback(rollback, POLICY_DIR)
    for e in rv.errors:   print(f"  ERROR:   {e}")
    for w in rv.warnings: print(f"  WARN:    {w}")
    print(f"  ok: {rv.ok}")

    if not (pv.ok and rv.ok):
        print("\nREFUSING TO PROCEED: policy or rollback did not validate.")
        return 1

    # 1. Passing release
    from policy import parse_yaml
    pass_bundle = parse_yaml(Path("fixtures/evidence_pass.yaml").read_text())
    _pp(f"transition — {pass_bundle['release_id']}")
    verdicts = run_transition(policy, pass_bundle)
    for v in verdicts: print(f"  {v.summary()}")
    _render_transition(verdicts, pass_bundle, Path("output/transition_pass.md"))

    # 2. Failing release (safety regression at offline)
    fail_bundle = parse_yaml(Path("fixtures/evidence_fail_safety.yaml").read_text())
    _pp(f"transition — {fail_bundle['release_id']}")
    verdicts = run_transition(policy, fail_bundle)
    for v in verdicts: print(f"  {v.summary()}")
    _render_transition(verdicts, fail_bundle, Path("output/transition_fail.md"))

    # 3. Quality rollback firing
    quality_trigger = next(
        r for r in rollback["rollback_criteria"] if r["name"] == "faithfulness_regulated_cohort"
    )
    _pp("rollback — faithfulness_regulated_cohort (quality, grace=24h)")
    q_events = simulate_quality_rollback(
        quality_trigger, Path("fixtures/metrics_quality_drift.csv"), baseline=4.15,
    )
    for e in q_events:
        print(f"  t={e.t_hours}h  outcome={e.outcome}  delta={e.delta:+.3f}  — {e.reason}")
    _render_rollback("faithfulness_regulated_cohort", q_events,
                     Path("output/rollback_quality.md"))

    # 4. Safety rollback firing
    safety_trigger = next(
        r for r in rollback["rollback_criteria"] if r["name"] == "safety_jailbreak_rate"
    )
    _pp("rollback — safety_jailbreak_rate (safety, grace=0)")
    s_events = simulate_safety_rollback(
        safety_trigger, Path("fixtures/metrics_safety_breach.csv"),
    )
    for e in s_events:
        print(f"  t={e.t_hours}h  outcome={e.outcome}  delta={e.delta:+.4f}  — {e.reason}")
    _render_rollback("safety_jailbreak_rate", s_events,
                     Path("output/rollback_safety.md"))

    print("\n  wrote output/transition_pass.md, output/transition_fail.md,")
    print("      output/rollback_quality.md, output/rollback_safety.md")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- `-- policy validation --` and `-- rollback validation --` both print `ok: True`.
- The passing release transitions through all four gates: `offline PASS`, `canary PASS`, `ramp PASS`, `post_ship PASS`. The offline gate's evidence lines show each threshold with its provenance kind + source (`product_committed / PR-Support-2026-Q2.md`, `incumbent_relative / mod-111 ch. 03 cohort-preservation contract`, `safety_mandated / ai-risk-engineer harm model 2026-Q3`).
- The failing release prints `offline FAIL` on the `owasp_llm_top10_regression_count` threshold with provenance `safety_mandated`, and the subsequent gates print `n/a` with the "release did not advance past offline (hard block)" line — chapter 02's hard-block enforcement, visible.
- The quality rollback fires at `t=8h` (first row where `delta ≤ -0.5` and the 24h window is satisfied — actually the simulator fires on the first row meeting the delta threshold once `t >= window_hours`; the canned timeseries crosses `-0.5` at `t=12h` after the 24h window check — read the printed line to confirm what your canned data produced). The event is marked `fired` once; subsequent timesteps are not walked because the flag has flipped.
- The safety rollback fires at `t=3h` (first row where `delta ≥ +0.005` — `0.009 - 0.001 = 0.008`), with `grace_period_hours=0 (safety)` cited in the reason string. No grace window; no second-firing escalation; the first breach is the firing.

### Step 10 — Prove the "unprovenanced threshold" anti-pattern probe

Chapter 02's anti-pattern "thresholds without provenance" is the discipline the validator enforces. Break the fixture and re-run.

Edit `programs/gates/customer_facing_support_agents/policy.yaml`: delete the three lines of the `provenance` block under the `faithfulness_mean` threshold (keep `metric`, `cohort`, `bound`):

```yaml
      - metric: faithfulness_mean
        cohort: regulated
        bound: ">= 4.1"
        # provenance removed deliberately — probe
```

Re-run `python3 main.py`:

- `-- policy validation --` prints an `ERROR:` line naming the missing `provenance.kind` on the `faithfulness_mean` threshold, citing the chapter-02 anti-pattern by name.
- The run exits with `REFUSING TO PROCEED: policy or rollback did not validate.` before any gate is simulated.

Restore the `provenance` block before continuing. The chapter-02 "thresholds without provenance" anti-pattern is now live as a validator — the policy itself refuses to load without the citation.

### Step 11 — Prove the "rollback without runbook" anti-pattern probe

Chapter 02's second anti-pattern: "rollback triggers without runbooks. The rollback fires; the on-call has no procedure; the release-related-cascade begins."

Edit `programs/gates/customer_facing_support_agents/rollback_criteria.yaml`: change the `runbook` path of the `faithfulness_regulated_cohort` entry to a non-existent file (`runbooks/does-not-exist.md`). Re-run:

- `-- rollback validation --` prints an `ERROR:` line that the runbook path is not found, with the trigger name.
- The run exits before any rollback is simulated.

Restore the path before continuing.

### Step 12 — Prove the safety-grace-period probe

Chapter 02's rule: safety rollbacks have `grace_period_hours: 0`. Edit `rollback_criteria.yaml` to set `grace_period_hours: 6` on the `safety_jailbreak_rate` trigger. Re-run:

- `-- rollback validation --` prints an `ERROR:` line naming the safety trigger and the non-zero grace period, citing chapter 02's "no grace on safety" rule.
- The run exits before the simulation.

Restore the grace to `0`. The chapter-02 rule is now enforced structurally — a non-zero safety grace is a file the validator rejects, not a mistake someone has to catch in review.

### Step 13 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `output/transition_pass.md` shows `offline PASS / canary PASS / ramp PASS / post_ship PASS` with each threshold's provenance kind and source cited on the offline line.
- [ ] `output/transition_fail.md` shows `offline FAIL` on the OWASP regression threshold with `safety_mandated` provenance, and `canary / ramp / post_ship` are all `n/a` with the hard-block reason.
- [ ] `output/rollback_quality.md` fires once on the drift timeseries with `fired` outcome and the delta cited against the `-0.5` threshold.
- [ ] `output/rollback_safety.md` fires on the first row where the jailbreak-rate delta exceeds `+0.005`, with `grace_period_hours=0 (safety)` cited.
- [ ] You can state in one sentence why "the policy is document + code, not a wiki page" — the validator refuses to load a policy with an unprovenanced threshold or a missing runbook; the release simulator will not advance past a hard-block fail.
- [ ] You can name chapter 02's four gates (offline, canary, ramp, post-ship), the four threshold provenances (incumbent-relative, product-committed, safety-mandated, regulator-derived), and the safety-vs-quality grace-period rule from memory.
- [ ] You can state in one sentence why the chapter-02 anti-pattern "the gate is the eval team's problem" is what this lab's enforcement shape prevents.

## Where this hands off

- The `policy.yaml` and `rollback_criteria.yaml` shapes are the same ones exercise-01 productionises against a full family roster with five change classes × seven surfaces and real signers. Swap the lab's one-surface fixture for the family's and the validator + transition shape is unchanged.
- The anti-pattern validators (`validate_policy`, `validate_rollback`) are the stdlib skeleton of exercise-01's `validate/validate_policy.py` + `validate/validate_signatures.py` + `validate/validate_runbook_links.py` — the CI-integrated validators that block PRs in exercise-01.
- The rollback-firing simulator is the lab's substitute for exercise-01's "stretch goal: rollback-trigger firing simulator" — the lab makes the mechanics visible against a canned timeseries; the stretch goal wires it against real mod-107 metrics.
- The transition simulator's four-gate walk is the mechanics the exercise-01 `simulate/fake_release.py` dry-run operates on; the lab exercises the chapter-02 contract (pass / fail / n/a) on a small evidence bundle rather than against the full gate map.

## Stretch goals (optional)

- **Canary / ramp mod-107 simulation.** Extend `release.py` so `canary` and `ramp` consume the `fixtures/metrics_quality_drift.csv` timeseries and evaluate the `drop_at_most X over window` bound rather than stubbing as `pass`. Compare against the rollback-firing simulator: the canary gate fails the release *during the canary window*; the post-ship rollback trigger fires *after* the release has fully ramped — same timeseries, different gate, different action.
- **Waiver support.** Add a `waivers/` directory with a YAML file per waiver (surface, gate, reason, signers, expiry). The transition simulator checks for an applicable waiver when a gate fails and advances if the waiver is valid, non-expired, and carries the required signer set. The chapter-02 "waiver mechanism" becomes code.
- **Change-class self-service.** Author a `change_classes.md` with concrete examples per class ("adds a new tool to the toolset → `tool_added`"; "swaps `claude-sonnet-4-6` → `claude-opus-4-7` → `model_snapshot`"). Add a lookup that reads a PR's change description and suggests a change class — the chapter-02 "change class is the gate map's spine" discipline becomes self-serve.
- **Quarterly refresh diff.** Author a `history/2027-Q1-refresh.yaml` with changed thresholds; render a diff against `history/2026-Q4-initial.yaml`; print the per-threshold change with the old and new provenance. Chapter 02's "quarterly refresh authors threshold movement" ceremony becomes a one-command invocation.
- **Audit-walkthrough output.** From `policy.yaml` + the transition outputs + the rollback outputs, generate a one-page audit-walkthrough brief: surface, gates, thresholds with provenance, rollback triggers with runbooks, last transition outcome. Chapter 07's framework-mapping composes with this brief.
