# lab-03: Framework Mapping — Audit Walkthrough and Residual-Gap Escalation, in Stdlib Python

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 07 of this module.

## Objective

Internalise chapter 07's three load-bearing claims — the **mapping-row shape** (one row per `(artefact, provision)` pair, with evidence shape, residual gap, signers, last-review), the **three escalation shapes** when a residual gap is non-empty (closable-by-eval, closable-by-peer, policy-interpretation-pending), and **the mapping as the primary audit artefact** (not the dashboards) — by building the audit-walkthrough arithmetic in stdlib Python against a canned mapping covering NIST AI RMF, EU AI Act, and ISO/IEC 42001 provisions. You will:

- Load a canned `mapping.yaml` with 10 rows covering NIST AI RMF (Measure + Manage), EU AI Act (Articles 13 / 15 / 72), and ISO/IEC 42001 (Clauses 6 / 8 / 9).
- Author the **reverse index** — `provision → list of artefact rows` — the chapter-07 anti-pattern "mapping by artefact only, not by provision" explicitly guards against.
- Simulate an **audit walkthrough** — the auditor picks a provision (deterministic "random" from a seed so the lab reproduces); the walker opens the row(s); names the artefact file(s) and evidence shape; prints the signer set and the last-review date; names any residual gaps with their escalation shape.
- Author the **residual-gap escalation router** — for every gap, route it to one of three shapes (eval-closable, peer-closable, interpretation-pending) and render a brief per shape.
- Watch three chapter-07 anti-patterns fire: **"mapping without gaps"** (every row claims no gap; the validator warns if the gap-free rate is suspiciously high), **"eval program authors the mapping alone"** (a row without a governance-peer signer fails validation), and **"mapping by artefact only"** (the reverse index surfaces provisions with zero artefact rows — "what evidences MEASURE 2.7?" returns empty).

At the end you will *see* chapter 07's claim "**the mapping is the artefact walked through, not the individual dashboards**" as code — the auditor asks about a provision, the mapping opens, the artefact answers. The chapter-07 "audit walkthrough is a workshop" symptom disappears when the walker runs in one second.

This lab deliberately does **not** duplicate the module's exercises:

- The module's exercises (01–05) each stand up one program artefact (release-gate policy, delegation contracts, build-vs-buy matrix, investment ledger, card-slice generator); none of them authors the framework mapping itself. Chapter 07 is covered in the labs rather than a dedicated exercise — see the README.
- This lab runs on stdlib Python against a **10-row canned mapping** across the three frameworks and a **random-provision audit-walkthrough simulator**. No real auditor, no live framework document, no SDKs. The mechanics of the mapping — reverse index, residual-gap routing, audit walkthrough — are the thing you see.

## Prerequisites

- Chapters 01, 03, and 07 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 07's three frameworks (NIST AI RMF, EU AI Act, ISO/IEC 42001), the mapping-row shape (artefact + provision + evidence shape + residual gap + signers + last review), the three escalation shapes (closable-by-eval, closable-by-peer, policy-interpretation-pending), and the governance-peer co-signer rule fresh in mind.

## Layout you will build

```
mod-112-lab-03/
  programs/framework_mapping/
    customer_facing_support_agents/
      mapping.yaml                  # the canned 10-row mapping
      artefacts/
        release_gate_policy.ref     # stub ref files (lab doesn't need the real content)
        investment_ledger.ref
        card_slice_2026-Q3.ref
        delegation_contracts.ref
        build_vs_buy_matrix.ref
      history/
        2026-Q3-review.md
  mapping.py                        # parse + validate + reverse index
  audit.py                          # audit-walkthrough simulator
  escalation.py                     # residual-gap router
  main.py                           # end-to-end demonstration
  output/
    audit_walkthrough_seed_42.md
    escalation_briefs/
      closable_by_eval.md
      closable_by_peer.md
      interpretation_pending.md
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-112-lab-03/programs/framework_mapping/customer_facing_support_agents/artefacts \
         mod-112-lab-03/programs/framework_mapping/customer_facing_support_agents/history \
         mod-112-lab-03/output/escalation_briefs && cd mod-112-lab-03
```

`.gitignore`:

```gitignore
output/
```

### Step 2 — Seed the canned mapping

Ten rows covering the three frameworks. Three carry a non-empty `residual_gap` (chapter 07's "mapping without gaps" anti-pattern is what happens when this count is zero on a non-trivial program). One row is in `interpretation_pending` state (the governance peer's authorship is open with legal). Dates are stylised.

`programs/framework_mapping/customer_facing_support_agents/mapping.yaml`:

