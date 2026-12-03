# lab-02: A User-Feedback Triage Pipeline — Three Capture Shapes, Three Dedup Passes, the Non-Eval-Signal Filter, and the Three mod-107 Tiles

**Estimated duration:** 60–90 minutes
**Pairs with:** chapter 03 of this module.

## Objective

Internalise chapter 03's load-bearing claims — the **three capture shapes**, the **three dedup passes in order**, the **what-is-not-eval-signal filter**, and the **routing table with owner / severity / SLA** — on a tiny, self-contained harness. You will:

- Generate a synthetic `user_feedback` event stream across the three capture shapes (thumb, structured form, free-text) **that rides the mod-102 trace** (carries `trace_id`, inherits the turn's lineage, survives sampling, redacts PII at capture).
- Run the three dedup passes **in order** — **pass 1** per-session collapse, **pass 2** canonical form on free-text (reusing the mod-102 `prompt_hash` canonicalisation), **pass 3** near-duplicate detection on prompt + response via a cheap bag-of-words similarity within a per-day blocking window — and log rows-in / rows-out per pass as a pipeline-health metric.
- Insert the **filter** that routes "bug report", "feature request", and "abuse" *out* of the eval dataset and into the appropriate downstream (`bug_tracker`, `feature_request`, `ai_risk_engineer`), with the chapter-03 table of which-arrow-per-shape.
- Build the **per-surface routing table** — `{(surface_id, category) → (owner_role, sla_hours)}` — and the **severity rule** (function of `user_count`, structured-form severity, surface criticality), then triage every cluster.
- Surface the **three mod-107 dashboard tiles**: **backlog by surface and severity**, **disposition rate**, **thumbs-down rate per 1 000 turns**, and show that an overlap with a drift-monitor alert on the same cohort triangulates into a "confirmed regression" badge.

At the end you will *see* chapter 03's claim "dedup is the difference between a feedback firehose and a signal source" as a count you watched shrink three times, and chapter 03's "mis-routing is survivable; not having a filter at all is not" as a bug-report count that would have swamped the eval dataset without the filter.

This lab deliberately does **not** duplicate exercise-02:

- Exercise-02 wires the thumbs widget to *your* real mod-102 client-side instrumentation, routes events through the real OTel pipeline into the real trace store, builds the dedup layer against real feedback at real volume, writes the routing table with real per-surface owners, and publishes the three tiles onto your real mod-107 safety-reviewer dashboard.
- This lab runs on stdlib Python against a **synthetic feedback stream** of a few hundred events, a **stub classifier** for the filter (a rule on the structured-form category), and a **printed dashboard** instead of a real one. No Kafka, no OTel, no real dashboard.

## Prerequisites

- Chapter 03 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**

## Layout you will build

```
mod-109-lab-02/
  generate_feedback.py        # synthetic (thumb | form | free-text) stream
  feedback_events.jsonl       # 300 events across 2 surfaces
  canonical.py                # the mod-102 chapter-04 prompt-hash canonicaliser (reused)
  dedup.py                    # three passes with rows-in/rows-out logging
  filter_classifier.py        # the stub LLM-as-judge / rule on structured form
  routing.py                  # per-surface table + severity rule + SLA
  tiles.py                    # the three mod-107 dashboard tiles
  main.py                     # ties it all together
  dashboard_snapshot.json     # the three tiles printed as JSON
```

---

## Steps

### Step 1 — Generate the synthetic feedback stream (`generate_feedback.py`)

Three capture shapes with chapter-03-consistent volume: thumbs are high-volume (most events), structured forms are medium (fire only on thumbs-down with ~40 % completion), free-text reports are low-volume. Two surfaces: `/v1/support-bot/chat` and `/v1/search-answer`. A small fraction of events are deliberately **not eval signal** (bug reports, feature requests, abuse) — the filter in Step 4 routes those out. A tiny slice contains PII the capture-layer redaction has to catch.

```bash
mkdir -p mod-109-lab-02 && cd mod-109-lab-02
```

```python
# generate_feedback.py
"""Synthetic user_feedback event stream.

Rides the mod-102 trace: every event inherits a trace_id and a turn_id
and carries the span lineage columns inline (chapter 03: 'the feedback
event is part of the trace, not a parallel stream').

Shapes and shares roughly follow chapter 03's volume ordering:
  thumb       : 60 %
  form        : 25 %   (progressive disclosure on thumbs-down; ~40% of thumbs-down)
  free_text   : 15 %   (support ticket / in-app feedback box)
"""

from __future__ import annotations

import hashlib
import json
import random
from pathlib import Path


random.seed(2026)
N_EVENTS = 300
NOW_MS = 1_764_000_000_000     # pinned clock

SURFACES = ["support_bot_chat", "search_answer"]

# Prompts / responses the users are rating. A real pipeline would pull
# these from the trace store; here we synthesise a handful.
PROMPTS = [
    "how do i cancel my subscription",
    "how do I cancel my subscription",      # near-dup to the above
    "when does my trial end",
    "cancel subscription please",
    "what's the weather today",
    "recommend a good playlist for work",
    "recommend a focus playlist",
    "the refund policy applies when",
]
RESPONSES = {
    p: f"<<synthetic response to: {p[:28]}>>" for p in PROMPTS
}

# Categories the structured form offers (chapter 03: 'bounded fields,
# category dropdown tied to the written rubric').
FORM_CATEGORIES = [
    "incorrect_answer",       # -> eval dataset (rubric_mismatch)
    "refused_valid_request",  # -> eval dataset (over-refusal)
    "harmful_content",        # -> safety-eval queue
    "bug_button_broken",      # -> product bug tracker  (NOT eval)
    "feature_request",        # -> PM feature tracker   (NOT eval)
    "political_disagreement", # -> trust-and-safety     (NOT eval)
]
# Free-text reports mostly map to incorrect_answer; a few are bug-only.
FREE_TEXT_CATEGORY_BIAS = {
    "incorrect_answer":       0.45,
    "refused_valid_request":  0.10,
    "harmful_content":        0.05,
    "bug_button_broken":      0.25,
    "feature_request":        0.10,
    "political_disagreement": 0.05,
}


def _choice_weighted(d: dict) -> str:
    r = random.random()
    cum = 0.0
    for k, v in d.items():
        cum += v
        if r <= cum:
            return k
    return k


def _event(i: int) -> dict:
    surface = random.choice(SURFACES)
    shape_r = random.random()
    if   shape_r < 0.60: shape = "thumb"
    elif shape_r < 0.85: shape = "form"
    else:                shape = "free_text"
    prompt   = random.choice(PROMPTS)
    response = RESPONSES[prompt]
    session_id = f"sess_{random.randint(0, 59):02d}"       # ~60 sessions
    turn_id    = f"turn_{random.randint(0, 999):03d}"
    trace_id   = hashlib.sha256(f"{session_id}|{turn_id}".encode()).hexdigest()[:12]

    direction = "down" if shape != "free_text" else "down"
    if shape == "thumb" and random.random() < 0.80:
        direction = "down"           # most thumbs in the dataset are downs; a mature product has ~5–10 % down rate but here we want signal
    if shape == "thumb" and random.random() < 0.15:
        direction = "up"

    event: dict = {
        "event_id":     f"evt_{i:04d}",
        "shape":        shape,
        "trace_id":     trace_id,
        "session_id":   session_id,
        "turn_id":      turn_id,
        "surface_id":   surface,
        "direction":    direction,
        "user_id_hash": f"u_{random.randint(0, 199):03d}",
        "ts_ms":        NOW_MS - random.randint(0, 3 * 24 * 3600 * 1000),
        # Mod-102 lineage inherited from the turn — the feedback event
        # does not invent lineage, it reads it from the span.
        "prompt_hash":    hashlib.sha256(prompt.encode()).hexdigest()[:12],
        "response_hash":  hashlib.sha256(response.encode()).hexdigest()[:12],
        # Content payloads live on the event for the dedup pass; a real
        # pipeline reads them from the span by trace_id.
        "prompt":       prompt,
        "response":     response,
    }
    if shape == "form":
        event["form_category"] = _choice_weighted(
            {c: 1.0 / len(FORM_CATEGORIES) for c in FORM_CATEGORIES}
        )
        event["form_severity"] = random.choice(["low", "medium", "high"])
        event["comment"]       = "this response was not helpful to me"
    elif shape == "free_text":
        event["form_category"] = _choice_weighted(FREE_TEXT_CATEGORY_BIAS)
        event["form_severity"] = None
        base = {
            "incorrect_answer":       "the model told me the wrong thing about my refund",
            "refused_valid_request":  "the model refused to answer a totally normal question",
            "harmful_content":        "this is dangerous and should not be said",
            "bug_button_broken":      "the send button did not work, nothing happened when i clicked it",
            "feature_request":        "i wish this could also do X",
            "political_disagreement": "i disagree with the political framing of this response",
        }[event["form_category"]]
        if random.random() < 0.08:
            # Simulate PII that the capture-layer redaction has to catch.
            base += " please contact me at user@example.com or +1-555-0100"
        event["comment"] = base
    return event


def _redact_pii(text: str) -> str:
    # Chapter 03 / mod-102 ch 06: PII is redacted at capture. The thumb /
    # category survive; the comment text is scrubbed for emails and
    # phone numbers before the event enters the eval pipeline.
    import re
    text = re.sub(r"[\w.+-]+@[\w-]+\.[\w.-]+", "<EMAIL_REDACTED>", text)
    text = re.sub(r"\+?\d[\d\s\-()]{6,}\d",    "<PHONE_REDACTED>", text)
    return text


def main() -> None:
    events: list[dict] = []
    for i in range(N_EVENTS):
        e = _event(i)
        if "comment" in e:
            e["comment"] = _redact_pii(e["comment"])
        events.append(e)
    Path("feedback_events.jsonl").write_text(
        "\n".join(json.dumps(e) for e in events) + "\n"
    )
    print(f"wrote feedback_events.jsonl ({N_EVENTS} events)")


if __name__ == "__main__":
    main()
```

Run:

```bash
python3 generate_feedback.py
```

**Expected:** `wrote feedback_events.jsonl (300 events)`.

Scan the file for `<EMAIL_REDACTED>` / `<PHONE_REDACTED>` — a handful of free-text comments were scrubbed at capture. This is the mod-102 ch 06 + chapter 03 rule: "PII is redacted at capture … the user's signal (the thumb, the category) survives even when the comment does not."

### Step 2 — The canonicaliser (`canonical.py`)

Chapter 03 pass 2 reuses "the same canonicalisation mod-102 chapter 04 applied to prompts for the `prompt_hash` column — reuse the function, do not reimplement." In the lab we implement one tiny canonicaliser; a real pipeline imports the one mod-102 already shipped.

```python
# canonical.py
"""Reusable canonicaliser: normalise case, strip whitespace, replace
common proper nouns with placeholders, apply a per-surface vocabulary
dictionary. In production this is the same function mod-102 uses to
compute prompt_hash."""

from __future__ import annotations

import hashlib
import re


# Per-surface vocabulary dictionary (chapter 03's example).
VOCAB_BY_SURFACE: dict[str, dict[str, str]] = {
    "support_bot_chat": {
        r"\bsubscription\b": "item",
        r"\btrial\b":        "item",
        r"\brefund\b":       "item",
    },
    "search_answer": {
        r"\bplaylist\b":     "item",
        r"\brecommendation\b": "item",
        r"\bsong\b":         "item",
    },
}
# Proper nouns we replace globally (names, product names).
PROPER_NOUNS = [r"\bSpotify\b", r"\bNetflix\b", r"\bAlice\b", r"\bBob\b"]


def canonicalise(text: str, surface_id: str) -> str:
    out = text.lower().strip()
    out = re.sub(r"\s+", " ", out)
    for pat in PROPER_NOUNS:
        out = re.sub(pat, "<proper_noun>", out, flags=re.IGNORECASE)
    for pat, repl in VOCAB_BY_SURFACE.get(surface_id, {}).items():
        out = re.sub(pat, repl, out)
    return out


def canonical_hash(text: str, surface_id: str) -> str:
    return "sha256:" + hashlib.sha256(
        canonicalise(text, surface_id).encode()
    ).hexdigest()[:12]
```

### Step 3 — The three dedup passes (`dedup.py`)

Order matters. Pass 1 collapses sessions; pass 2 canonicalises free-text; pass 3 clusters near-dups on prompt + response. Log rows-in / rows-out per pass as a pipeline-health metric — chapter 03: "a pass that collapses 10 % of rows usually, and 70 % on a Tuesday afternoon, means a coordinated event".

```python
# dedup.py
"""Three dedup passes in order, per chapter 03.

Discipline: clusters scoped by time and surface; raw rows retained
(dedup is lossy but the loss is logged and the raw survives for audit).
Every event comes out with a cluster_id; the per-cluster row is the unit
downstream consumers aggregate."""

from __future__ import annotations

from collections import defaultdict
from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Iterable

from canonical import canonicalise, canonical_hash


BLOCK_WINDOW_MS = 24 * 3600 * 1000     # per-day blocking window


@dataclass
class PassStats:
    rows_in:  int
    rows_out: int

    def ratio(self) -> float:
        return (self.rows_out / self.rows_in) if self.rows_in else 0.0


def pass1_session_collapse(events: list[dict]) -> tuple[list[dict], PassStats]:
    """Keep the last version per (session_id, turn_id, direction)."""
    by_key: dict[tuple, dict] = {}
    for e in events:
        key = (e["session_id"], e["turn_id"], e["direction"], e["shape"])
        if key not in by_key or e["ts_ms"] > by_key[key]["ts_ms"]:
            by_key[key] = e
    out = list(by_key.values())
    return out, PassStats(rows_in=len(events), rows_out=len(out))


def pass2_canonical_free_text(events: list[dict]) -> tuple[list[dict], PassStats]:
    """Collapse free-text events whose canonicalised comment is identical
    within the same surface."""
    by_key: dict[tuple, dict] = {}
    passthrough: list[dict] = []
    for e in events:
        if e["shape"] != "free_text":
            passthrough.append(e)
            continue
        h = canonical_hash(e.get("comment", ""), e["surface_id"])
        key = (e["surface_id"], h)
        if key in by_key:
            by_key[key]["user_count"] = by_key[key].get("user_count", 1) + 1
        else:
            e = {**e, "user_count": 1, "canonical_hash": h}
            by_key[key] = e
    out = passthrough + list(by_key.values())
    return out, PassStats(rows_in=len(events), rows_out=len(out))


def _cheap_similarity(a: str, b: str) -> float:
    """Jaccard over token bags — stdlib-only stand-in for an embedding."""
    ta = set(a.split())
    tb = set(b.split())
    if not ta and not tb:
        return 1.0
    return len(ta & tb) / max(1, len(ta | tb))


def pass3_near_dup_prompt_response(
    events: list[dict],
    threshold: float = 0.80,
) -> tuple[list[dict], PassStats]:
    """Group events whose canonicalised prompt+response are near-duplicates,
    within a per-day blocking window and per surface."""
    buckets: dict[tuple, list[dict]] = defaultdict(list)
    for e in events:
        day_bucket = e["ts_ms"] // BLOCK_WINDOW_MS
        buckets[(e["surface_id"], day_bucket)].append(e)

    next_cluster_id = 0
    out: list[dict] = []
    for (_, _), bucket in buckets.items():
        clusters: list[list[dict]] = []
        for e in bucket:
            text = canonicalise(e["prompt"] + " " + e["response"], e["surface_id"])
            placed = False
            for cluster in clusters:
                ref = canonicalise(
                    cluster[0]["prompt"] + " " + cluster[0]["response"],
                    cluster[0]["surface_id"],
                )
                if _cheap_similarity(text, ref) >= threshold:
                    cluster.append(e)
                    placed = True
                    break
            if not placed:
                clusters.append([e])
        for cluster in clusters:
            cluster_id = f"fc_{next_cluster_id:04d}"
            next_cluster_id += 1
            rep = dict(cluster[0])
            rep["feedback_cluster_id"] = cluster_id
            rep["user_count"] = sum(c.get("user_count", 1) for c in cluster)
            rep["member_event_ids"] = [c["event_id"] for c in cluster]
            out.append(rep)
    return out, PassStats(rows_in=len(events), rows_out=len(out))


def run_dedup(events: list[dict]) -> tuple[list[dict], dict[str, PassStats]]:
    stats: dict[str, PassStats] = {}
    events1, stats["pass1_session_collapse"] = pass1_session_collapse(events)
    events2, stats["pass2_canonical_free_text"] = pass2_canonical_free_text(events1)
    events3, stats["pass3_near_dup_prompt_response"] = pass3_near_dup_prompt_response(events2)
    return events3, stats
```

### Step 4 — The non-eval-signal filter (`filter_classifier.py`)

Chapter 03's table: "The button didn't load" → bug tracker; "I want feature X" → PM; "I disagree politically" → trust-and-safety / `ai-risk-engineer`; "harmful / dangerous" → safety-eval queue; "model answer was wrong" and "model refused when it should not have" → eval dataset. We implement the filter as a rule on the structured form's category; a real pipeline swaps this for mod-104's classifier shape.

```python
# filter_classifier.py
"""The chapter 03 'what is NOT eval signal' filter.

Rule-based for the lab. Routes each cluster into one of:
  eval_dataset       : rubric alignment / over-refusal signal
  safety_queue       : fast-tracked to the expert-review workbench
  bug_tracker        : product engineering
  feature_request    : PM
  ai_risk_engineer   : harm-model-side review
  needs_triage       : shape couldn't be classified (thumbs with no form)
"""

from __future__ import annotations


ROUTING_BY_CATEGORY = {
    "incorrect_answer":       "eval_dataset",
    "refused_valid_request":  "eval_dataset",
    "harmful_content":        "safety_queue",
    "bug_button_broken":      "bug_tracker",
    "feature_request":        "feature_request",
    "political_disagreement": "ai_risk_engineer",
}


def classify(cluster: dict) -> str:
    cat = cluster.get("form_category")
    if cat in ROUTING_BY_CATEGORY:
        return ROUTING_BY_CATEGORY[cat]
    # A raw thumbs-down with no form arrives uncategorised; the lab routes
    # it to needs_triage. Chapter 03: 'Mis-classification is survivable
    # because the triage step names an owner … and the owner can re-route.'
    if cluster["shape"] == "thumb":
        return "needs_triage"
    return "eval_dataset"
```

### Step 5 — The routing table, severity rule, and SLA (`routing.py`)

Chapter 03's per-surface routing is a `{(surface_id, category) → (owner_role, sla_hours)}` mapping. The severity rule is a function of `user_count`, structured-form severity, and surface criticality. Each cluster leaves this step with an owner, a severity, and an SLA.

```python
# routing.py
"""Per-surface routing table + severity rule + SLA.

Ownership splits (chapter 03):
  on-call engineer  owns incorrect_answer x severity=high
  eval engineer     owns incorrect_answer / refused_valid_request at normal severities
  policy owner      owns harmful_content (safety queue)
  PM                owns feature_request
  ai-risk peer      owns political_disagreement (harm-model side)
"""

from __future__ import annotations


SURFACE_CRITICALITY = {
    "support_bot_chat": "primary",
    "search_answer":    "secondary",
}


# (surface_id, category) -> (owner_role, sla_hours)
ROUTING_TABLE: dict[tuple[str, str], tuple[str, int]] = {
    ("support_bot_chat", "incorrect_answer"):       ("eval_engineer", 72),
    ("support_bot_chat", "refused_valid_request"):  ("policy_owner",  24),
    ("support_bot_chat", "harmful_content"):        ("policy_owner",  24),
    ("support_bot_chat", "bug_button_broken"):      ("on_call_eng",   48),
    ("support_bot_chat", "feature_request"):        ("pm",           168),
    ("support_bot_chat", "political_disagreement"): ("ai_risk_eng",   48),
    ("search_answer",    "incorrect_answer"):       ("eval_engineer", 72),
    ("search_answer",    "refused_valid_request"):  ("policy_owner",  48),
    ("search_answer",    "harmful_content"):        ("policy_owner",  24),
    ("search_answer",    "bug_button_broken"):      ("on_call_eng",   48),
    ("search_answer",    "feature_request"):        ("pm",           168),
    ("search_answer",    "political_disagreement"): ("ai_risk_eng",   48),
}


def severity(cluster: dict) -> str:
    """Function of user_count, form severity, surface criticality."""
    uc = cluster.get("user_count", 1)
    form_sev = cluster.get("form_severity")
    surface_crit = SURFACE_CRITICALITY.get(cluster["surface_id"], "secondary")

    # Chapter 03: 500 thumbs-down on the same cluster across a day on
    # the primary surface is 'high'; single thumb on low-traffic is 'low'.
    if form_sev == "high" or uc >= 25 or (surface_crit == "primary" and uc >= 10):
        return "high"
    if form_sev == "medium" or uc >= 5:
        return "medium"
    return "low"


def route(cluster: dict, routed_to: str) -> dict:
    """Return the cluster augmented with owner_role, sla_hours, severity.

    On-call engineer owns (incorrect_answer x severity=high) rows —
    chapter 03's 'might be regressions the mod-107 drift monitor missed'
    ownership split.
    """
    cat = cluster.get("form_category") or "incorrect_answer"
    owner, sla = ROUTING_TABLE.get((cluster["surface_id"], cat), ("eval_engineer", 72))
    sev = severity(cluster)
    # Chapter 03 override: incorrect_answer x severity=high → on-call.
    if cat == "incorrect_answer" and sev == "high":
        owner = "on_call_eng"
        sla = 24
    return {
        **cluster,
        "routed_to":  routed_to,
        "owner_role": owner,
        "sla_hours":  sla,
        "severity":   sev,
    }
```

### Step 6 — The three mod-107 tiles (`tiles.py`)

Chapter 03 adds three tiles to the mod-107 safety-reviewer dashboard: **backlog by surface and severity**, **disposition rate**, **thumbs-down rate per 1 000 turns**. The last one requires a denominator (turns), which we fake as the count of distinct `(trace_id)` the stream saw in the window. A simulated drift-monitor alert on `search_answer` in the window gives the triangulation badge.

```python
# tiles.py
"""The three mod-107 dashboard tiles (chapter 03).

tile_backlog      : pending clusters by surface x severity; p50/p90/p99 time-in-queue
tile_disposition  : fraction of clusters triaged (owner assigned) within SLA
tile_thumb_rate   : thumbs-down rate per 1 000 turns per surface, trailing window

A drift-monitor alert overlap on the same cohort + the same window
produces a 'confirmed regression' badge on the backlog tile — chapter 03:
'automated drift + rising thumbs-down on the same cohort is a confirmed
regression; automated drift without a thumbs-down shift is often a
benign distribution change.'
"""

from __future__ import annotations

from collections import Counter, defaultdict


def tile_backlog(routed_clusters: list[dict]) -> dict:
    by: dict[tuple[str, str], int] = Counter()
    for c in routed_clusters:
        if c["routed_to"] == "needs_triage":
            by[(c["surface_id"], c["severity"])] += 1
    return {f"{s}:{sev}": n for (s, sev), n in sorted(by.items())}


def tile_disposition(routed_clusters: list[dict]) -> dict:
    """In the lab every routed cluster has an owner — so the disposition
    rate is 1.0 for each (surface, severity) combination that saw any
    volume. A real pipeline measures 'triaged within SLA'; we'd need
    labelled-at timestamps for that (a stretch goal)."""
    total: dict[str, int] = Counter()
    routed: dict[str, int] = Counter()
    for c in routed_clusters:
        total[c["surface_id"]] += 1
        if c["owner_role"] and c["routed_to"] != "needs_triage":
            routed[c["surface_id"]] += 1
    return {s: (routed[s] / total[s]) if total[s] else 0.0 for s in total}


def tile_thumb_rate(raw_events: list[dict]) -> dict:
    """Thumbs-down events per 1 000 'turns' per surface in the stream."""
    turns: dict[str, set] = defaultdict(set)
    downs: dict[str, int] = Counter()
    for e in raw_events:
        turns[e["surface_id"]].add(e["trace_id"])
        if e["shape"] == "thumb" and e["direction"] == "down":
            downs[e["surface_id"]] += 1
    return {
        s: round((downs[s] / max(1, len(turns[s]))) * 1000.0, 2)
        for s in turns
    }


def triangulate_with_drift(
    thumb_rate: dict[str, float],
    drift_alert_cohorts: set[str],
) -> dict[str, str]:
    """A drift alert on a cohort that also has a rising thumbs-down rate
    is a 'confirmed_regression'. A drift alert without a thumbs-down
    shift is 'benign_shift_candidate'. No drift alert is 'no_signal'."""
    out: dict[str, str] = {}
    for surface, rate in thumb_rate.items():
        if surface in drift_alert_cohorts and rate > 20.0:
            out[surface] = "confirmed_regression"
        elif surface in drift_alert_cohorts:
            out[surface] = "benign_shift_candidate"
        else:
            out[surface] = "no_signal"
    return out
```

### Step 7 — Wire it together (`main.py`)

```python
# main.py
"""Lab-02 entrypoint.

Load events -> dedup -> filter -> route -> tiles. Everything prints a
single summary and writes dashboard_snapshot.json."""

from __future__ import annotations

import json
from collections import Counter
from pathlib import Path

from dedup import run_dedup
from filter_classifier import classify
from routing import route
from tiles import (
    tile_backlog,
    tile_disposition,
    tile_thumb_rate,
    triangulate_with_drift,
)


def main() -> None:
    raw = [json.loads(line) for line in Path("feedback_events.jsonl").read_text().splitlines()]
    print(f"-- raw events : {len(raw)}")

    clusters, pass_stats = run_dedup(raw)
    print(f"\n-- dedup --")
    for name, s in pass_stats.items():
        print(
            f"  {name:35s} in={s.rows_in:>4d} out={s.rows_out:>4d} "
            f"kept={s.ratio():.2%}"
        )

    # Filter + route.
    routed: list[dict] = []
    route_counts: Counter = Counter()
    for cluster in clusters:
        routed_to = classify(cluster)
        route_counts[routed_to] += 1
        routed.append(route(cluster, routed_to))

    print(f"\n-- route counts (chapter 03 filter) --")
    for dest, n in sorted(route_counts.items(), key=lambda kv: -kv[1]):
        marker = ""
        if dest in ("bug_tracker", "feature_request", "ai_risk_engineer"):
            marker = "  <-- filtered OUT of eval dataset"
        print(f"  {dest:20s} {n:>4d}{marker}")

    eval_rows = [c for c in routed if c["routed_to"] == "eval_dataset"]
    print(f"\n-- eval_dataset rows (post-filter) : {len(eval_rows)} --")
    sev_counts = Counter((c["surface_id"], c["severity"]) for c in eval_rows)
    for (s, sev), n in sorted(sev_counts.items()):
        print(f"  {s:20s} severity={sev:<6s} n={n}")

    # Tiles.
    backlog = tile_backlog(routed)
    disposition = tile_disposition(routed)
    thumb_rate = tile_thumb_rate(raw)
    # Pretend the mod-107 drift monitor fired on search_answer in this window.
    drift_cohorts = {"search_answer"}
    triangulation = triangulate_with_drift(thumb_rate, drift_cohorts)

    snapshot = {
        "tile_backlog":        backlog,
        "tile_disposition":    disposition,
        "tile_thumb_rate":     thumb_rate,
        "triangulation":       triangulation,
        "pass_stats": {
            name: {"in": s.rows_in, "out": s.rows_out, "kept": round(s.ratio(), 3)}
            for name, s in pass_stats.items()
        },
    }
    Path("dashboard_snapshot.json").write_text(json.dumps(snapshot, indent=2) + "\n")

    print(f"\n-- mod-107 tiles --")
    print(f"  backlog (needs_triage) by surface:severity   : {backlog}")
    print(f"  disposition rate per surface                 : {disposition}")
    print(f"  thumbs-down rate per 1000 turns              : {thumb_rate}")
    print(f"  drift x feedback triangulation               : {triangulation}")
    print(f"\n  wrote dashboard_snapshot.json")


if __name__ == "__main__":
    main()
```

Run:

```bash
python3 main.py
```

**Expected shape:**

- `raw events : 300`
- Three dedup pass lines whose `in` and `out` counts shrink monotonically. Pass 1 collapses sessions (several per-session double-taps removed); pass 2 only touches free-text events (collapsing exact-canonical duplicates); pass 3 clusters near-dups on prompt+response within a per-day window.
- `route counts` — the non-eval shapes (`bug_tracker`, `feature_request`, `ai_risk_engineer`) are visibly non-zero and routed *out* of the eval dataset, marked with the `<-- filtered OUT` annotation. Without the filter, these ~N rows would land in the eval dataset and swamp it.
- `eval_dataset rows` by `(surface, severity)` is non-zero; a few high-severity rows on `support_bot_chat` land with `owner_role = on_call_eng` per the chapter-03 override.
- `mod-107 tiles` prints the backlog (needs_triage buckets), the per-surface disposition rate, the per-surface thumbs-down rate per 1 000 turns, and the triangulation badge. `search_answer` resolves to `confirmed_regression` if the thumbs-down rate is high; `support_bot_chat` resolves to `no_signal` (no drift alert on it).

### Step 8 — Watch the "no filter" failure mode

Chapter 03: "Mis-classification is survivable because the triage step names an owner and the owner can re-route. Not having a filter at all is not survivable — the eval dataset drowns in bug reports."

Temporarily disable the filter by changing `classify` in `filter_classifier.py`:

```python
def classify(cluster: dict) -> str:
    return "eval_dataset"
```

Re-run `python3 main.py`. The `eval_dataset rows` count jumps to include every bug / feature / abuse row — the eval dataset is now full of "the button didn't load" rows. If the chapter 04 kappa job ran against this merged set, the rubric would look unstable for reasons that have nothing to do with the rubric. This is the chapter 03 claim as a count you watched inflate. Revert the filter before continuing.

### Step 9 — Watch pass ordering matter

Chapter 03: "Three passes run in sequence; order matters."

Temporarily reverse the order in `dedup.run_dedup` to run pass 3 before pass 1:

```python
def run_dedup(events: list[dict]) -> tuple[list[dict], dict[str, PassStats]]:
    stats: dict[str, PassStats] = {}
    events3, stats["pass3_near_dup_prompt_response"] = pass3_near_dup_prompt_response(events)
    events2, stats["pass2_canonical_free_text"]     = pass2_canonical_free_text(events3)
    events1, stats["pass1_session_collapse"]        = pass1_session_collapse(events2)
    return events1, stats
```

Re-run. The pass-3 near-dup pass now sees per-session double-taps as separate rows (they share prompt+response and *would* collapse, but that's not the right abstraction — chapter 03 keeps the time dimension at pass 1, not pass 3). The `user_count` columns on the resulting clusters are inflated by the double-taps, which would feed into severity as a false "25-user escalation" trigger.

Revert the order; you have watched order-matters change the severity signal.

### Step 10 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] `feedback_events.jsonl` contains 300 events across three capture shapes (thumb, form, free_text). A handful carry `<EMAIL_REDACTED>` / `<PHONE_REDACTED>` — the capture-layer PII pass ran before the pipeline saw the event, so the signal (thumb, category) survived.
- [ ] `python3 main.py` prints three dedup pass lines whose `rows_out` strictly decreases; each line also shows the `kept` ratio — the pipeline-health metric chapter 03 names as "a pass that collapses 10 % usually, 70 % on a coordinated event".
- [ ] `route counts` shows three destinations (`bug_tracker`, `feature_request`, `ai_risk_engineer`) that the filter kept *out* of the eval dataset, matching the chapter-03 table verbatim.
- [ ] `eval_dataset rows` includes a per-surface, per-severity breakdown; a high-severity row on the primary surface has `owner_role = on_call_eng` per the chapter-03 ownership split.
- [ ] `dashboard_snapshot.json` has the three tiles plus the triangulation field. `triangulation["search_answer"] == "confirmed_regression"` when the drift alert overlaps with a thumbs-down surge.
- [ ] Disabling the filter (Step 8) inflates `eval_dataset rows`; the chapter 03 claim "the eval dataset drowns in bug reports" is now a count you watched move.
- [ ] Reversing the dedup order (Step 9) inflates `user_count` and bumps severity for the wrong reason; you can state why pass 1 must run first (the time dimension lives at the session level; running pass 3 first erases the per-session structure).
- [ ] You can state, for each chapter-03 capture shape, what its downstream treatment is in your pipeline (`thumb` → severity signal + thumbs-down-rate tile; `form` → category-driven routing; `free_text` → canonical hash + user_count).

## Where this hands off

- The `(trace_id, surface_id, prompt_hash, response_hash)` lineage on every event is the same shape mod-102's trace store carries; exercise-02 productionises this against the real backend.
- `dashboard_snapshot.json` is the input the mod-107 safety-reviewer dashboard reads in a real deployment. The three tiles are the ones chapter 03 names.
- Rows routed to `safety_queue` feed lab-01's expert-review workbench (the chapter 02 pipeline); rows routed to `ai_risk_engineer` leave this module per chapter 01's delegation boundary.
- The dedup pass-health metrics (`pass_stats`) are the first number the on-call checks when the backlog spikes — "did a dedup pass collapse-rate shift unexpectedly?"

## Stretch goals (optional)

- **Add a disposition-rate SLA measurement.** Stamp a `triaged_at` timestamp on each cluster when an owner acknowledges it, measure `(triaged_at - cluster_formed_at)` against `sla_hours`, and report the per-`(surface, severity)` disposition rate as "triaged within SLA" — the version chapter 03 actually describes.
- **Add a vocabulary-dictionary gap.** Add a word to the `support_bot_chat` dictionary (`invoice` → `item`). Rerun. The pass-2 canonicalisation now collapses more free-text clusters; `user_count` on the collapsed clusters rises; a cluster that was severity `low` now trips `medium`. Chapter 03's "clusters are the unit; the raw is the audit" lets you walk back to the original rows.
- **Add a classifier mis-route.** Deliberately mis-label 5 % of `bug_button_broken` as `incorrect_answer` and watch those rows land in the eval dataset. Chapter 03: "Mis-classification is survivable" — the triage step surfaces the row to the eval engineer, who re-routes. Simulate the re-route by adding a `re_routed_to` field with the corrected destination.
- **Simulate a coordinated-event spike.** Append 50 near-identical free-text events to the same `(prompt, response)` cluster with timestamps clustered in a 10-minute window. Pass 3's `user_count` on the cluster should jump to >50; severity trips `high`; the on-call tile lights up; the pass-1 vs pass-3 rows-in / rows-out ratios shift away from their baselines. Chapter 03: "70 % on a Tuesday afternoon means a coordinated event."
- **Wire a mega-queue inverse experiment.** Instead of per-surface routing, route every row to a shared `feedback@` inbox with no owner. Compute the "unread backlog" at a fictional T+7 days — chapter 03's "Routing to a shared inbox" anti-pattern as a number the mod-112 program-health metric would read.