```yaml
family: customer_facing_support_agents
version: 2026-Q3
signers_required: [eval_program_owner, governance_peer]
mapping:
  - artefact: release_gate_policy
    artefact_ref: artefacts/release_gate_policy.ref
    framework: nist_ai_rmf
    provision: MEASURE 2.1
    provision_title: TEVV test sets, metrics, and tools are documented.
    evidence_shape: >
      Policy names eval sets (mod-106 replay bundle references) per gate;
      pins metrics (rubric scores, threshold provenance); references tools
      via the build-vs-buy matrix row.
    residual_gap: none
    signed_by: [eval_program_owner, governance_peer]
    last_review: 2026-09-01

  - artefact: release_gate_policy
    artefact_ref: artefacts/release_gate_policy.ref
    framework: nist_ai_rmf
    provision: MEASURE 2.7
    provision_title: AI system security and resilience are evaluated and documented.
    evidence_shape: >
      Policy names offline gate's mod-108 safety report requirement; canary /
      ramp gates' online safety metric bindings; chapter 05 investment loop
      captures security-relevant regression fixtures.
    residual_gap: none
    signed_by: [eval_program_owner, ai_infra_security, governance_peer]
    last_review: 2026-09-01

  - artefact: investment_ledger
    artefact_ref: artefacts/investment_ledger.ref
    framework: nist_ai_rmf
    provision: MANAGE 4.1
    provision_title: >
      Post-deployment AI system monitoring plans implemented, including
      capture and evaluation of input from users, appeal / override,
      decommissioning, incident response, recovery, change management.
    evidence_shape: >
      Ledger row per P0/P1 incident with three-artefact status; monthly review
      ceremony documented; retrospective enqueue process documented.
    residual_gap: >
      Appeal and override mechanism is currently product-owned; escalate to
      governance peer for policy-level assurance evidence.
    escalation_shape: closable_by_peer
    escalation_contract: ai-governance-analyst
    signed_by: [eval_program_owner, governance_peer]
    last_review: 2026-09-01

  - artefact: card_slice
    artefact_ref: artefacts/card_slice_2026-Q3.ref
    framework: nist_ai_rmf
    provision: MEASURE 3.2
    provision_title: Risk tracking approaches for hard-to-measure AI risks.
    evidence_shape: >
      Card slice §5 (known limitations and mitigations) captures residual risk
      per known failure mode; §7 (recent incident summary) demonstrates
      tracking of realised risks.
    residual_gap: >
      Risks not captured in the ledger (novel harms below the P1 threshold)
      require governance-peer risk register cross-reference.
    escalation_shape: closable_by_peer
    escalation_contract: ai-governance-analyst
    signed_by: [eval_program_owner, governance_peer]
    last_review: 2026-09-01

  - artefact: release_gate_policy
    artefact_ref: artefacts/release_gate_policy.ref
    framework: eu_ai_act
    provision: Article 15
    provision_title: Accuracy, robustness, and cybersecurity.
    evidence_shape: >
      Threshold-provenance clause requires accuracy thresholds be product-
      or regulator-derived; robustness thresholds per cohort (cohort-
      preservation contract, mod-111 ch. 03); cybersecurity from mod-108
      safety report + ai-infra-security delegation contract.
    residual_gap: >
      Article 15's "level of accuracy and relevant accuracy metrics"
      declaration requires per-surface metrics-declaration signed by
      governance peer; pending legal interpretation on which surfaces
      are high-risk under Annex III.
    escalation_shape: interpretation_pending
    escalation_contract: ai-governance-analyst
    signed_by: [eval_program_owner, governance_peer_pending]
    last_review: 2026-09-01

  - artefact: card_slice
    artefact_ref: artefacts/card_slice_2026-Q3.ref
    framework: eu_ai_act
    provision: Article 13
    provision_title: Transparency and provision of information to deployers.
    evidence_shape: >
      Card slice §1 (intended use), §2 (evaluation results), §4 (safety
      evaluation), §6 (monitoring and change process) are the deployer-facing
      sections; the governance peer folds them into the Article 13 technical
      documentation.
    residual_gap: none
    signed_by: [eval_program_owner, governance_peer]
    last_review: 2026-09-01

  - artefact: investment_ledger
    artefact_ref: artefacts/investment_ledger.ref
    framework: eu_ai_act
    provision: Article 72
    provision_title: Post-market monitoring + post-market monitoring plan.
    evidence_shape: >
      Investment ledger IS the post-market monitoring artefact for eval-
      relevant incidents; monthly review ceremony is the monitoring cadence;
      ledger row structure feeds Article 73 serious-incident reporting.
    residual_gap: >
      Written monitoring plan (the Article 72 artefact itself) is authored by
      governance peer; the ledger is referenced from the plan. Eval program
      updates §6 of the card slice with the plan reference once peer lands.
    escalation_shape: closable_by_eval
    escalation_contract: null
    signed_by: [eval_program_owner, governance_peer]
    last_review: 2026-09-01

  - artefact: release_gate_policy + investment_ledger
    artefact_ref: artefacts/release_gate_policy.ref, artefacts/investment_ledger.ref
    framework: iso_iec_42001
    provision: Clause 9.1
    provision_title: Monitoring, measurement, analysis, and evaluation.
    evidence_shape: >
      Release-gate policy defines what is measured (per-gate thresholds);
      the four-gate topology defines when; investment ledger defines the
      analysis-and-improvement cycle (monthly review).
    residual_gap: none
    signed_by: [eval_program_owner, governance_peer]
    last_review: 2026-09-01

  - artefact: delegation_contracts + build_vs_buy_matrix
    artefact_ref: artefacts/delegation_contracts.ref, artefacts/build_vs_buy_matrix.ref
    framework: iso_iec_42001
    provision: Clause 7
    provision_title: Support — resources, competence, awareness, communication.
    evidence_shape: >
      Delegation contracts name peers, cadences, and SLAs; build-vs-buy
      matrix names vendors, costs, operational-maturity axis; together they
      evidence the resource / competence / communication clauses.
    residual_gap: none
    signed_by: [eval_program_owner, governance_peer]
    last_review: 2026-09-01

  - artefact: release_gate_policy
    artefact_ref: artefacts/release_gate_policy.ref
    framework: iso_iec_42001
    provision: Clause 8
    provision_title: Operation — operational planning + control.
    evidence_shape: >
      Release-gate policy IS the operational planning artefact; the release
      runbooks IS the operational control artefact; the waiver / emergency-
      path mechanism covers the controlled-change requirement.
    residual_gap: none
    signed_by: [eval_program_owner, governance_peer]
    last_review: 2026-09-01
```

### Step 3 — Seed the artefact-ref stubs

The lab does not need the real artefacts; chapter 07's audit walkthrough is "the mapping names the artefact and the evidence shape; the artefact answers" — the lab only needs the mapping's half. Create five stub files, one per unique artefact reference:

```bash
for f in release_gate_policy investment_ledger card_slice_2026-Q3 \
         delegation_contracts build_vs_buy_matrix; do
  printf '%s\n' "ref: stub for lab-03 — the real artefact lives in the family's program directory" \
    > programs/framework_mapping/customer_facing_support_agents/artefacts/$f.ref
done
```

### Step 4 — The loader + validators (`mapping.py`)

Three validators enforce chapter 07's disciplines:

1. Every row has the required mapping fields — artefact, provision, evidence_shape, signed_by, last_review.
2. Every row's `signed_by` includes the governance peer (unless the row is in `interpretation_pending` state, in which case `governance_peer_pending` is acceptable).
3. The mapping-wide gap-free rate is not suspiciously high (warning only — chapter 07's "mapping without gaps" is a judgment call, not a validator failure).

```python
# mapping.py
"""Framework mapping — load, validate, reverse-index."""

from __future__ import annotations

from collections import defaultdict
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any


KNOWN_ESCALATION_SHAPES = {"closable_by_eval", "closable_by_peer", "interpretation_pending"}
KNOWN_FRAMEWORKS = {"nist_ai_rmf", "eu_ai_act", "iso_iec_42001"}


# Minimal YAML subset — reused across the lab-03 scripts.

def _parse_scalar(v: str) -> Any:
    v = v.strip()
    if v in ("null", "~"):      return None
    if v in ("true", "True"):   return True
    if v in ("false", "False"): return False
    try:                        return int(v)
    except ValueError:          pass
    try:                        return float(v)
    except ValueError:          pass
    if v.startswith("'") and v.endswith("'"):
        return v[1:-1]
    if v.startswith('"') and v.endswith('"'):
        return v[1:-1]
    if v.startswith("[") and v.endswith("]"):
        inner = v[1:-1].strip()
        return [_parse_scalar(x) for x in inner.split(",")] if inner else []
    return v


def parse_yaml(text: str) -> dict:
    """Supports single-line keys and multiline scalar values via leading '>'
    (folded block scalar — the lab uses this for human-readable evidence
    shapes). Enough for the lab fixture; not a general YAML parser."""
    root: Any = {}
    stack: list[tuple[int, Any, str | None]] = [(-1, root, None)]
    pending_folded: list[tuple[int, Any, str]] | None = None
    buf: list[str] = []

    def _flush_folded() -> None:
        nonlocal pending_folded, buf
        if pending_folded is None:
            return
        _, parent, key = pending_folded[-1]
        parent[key] = " ".join(x.strip() for x in buf if x.strip())
        pending_folded = None
        buf = []

    lines = text.splitlines()
    for raw in lines:
        if not raw.strip() or raw.strip().startswith("#"):
            continue
        indent = len(raw) - len(raw.lstrip(" "))
        line = raw.strip()
        if pending_folded is not None:
            min_indent = pending_folded[0][0] + 2
            if indent >= min_indent:
                buf.append(line)
                continue
            _flush_folded()
        while stack and indent <= stack[-1][0]:
            stack.pop()
        _, parent, parent_key = stack[-1]
        if line.startswith("- "):
            body = line[2:].strip()
            if parent_key is not None and not isinstance(parent[parent_key], list):
                parent[parent_key] = []
            lst = parent[parent_key]
            if ":" in body:
                k, _, v = body.partition(":")
                item: dict = {}
                if v.strip():
                    if v.strip() == ">":
                        item[k.strip()] = ""
                        pending_folded = [(indent, item, k.strip())]
                        buf = []
                    else:
                        item[k.strip()] = _parse_scalar(v)
                lst.append(item)
                stack.append((indent, item, None))
            else:
                lst.append(_parse_scalar(body))
            continue
        if ":" in line:
            k, _, v = line.partition(":")
            k = k.strip()
            v_stripped = v.strip()
            if v_stripped == "":
                parent[k] = {}
                stack.append((indent, parent[k], k))
            elif v_stripped == ">":
                parent[k] = ""
                pending_folded = [(indent, parent, k)]
                buf = []
            else:
                parent[k] = _parse_scalar(v)
    _flush_folded()
    return root


@dataclass
class ValidationReport:
    errors:   list[str] = field(default_factory=list)
    warnings: list[str] = field(default_factory=list)

    @property
    def ok(self) -> bool:
        return not self.errors


REQUIRED_FIELDS = (
    "artefact", "artefact_ref", "framework", "provision",
    "provision_title", "evidence_shape", "residual_gap", "signed_by",
    "last_review",
)


def validate_mapping(mapping: dict) -> ValidationReport:
    report = ValidationReport()
    rows = mapping.get("mapping", []) or []
    required_signer = "governance_peer"
    gap_free = 0
    for i, row in enumerate(rows):
        for f in REQUIRED_FIELDS:
            if f not in row:
                report.errors.append(f"row[{i}] missing required field '{f}'")
        fw = row.get("framework")
        if fw and fw not in KNOWN_FRAMEWORKS:
            report.errors.append(f"row[{i}] unknown framework={fw!r}")
        es = row.get("escalation_shape")
        if es and es not in KNOWN_ESCALATION_SHAPES:
            report.errors.append(
                f"row[{i}] unknown escalation_shape={es!r}; "
                f"expected one of {sorted(KNOWN_ESCALATION_SHAPES)}"
            )
        # Chapter 07 anti-pattern: "eval program authors the mapping alone."
        signers = row.get("signed_by") or []
        has_governance = any(
            s in (required_signer, f"{required_signer}_pending") for s in signers
        )
        if not has_governance:
            report.errors.append(
                f"row[{i}] (provision={row.get('provision')!r}) has no "
                f"{required_signer} signer (chapter 07 anti-pattern: eval "
                f"program authors the mapping alone)"
            )
        # Residual gap present must have escalation_shape.
        rg = row.get("residual_gap") or ""
        if rg and rg != "none":
            if not row.get("escalation_shape"):
                report.errors.append(
                    f"row[{i}] has residual_gap but no escalation_shape"
                )
        else:
            gap_free += 1
    # Chapter 07 anti-pattern: "mapping without gaps" — warning when gap-free
    # rate is suspiciously high.
    if rows and gap_free / len(rows) >= 0.95:
        report.warnings.append(
            f"gap-free rate = {gap_free}/{len(rows)} ({100*gap_free/len(rows):.0f}%); "
            f"chapter 07 anti-pattern 'mapping without gaps' — honest gap "
            f"analysis is unlikely to produce an all-green mapping on a "
            f"non-trivial program."
        )
    return report


def reverse_index(mapping: dict) -> dict[tuple[str, str], list[dict]]:
    """Chapter 07: 'mapping by artefact only, not by provision' is an anti-
    pattern. The reverse index is `provision → [row, ...]`, keyed by
    (framework, provision)."""
    idx: dict[tuple[str, str], list[dict]] = defaultdict(list)
    for row in mapping.get("mapping", []):
        key = (row.get("framework"), row.get("provision"))
        idx[key].append(row)
    return dict(idx)


def frameworks_covered(mapping: dict) -> dict[str, int]:
    """Count rows per framework — for the audit coverage summary."""
    out: dict[str, int] = defaultdict(int)
    for row in mapping.get("mapping", []):
        out[row.get("framework")] += 1
    return dict(out)
```

### Step 5 — The audit-walkthrough simulator (`audit.py`)

Chapter 07: "the auditor picks a framework provision (typically at random from a sample the auditor has pre-chosen); the governance peer opens the mapping row for the provision; the row names the artefact and the evidence shape; the auditor is walked through the artefact; the auditor asks follow-up questions; the artefact answers them (or an escalation is opened if the artefact does not)."

The lab simulates this with a seeded "random" pick — reproducible across runs — and renders the walkthrough as Markdown.

```python
# audit.py
"""Audit-walkthrough simulator — chapter 07.

The auditor picks a provision (seeded random); the walker opens the row; the
row names the artefact, the evidence shape, the signers, and any residual
gap. The walkthrough is a *reading*, not an evidence-hunt."""

from __future__ import annotations

import random
from dataclasses import dataclass


@dataclass
class WalkthroughStep:
    step_num:  int
    text:      str


def pick_provisions(
    mapping: dict, seed: int, n: int,
) -> list[tuple[str, str]]:
    """Deterministic 'random' pick of N distinct (framework, provision) pairs."""
    rng = random.Random(seed)
    pool = sorted({(row["framework"], row["provision"])
                   for row in mapping.get("mapping", [])})
    rng.shuffle(pool)
    return pool[:n]


def walk_provision(
    framework: str, provision: str, rows: list[dict],
) -> list[WalkthroughStep]:
    steps: list[WalkthroughStep] = []
    steps.append(WalkthroughStep(1, (
        f"**Step 1 — Auditor picks provision.** `{framework}` / `{provision}`"
    )))
    if not rows:
        steps.append(WalkthroughStep(2, (
            f"**Step 2 — Walker opens mapping row.** NO ROWS FOUND. "
            f"Audit cannot proceed; gap owner must be named and the mapping "
            f"updated out-of-cadence."
        )))
        return steps
    steps.append(WalkthroughStep(2, (
        f"**Step 2 — Walker opens mapping row.** {len(rows)} row(s) match."
    )))
    for i, row in enumerate(rows, start=1):
        steps.append(WalkthroughStep(2 + i, (
            f"  - **Row {i}**: artefact = `{row['artefact']}` "
            f"(file: `{row['artefact_ref']}`); "
            f"title: {row['provision_title']}"
        )))
        steps.append(WalkthroughStep(2 + i, (
            f"    - Evidence shape: {row['evidence_shape']}"
        )))
        steps.append(WalkthroughStep(2 + i, (
            f"    - Signed by: {', '.join(row.get('signed_by', []))} "
            f"— last review {row.get('last_review')}"
        )))
        rg = row.get("residual_gap") or "none"
        es = row.get("escalation_shape") or "n/a"
        if rg != "none":
            steps.append(WalkthroughStep(2 + i, (
                f"    - **Residual gap** (escalation_shape = `{es}`): {rg}"
            )))
        else:
            steps.append(WalkthroughStep(2 + i, "    - Residual gap: none"))
    last_step = steps[-1].step_num + 1
    all_gaps = [r for r in rows if (r.get("residual_gap") or "none") != "none"]
    if not all_gaps:
        steps.append(WalkthroughStep(last_step, (
            "**Final — Auditor confirmation.** Row(s) answer the provision; "
            "no residual gap. Walkthrough closes on this row."
        )))
    else:
        shapes = sorted({g.get("escalation_shape") for g in all_gaps})
        steps.append(WalkthroughStep(last_step, (
            f"**Final — Auditor follow-up.** Gap present; escalation shape(s) "
            f"= {shapes}. Audit does not block (the gap is *documented*); the "
            f"escalation(s) must be live for the walkthrough to close clean. "
            f"Reference the escalation briefs."
        )))
    return steps


def render_walkthrough(
    mapping: dict, seed: int, n: int,
) -> str:
    from mapping import reverse_index
    idx = reverse_index(mapping)
    picks = pick_provisions(mapping, seed=seed, n=n)
    lines: list[str] = []
    lines.append(f"# Audit walkthrough — seed {seed}, n={n}")
    lines.append("")
    lines.append(f"Family: `{mapping.get('family')}`")
    lines.append(f"Mapping version: `{mapping.get('version')}`")
    lines.append("")
    lines.append(
        "> Chapter 07: *the mapping is the artefact walked through, not the "
        "individual dashboards.* The walkthrough is a *reading*."
    )
    lines.append("")
    for fw, provision in picks:
        lines.append("---")
        lines.append("")
        rows = idx.get((fw, provision), [])
        for step in walk_provision(fw, provision, rows):
            lines.append(step.text)
        lines.append("")
    return "\n".join(lines)
```

### Step 6 — The residual-gap escalation router (`escalation.py`)

Chapter 07 names three escalation shapes and the route to each. The router walks the mapping, groups the gaps by shape, and emits a brief per shape.

```python
# escalation.py
"""Residual-gap escalation router — chapter 07.

Three escalation shapes:
  - closable_by_eval:          the eval program updates its artefact.
  - closable_by_peer:           the eval program escalates via the chapter-03
                                delegation contract; the peer's artefact
                                update closes the gap.
  - interpretation_pending:    the governance peer authors an interpretation
                                or escalates further; the row stays open."""

from __future__ import annotations

from collections import defaultdict


ESCALATION_HEADERS = {
    "closable_by_eval": (
        "Gaps the eval program closes directly (update the artefact; the next "
        "mapping review closes the row)."
    ),
    "closable_by_peer": (
        "Gaps the eval program escalates via the chapter-03 delegation "
        "contract; the peer's artefact update closes the gap."
    ),
    "interpretation_pending": (
        "Gaps the eval program cannot close — governance peer authors the "
        "interpretation or escalates to internal legal / external counsel / "
        "regulator guidance. Row stays open until resolved."
    ),
}


def group_gaps_by_shape(mapping: dict) -> dict[str, list[dict]]:
    grouped: dict[str, list[dict]] = defaultdict(list)
    for row in mapping.get("mapping", []):
        rg = row.get("residual_gap") or "none"
        if rg == "none":
            continue
        shape = row.get("escalation_shape") or "unclassified"
        grouped[shape].append(row)
    return dict(grouped)


def render_brief(shape: str, rows: list[dict]) -> str:
    lines: list[str] = []
    lines.append(f"# Escalation brief — `{shape}`")
    lines.append("")
    lines.append(ESCALATION_HEADERS.get(shape, "Unclassified residual gap."))
    lines.append("")
    if not rows:
        lines.append("_No gaps under this shape._")
        return "\n".join(lines)
    for row in rows:
        lines.append(f"## {row['framework']} / {row['provision']}")
        lines.append("")
        lines.append(f"- artefact: `{row['artefact']}` (`{row['artefact_ref']}`)")
        lines.append(f"- evidence shape: {row['evidence_shape']}")
        lines.append(f"- residual gap: {row['residual_gap']}")
        lines.append(f"- escalation contract: `{row.get('escalation_contract')}`")
        lines.append(f"- signed by: {', '.join(row.get('signed_by', []))}")
        lines.append(f"- last review: {row.get('last_review')}")
        lines.append("")
    return "\n".join(lines)
```

### Step 7 — Wire it together (`main.py`)

```python
# main.py
"""Lab-03 entrypoint.

- Load and validate the mapping.
- Build the reverse index; report framework coverage.
- Run a seeded audit walkthrough across 3 provisions (reproducible).
- Group gaps by escalation shape; render one brief per shape.
"""

from __future__ import annotations

import sys
from pathlib import Path

from audit import render_walkthrough
from escalation import group_gaps_by_shape, render_brief
from mapping import (
    frameworks_covered, parse_yaml, reverse_index, validate_mapping,
)


MAPPING_PATH = Path(
    "programs/framework_mapping/customer_facing_support_agents/mapping.yaml"
)


def _pp(title: str) -> None:
    print(f"\n-- {title} --")


def main() -> int:
    mapping = parse_yaml(MAPPING_PATH.read_text())

    _pp("mapping validation")
    mv = validate_mapping(mapping)
    for e in mv.errors:   print(f"  ERROR: {e}")
    for w in mv.warnings: print(f"  WARN:  {w}")
    print(f"  ok: {mv.ok}")

    if not mv.ok:
        print("\nREFUSING TO PROCEED: mapping did not validate.")
        return 1

    _pp("framework coverage")
    for fw, n in sorted(frameworks_covered(mapping).items()):
        print(f"  {fw:14s}  {n} row(s)")

    _pp("reverse index — first 3 keys")
    idx = reverse_index(mapping)
    for key in list(idx.keys())[:3]:
        print(f"  ({key[0]}, {key[1]}): {len(idx[key])} row(s)")

    _pp("audit walkthrough — seed 42, n=3")
    w_md = render_walkthrough(mapping, seed=42, n=3)
    Path("output/audit_walkthrough_seed_42.md").write_text(w_md)
    print("  wrote output/audit_walkthrough_seed_42.md")

    _pp("residual-gap escalation briefs")
    grouped = group_gaps_by_shape(mapping)
    for shape, rows in grouped.items():
        brief = render_brief(shape, rows)
        outpath = Path(f"output/escalation_briefs/{shape}.md")
        outpath.write_text(brief)
        print(f"  wrote output/escalation_briefs/{shape}.md "
              f"({len(rows)} gap(s))")

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- `-- mapping validation --` prints `ok: True` with no errors and no warnings. All ten rows have the required fields, every row has a governance-peer (or `_pending`) signer, and the gap-free rate (seven of ten = 70 %) is below the 95 % warning threshold.
- `-- framework coverage --` prints `eu_ai_act 3 row(s)`, `iso_iec_42001 3 row(s)`, `nist_ai_rmf 4 row(s)`.
- `-- audit walkthrough --` writes a Markdown file to `output/audit_walkthrough_seed_42.md`. Read it. The walker picks three provisions (deterministic across runs because of the seed), opens the mapping row(s), names the artefact and the evidence shape, and prints the signer set and the last-review date. For provisions with a non-empty residual gap, the walker prints the escalation shape and references the escalation brief. For provisions with no gap, the walker closes the row with "no residual gap; walkthrough closes on this row."
- `-- residual-gap escalation briefs --` writes three files to `output/escalation_briefs/`:
  - `closable_by_eval.md` lists the one gap (the Article 72 row — the eval program updates §6 of the card slice with the governance peer's plan reference when the plan lands).
  - `closable_by_peer.md` lists two gaps (the NIST MANAGE 4.1 "appeal and override" row escalating to `ai-governance-analyst`; the NIST MEASURE 3.2 "risks below P1 threshold" row escalating to `ai-governance-analyst` for the risk-register cross-reference).
  - `interpretation_pending.md` lists one gap (the Article 15 row — pending legal interpretation on Annex III high-risk classification; row signed by `[eval_program_owner, governance_peer_pending]` — the mapping carries the pending state honestly rather than silently signing complete).

### Step 8 — Prove the "mapping without gaps" anti-pattern probe

Chapter 07's "every row claims 'no gap'; the gap column is empty everywhere. Either the program is perfect (unlikely) or the gap analysis was skipped (likely)." The validator emits a warning when the gap-free rate is suspiciously high.

Edit `programs/framework_mapping/customer_facing_support_agents/mapping.yaml`: set every `residual_gap:` field to `none`, and delete the three `escalation_shape:` lines that now have no gap to escalate. Re-run `python3 main.py`:

- `-- mapping validation --` prints `ok: True` **and** a `WARN:` line: "gap-free rate = 10/10 (100 %); chapter 07 anti-pattern 'mapping without gaps' — honest gap analysis is unlikely to produce an all-green mapping on a non-trivial program."
- The escalation briefs all render as empty ("_No gaps under this shape._"). The chapter-07 point — "either the program is perfect or the gap analysis was skipped" — is observable at review time.

Restore the gaps. The chapter-07 discipline is now measurable at the validator level.

### Step 9 — Prove the "eval program authors the mapping alone" anti-pattern probe

Chapter 07: "the governance peer is out of the loop; the peer's interpretation of the framework is not incorporated; the mapping drifts from the peer's actual audit posture. Fix: joint authorship; peer as co-signer."

Edit the mapping: remove `governance_peer` (and `governance_peer_pending`) from the `signed_by` list of two or three rows. Re-run:

- `-- mapping validation --` prints an `ERROR:` line per affected row, naming the provision and citing the chapter-07 anti-pattern by name.
- The run exits with `REFUSING TO PROCEED: mapping did not validate.`

Restore the signers. The chapter-07 "joint authorship" rule is now structural — a row without the governance peer fails to load.

### Step 10 — Prove the "mapping by artefact only, not by provision" anti-pattern probe

Chapter 07: "each artefact is listed with the provisions it touches, but no reverse index. When the auditor asks 'what evidences MEASURE 2.7?' the program cannot answer without walking every artefact. Fix: the mapping is a per-provision index."

Edit `main.py` temporarily to add a lookup for a provision that is *not* in the mapping — say, `nist_ai_rmf / MEASURE 4.1` (the "feedback about efficacy of measurement" provision; the canned mapping doesn't cover it). Add this block after the walkthrough:

```python
    missing = ("nist_ai_rmf", "MEASURE 4.1")
    _pp(f"audit walkthrough — missing provision probe")
    from audit import walk_provision
    steps = walk_provision(missing[0], missing[1], idx.get(missing, []))
    for s in steps:
        print(f"  {s.text}")
```

Re-run. The walker prints:

- Step 1: "Auditor picks provision. `nist_ai_rmf` / `MEASURE 4.1`"
- Step 2: "Walker opens mapping row. **NO ROWS FOUND.** Audit cannot proceed; gap owner must be named and the mapping updated out-of-cadence."

The reverse-index is what makes this surface in one line. Without it, the chapter-07 "evidence-hunt" is what the auditor gets. Revert the main.py edit.

### Step 11 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `output/audit_walkthrough_seed_42.md` renders chapter 07's walkthrough shape: auditor picks provision → walker opens row → row names artefact + evidence shape + signers + last review → row names gap and escalation shape (or confirms no gap).
- [ ] `output/escalation_briefs/closable_by_eval.md`, `closable_by_peer.md`, and `interpretation_pending.md` each render with their correct subset of rows; every brief names the escalation contract (for peer-closable gaps) or the interpretation-pending signer state (for pending gaps).
- [ ] The validator refuses a mapping without governance-peer co-signers; warns on a suspiciously gap-free mapping; and the walker surfaces missing-provision rows in one line via the reverse index.
- [ ] You can state in one sentence why "the mapping is the primary audit artefact" and why handing the auditor a dashboard tour is chapter 07's "audit walkthrough is a workshop" symptom.
- [ ] You can name chapter 07's three escalation shapes (closable-by-eval, closable-by-peer, policy-interpretation-pending), the four frameworks in scope mentioned in the module's learning objectives (NIST AI RMF including the Generative AI Profile; EU AI Act with high-risk and GPAI obligations; ISO/IEC 42001), and the governance-peer co-signer rule from memory.
- [ ] You can state in one sentence why "the eval program does not own framework compliance; it owns the framework mapping" is the chapter 07 boundary — compliance stance is governance-peer-owned; the mapping is the eval program's contribution.

## Where this hands off

- The `mapping.yaml` shape is the one a mature program's framework mapping takes — one row per `(artefact, provision)` pair, with the evidence shape, residual gap, escalation shape, signers, and last-review date. The lab's 10 rows are a slice of the full mapping a family would carry; chapter 07's "the full mapping is longer than any single chapter can list" is why the lab is small enough to run end-to-end in one session.
- The audit-walkthrough simulator is the mechanics chapter 07 names verbatim — "the auditor picks a framework provision; the mapping opens the row; the row names the artefact and the evidence shape; the auditor is walked through the artefact." The lab renders it as Markdown; a production program walks it against a real auditor with the governance peer leading.
- The residual-gap escalation router is the chapter-07 "escalation shape when the mapping surfaces a gap" rendered as one brief per shape. The chapter-03 delegation contracts (exercise-02) are where the `closable_by_peer` briefs land as tickets; the chapter-07 mapping is where they land as rows.
- The quarterly mapping review is the chapter-07 ceremony — "every row reviewed against the current framework language; residual gaps re-assessed; provisions re-mapped if the framework text has changed" — that the `history/2026-Q3-review.md` file is a stub for. A production program authors a `history/<Q>-review.md` per quarter with the diff; the lab's history directory is scaffolding for that cadence.
- The mapping binds every prior program artefact — release-gate policy (chapters 02 + exercise-01), delegation contracts (chapter 03 + exercise-02), build-vs-buy matrix (chapter 04 + exercise-03), investment ledger (chapter 05 + exercise-04 + lab-02), card slice (chapter 06 + exercise-05) — to a framework provision. The lab is the composition step that turns the program's load-bearing surfaces into an audit-walkthrough artefact.

## Stretch goals (optional)

- **Generative AI Profile rows.** Add rows for the NIST AI RMF Generative AI Profile actions (`MS-2.6-004`, `MG-4.1-002`, `MP-4.1-005`) chapter 07 references. The lab's fixture covers the base functions only; the profile layers on top. Re-run the walkthrough and the escalation briefs with the GenAI-specific rows included.
- **GPAI provider obligation rows.** For orgs providing general-purpose AI models on the EU market, add rows for EU AI Act Articles 53 and 55 that bind to the `model-evaluation-engineer` peer's capability-profile + the risk-eng peer's adversarial-testing. The rows will have `escalation_shape: closable_by_peer` with `escalation_contract: model-evaluation-engineer` or `ai-risk-engineer`.
- **Mapping diff.** Author a `2026-Q4-review.md` with changed rows (threshold renamed; residual gap closed; signer rotated); render a diff against the `2026-Q3` version with per-row commentary. The chapter-07 quarterly refresh becomes a one-command invocation.
- **Framework-refresh-trigger lint.** Add a lint that reads a stub `framework_refreshes.yaml` (NIST Playbook update dates; EU AI Act delegated act dates; ISO amendment dates) and flags any mapping row whose `last_review` is older than the most recent refresh for that framework. Chapter 07's "framework-refresh tracking" becomes observable.
- **Audit-sample strategy.** Add a sampling strategy for the audit walkthrough — "cover every framework; cover both gap-free and gapped rows; cover each escalation shape at least once." The walker picks a stratified sample per the strategy rather than a seeded random sample. A real auditor often brings their own sample; this stretch models what the program's *own* self-audit sample looks like.
- **Card-slice §8 generator.** From the mapping, emit the chapter-06 card-slice §8 (reproducibility artefacts) section as Markdown. Each mapping row becomes a pointer — "the Article 15 evidence lives in `programs/gates/<family>/policy.yaml` under the `faithfulness` threshold." Chapter 06's "the slice is always generated, never hand-authored" composes with chapter 07's mapping as a shared source.
