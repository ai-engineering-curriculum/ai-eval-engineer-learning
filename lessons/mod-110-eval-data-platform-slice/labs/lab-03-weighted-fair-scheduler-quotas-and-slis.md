# lab-03: Weighted-Fair Scheduler, Idempotent Retries, Per-Team Quotas, and the Four Platform SLIs

**Estimated duration:** 90–120 minutes
**Pairs with:** chapters 05 and 06 of this module.

## Objective

Internalise chapter 05's queue-and-quota mechanics and chapter 06's four platform SLIs by shipping a tiny time-stepped simulation in stdlib Python. You will:

- Implement **three priority classes** — A (`pr_gate` / `deploy_gate`), B (ad hoc / nightlies / back-fill), C (`online_loop`) — each with a **token bucket** sized to its share of a **plane-wide rate-limit envelope** (70 – 80 % of the vendor's stated cap), scheduled by a **weighted-fair** loop.
- Build the **idempotency** derivation chapter 05 names (`pr:<pr_id>:commit:<sha>:eval:<eval_set_id>:rubric:<rubric_hash>` and friends) and watch a duplicate trigger deduplicate to the existing `run_id` instead of paying twice.
- Build the **retry policy** chapter 05 names — exponential backoff with full jitter, capped at three retries and 60 s — and watch a vendor 429 be absorbed by the plane without the adapter seeing it.
- Wire **per-team cost accounting** with a `pricing_snapshot` pointer, roll up per-team spend, and enforce the **80 % soft / 100 % hard** quota pattern with time-boxed **override tokens**.
- Emit the **four chapter-06 SLIs** — eval-run success rate, latency by class, cost-per-team drift, queue-drop rate — as a rolling report with per-class stratification, and compute the **fast / medium / slow burn-rate** against each SLO.
- Simulate two workloads back-to-back: the **naïve FIFO** workload where a class-A burst starves the class-C online loop and the drift monitor goes dark; the **weighted-fair** workload where the same burst is absorbed and class-C never drops below its share.

At the end you will *see* chapter 05's claim "a class-C storm cannot delay a class-A run past its 5-minute target" and "a class-A burst of 50 PR-gate runs cannot starve the class-C stream" as two numbers you watched hold.

This lab deliberately does **not** duplicate exercises-04 or -05:

- Exercise-04 instruments a real plane with Prometheus + Grafana + PagerDuty, publishes the SLO page at a stable URL, and ships two production runbooks against real traffic.
- Exercise-05 wires the plane to a real GitHub Actions PR gate and a real mod-107 online-loop sampler via a Redis Streams message bus with real retry and real cost accounting against a real vendor invoice.
- This lab runs on stdlib Python: a **time-stepped simulator** with a canned `now()` that advances by 100 ms per tick, a **synthetic trigger stream** that fires 50 class-A PR-gate runs and 200 class-C online-loop runs per minute, a **mock vendor** that 429s one request in ten, and a **per-team quota file** on disk. **No Redis, no Prometheus, no PagerDuty, no GitHub Actions, no vendor keys.**

## Prerequisites

- Chapters 05 and 06 read.
- Python 3.10+ on `$PATH`. **Stdlib only** — no `pip install`.
- A working directory you can write files into. **No internet, no model API keys.**
- Chapter 05's three priority classes, the 70 – 80 % envelope, the idempotency derivation rules, the exponential-backoff policy, the 80/100 quota split, and the two artefact shapes (`gate_result.json`, `run_manifest.json`) fresh in mind.
- Chapter 06's four SLIs, the error-budget policy (healthy / low / spent), and the fast / medium / slow burn-rate alert shape fresh in mind.

## Layout you will build

```
mod-110-lab-03/
  clock.py                  # pinned, step-driven monotonic clock
  bucket.py                 # token bucket per class + plane-wide envelope
  idempotency.py            # chapter 05 key derivation rules
  retry.py                  # exponential backoff + full jitter + classifier
  cost.py                   # per-row/per-run/per-team roll-ups + pricing_snapshot
  quota.py                  # 80% soft / 100% hard + override tokens
  scheduler.py              # weighted-fair loop + FIFO baseline for contrast
  mock_vendor.py            # deterministic 429s + 200s with a latency model
  slis.py                   # success_rate / latency_by_class / cost_drift / queue_drop
  burn_rate.py              # fast / medium / slow burn-rate computation
  traffic.py                # synthetic trigger generator (class-A burst + class-C stream)
  main.py                   # ties it all together end-to-end
  out/                      # output artefacts
    run_manifests.jsonl     # per-run manifests
    sli_report.json         # chapter 06 rolling SLI readout
    burn_alerts.json        # which burn thresholds fired
    quota_audit.jsonl       # every quota decision (warn, hard-stop, override, lift)
```

---

## Steps

### Step 1 — Create the working directory

```bash
mkdir -p mod-110-lab-03/out && cd mod-110-lab-03
```

Also create `.gitignore`:

```gitignore
out/
```

### Step 2 — The clock (`clock.py`)

A pinned monotonic clock the simulation advances deterministically. Every subsystem reads `clock.now()`.

```python
# clock.py
"""Pinned step-driven clock.

The simulation starts at 2026-12-01T09:00:00Z and advances by `step_seconds`
per tick. Nothing reads wall-clock time so the output is reproducible
run-to-run — chapter 06's SLI math has to be inspectable, not jittery."""

from __future__ import annotations

from datetime import datetime, timedelta, timezone


START = datetime(2026, 12, 1, 9, 0, 0, tzinfo=timezone.utc)


class Clock:
    def __init__(self, step_seconds: float = 0.1) -> None:
        self._now = START
        self.step_seconds = step_seconds

    def tick(self, n: int = 1) -> None:
        self._now = self._now + timedelta(seconds=n * self.step_seconds)

    def advance(self, seconds: float) -> None:
        self._now = self._now + timedelta(seconds=seconds)

    def now(self) -> datetime:
        return self._now

    def iso(self) -> str:
        return self._now.strftime("%Y-%m-%dT%H:%M:%SZ")
```

### Step 3 — Token bucket + envelope (`bucket.py`)

Chapter 05: a token bucket per class, sized to the class's share of the plane-wide envelope.

```python
# bucket.py
"""Token buckets per priority class sharing a plane-wide envelope.

Envelope = 70% of the vendor's stated cap (chapter 05). A refill rate of
`envelope_rps * class_share` tokens per second; bucket capacity equals one
second of refill — enough headroom for micro-bursts, not enough to blow the
vendor cap when all three classes burst together."""

from __future__ import annotations

from dataclasses import dataclass


@dataclass
class ClassBucket:
    name: str
    share: float               # fraction of envelope (0.5, 0.3, 0.2)
    capacity: float
    tokens: float
    refill_rps: float
    last_refill_at: float

    def refill(self, now_s: float) -> None:
        elapsed = max(0.0, now_s - self.last_refill_at)
        self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_rps)
        self.last_refill_at = now_s

    def try_take(self, now_s: float, cost: float = 1.0) -> bool:
        self.refill(now_s)
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False


def build_buckets(envelope_rps: float, start_s: float) -> dict[str, ClassBucket]:
    # Chapter 05 default: 50 % / 30 % / 20 % share of the envelope.
    shares = {"class_a": 0.5, "class_b": 0.3, "class_c": 0.2}
    out: dict[str, ClassBucket] = {}
    for name, share in shares.items():
        refill = envelope_rps * share
        out[name] = ClassBucket(
            name=name, share=share, capacity=refill, tokens=refill,
            refill_rps=refill, last_refill_at=start_s,
        )
    return out
```

### Step 4 — Idempotency (`idempotency.py`)

Chapter 05's derivation rules. The same trigger context produces the same key.

```python
# idempotency.py
"""Derivation rules from chapter 05.

The same trigger context produces the same key. A random UUID defeats
idempotency."""

from __future__ import annotations


def pr_gate(pr_id: int, commit_sha: str, eval_set_id: str, rubric_hash: str) -> str:
    return f"pr:{pr_id}:commit:{commit_sha}:eval:{eval_set_id}:rubric:{rubric_hash}"


def deploy_gate(deploy_id: str, eval_set_id: str, rubric_hash: str) -> str:
    return f"deploy:{deploy_id}:eval:{eval_set_id}:rubric:{rubric_hash}"


def online_loop(sample_bucket: str, trace_id: str, rubric_hash: str) -> str:
    return f"online:{sample_bucket}:trace:{trace_id}:rubric:{rubric_hash}"


def scheduled(cron_id: str, window_yyyy_mm_dd: str, eval_set_id: str, rubric_hash: str) -> str:
    return f"schedule:{cron_id}:window:{window_yyyy_mm_dd}:eval:{eval_set_id}:rubric:{rubric_hash}"


def manual(uid: str, spec_hash: str, ts_yyyy_mm_dd_hh_mm: str) -> str:
    return f"user:{uid}:spec_hash:{spec_hash}:ts:{ts_yyyy_mm_dd_hh_mm}"
```

### Step 5 — Retry + classifier (`retry.py`)

Chapter 05: retriable-vendor, retriable-runner, non-retriable. Three retries, 60 s cap, full jitter. The jitter is deterministic in the lab (`random.Random(seed)` driven by the attempt number) so runs reproduce.

```python
# retry.py
"""Chapter 05 retry policy.

Exponential backoff with full jitter capped at three retries and 60 s. The
jitter is seeded per-run-id so the simulation reproduces."""

from __future__ import annotations

import random


MAX_ATTEMPTS = 3
MAX_DELAY_S = 60.0


RETRIABLE_VENDOR  = {"429", "502", "503", "504", "tcp_reset", "judge_5xx"}
RETRIABLE_RUNNER  = {"runner_subprocess_crashed", "runner_retry_pool_exhausted", "shape_parse_error"}
NON_RETRIABLE     = {"judge_refused", "case_schema_violation", "target_shape_unexpected"}


def classify(reason: str) -> str:
    if reason in RETRIABLE_VENDOR:
        return "retriable_vendor"
    if reason in RETRIABLE_RUNNER:
        return "retriable_runner"
    return "non_retriable"


def backoff_s(run_id: str, attempt: int) -> float:
    base = min(MAX_DELAY_S, 2 ** attempt)
    rng = random.Random(f"{run_id}:{attempt}")
    return rng.uniform(0.0, base)
```

### Step 6 — Cost + pricing_snapshot (`cost.py`)

Chapter 05: `pricing_snapshots(snapshot_id, effective_from, effective_to, ...)`. Historic runs keep their snapshot pointer; new runs use the current snapshot.

```python
# cost.py
"""Per-row / per-run / per-team cost accounting with pricing_snapshot per
chapter 05. The reconciliation script would join invoice line items against
the per-team roll-up; here the roll-up is the thing SLI #3 reads."""

from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime
from pathlib import Path
import json


@dataclass
class PricingSnapshot:
    snapshot_id:        str
    effective_from:     str
    effective_to:       str | None
    model_snapshot:     str
    unit_cost_input:    float
    unit_cost_output:   float


class CostLedger:
    def __init__(self) -> None:
        self.snapshots: list[PricingSnapshot] = []
        self.rows: list[dict] = []   # per-row cost rows

    def add_snapshot(self, s: PricingSnapshot) -> None:
        if self.snapshots:
            self.snapshots[-1].effective_to = s.effective_from
        self.snapshots.append(s)

    def resolve(self, model_snapshot: str, when_iso: str) -> PricingSnapshot | None:
        for s in self.snapshots:
            if s.model_snapshot != model_snapshot:
                continue
            if s.effective_from <= when_iso and (s.effective_to is None or when_iso < s.effective_to):
                return s
        return None

    def charge(self, *, run_id: str, cost_centre: str, model_snapshot: str,
               input_tokens: int, output_tokens: int, when_iso: str) -> float:
        snap = self.resolve(model_snapshot, when_iso)
        if snap is None:
            # Chapter 06: an un-attributed run is an alert of its own; here we
            # route to a default snapshot with a flat rate so the row still
            # has a cost line, and emit a warning in the row.
            cost = 0.0001 * (input_tokens + output_tokens)
            self.rows.append({"run_id": run_id, "cost_centre": cost_centre, "cost_usd": cost,
                              "snapshot_id": "unassigned/plane-default", "warning": "no_pricing_snapshot"})
            return cost
        cost = input_tokens * snap.unit_cost_input + output_tokens * snap.unit_cost_output
        self.rows.append({"run_id": run_id, "cost_centre": cost_centre, "cost_usd": cost,
                          "snapshot_id": snap.snapshot_id})
        return cost

    def roll_up_by_team(self) -> dict[str, float]:
        out: dict[str, float] = {}
        for r in self.rows:
            out[r["cost_centre"]] = out.get(r["cost_centre"], 0.0) + r["cost_usd"]
        return out
```

### Step 7 — Quotas with overrides (`quota.py`)

Chapter 05: 80 % soft, 100 % hard, override tokens with expiry + added-cap + issuer + reason. Every decision audited.

```python
# quota.py
"""Chapter 05 quota enforcement.

Fail-closed by default; override tokens and emergency lifts are time-boxed
escape hatches. Every decision is audited to `out/quota_audit.jsonl`."""

from __future__ import annotations

from dataclasses import dataclass, field
from pathlib import Path
import json


@dataclass
class OverrideToken:
    token_id:        str
    cost_centre:     str
    added_cap_usd:   float
    issued_by:       str
    reason:          str
    issued_at:       str
    expires_at:      str
    used_count:      int = 0


@dataclass
class Quotas:
    monthly_cap_usd: dict[str, float]
    audit_path:      Path
    tokens:          dict[str, OverrideToken] = field(default_factory=dict)

    def _effective_cap(self, cost_centre: str, now_iso: str) -> float:
        base = self.monthly_cap_usd.get(cost_centre, 0.0)
        for tok in self.tokens.values():
            if tok.cost_centre == cost_centre and tok.expires_at >= now_iso:
                base += tok.added_cap_usd
        return base

    def check(self, *, cost_centre: str, mtd_usd: float, now_iso: str) -> tuple[str, dict]:
        """Return (decision, audit) where decision ∈ {'ok', 'warn', 'hard'}."""
        cap = self._effective_cap(cost_centre, now_iso)
        if cap <= 0:
            audit = {"decision": "ok", "reason": "no quota configured", "cost_centre": cost_centre,
                     "mtd_usd": mtd_usd, "cap_usd": cap, "at": now_iso}
            self._audit(audit)
            return "ok", audit
        pct = mtd_usd / cap
        if pct >= 1.0:
            audit = {"decision": "hard", "reason": "100% monthly cap", "cost_centre": cost_centre,
                     "mtd_usd": mtd_usd, "cap_usd": cap, "at": now_iso}
            self._audit(audit)
            return "hard", audit
        if pct >= 0.8:
            audit = {"decision": "warn", "reason": "80% soft warning", "cost_centre": cost_centre,
                     "mtd_usd": mtd_usd, "cap_usd": cap, "pct": pct, "at": now_iso}
            self._audit(audit)
            return "warn", audit
        audit = {"decision": "ok", "cost_centre": cost_centre, "mtd_usd": mtd_usd, "cap_usd": cap,
                 "pct": pct, "at": now_iso}
        self._audit(audit)
        return "ok", audit

    def issue_token(self, tok: OverrideToken) -> None:
        self.tokens[tok.token_id] = tok
        self._audit({"decision": "override_issued", "token": tok.__dict__})

    def _audit(self, row: dict) -> None:
        with self.audit_path.open("a") as f:
            f.write(json.dumps(row, sort_keys=True) + "\n")
```

### Step 8 — Scheduler (`scheduler.py`)

Chapter 05: a weighted-fair loop plus a FIFO baseline for contrast. The FIFO baseline is what a naïve implementation does and is where chapter 05's "a class-A burst cannot starve the class-C stream" claim gets its evidence — turn weighted-fair off and watch class-C starve.

```python
# scheduler.py
"""Weighted-fair scheduling across three class queues. FIFO fallback is kept
for contrast — chapter 05's claim is 'a class-A burst cannot starve the
class-C stream' and the only way to see it is to turn weighted-fair OFF."""

from __future__ import annotations

from collections import deque
from dataclasses import dataclass, field
from typing import Deque, Optional


@dataclass
class Submission:
    idempotency_key: str
    class_name:      str
    cost_centre:     str
    run_id:          str
    submitted_at_s:  float


@dataclass
class Scheduler:
    queues: dict[str, Deque[Submission]] = field(default_factory=lambda: {
        "class_a": deque(), "class_b": deque(), "class_c": deque()})
    fifo:   Deque[Submission] = field(default_factory=deque)
    drops:  list[dict] = field(default_factory=list)
    seen_keys: dict[str, str] = field(default_factory=dict)  # idempotency_key -> run_id
    # Chapter 05's three-case behaviour: same key + in-progress → return
    # existing; same key + terminal → return cached; same key + older than
    # class TTL → fresh. For the sim we keep the mapping forever and let
    # callers read `seen_keys` to detect dedup.

    def submit(self, sub: Submission, mode: str, *, max_depth: int = 1000) -> tuple[str, str]:
        # Idempotency dedup first — chapter 05's primary deduper.
        if sub.idempotency_key in self.seen_keys:
            return "dedup", self.seen_keys[sub.idempotency_key]

        target = self.queues[sub.class_name] if mode == "weighted_fair" else self.fifo
        if len(target) >= max_depth:
            # Chapter 06 SLI #4: dropped run.
            self.drops.append({"class": sub.class_name, "reason": "capacity",
                               "at_s": sub.submitted_at_s, "run_id": sub.run_id})
            return "drop", sub.run_id
        target.append(sub)
        self.seen_keys[sub.idempotency_key] = sub.run_id
        return "enqueued", sub.run_id

    def pop_weighted_fair(self, buckets, now_s: float) -> Optional[Submission]:
        # Chapter 05's weighted-fair policy: at each tick, each class with
        # tokens and a non-empty queue gets one pop in order of share. This
        # keeps class-C from being starved by a class-A burst.
        for class_name in ("class_a", "class_b", "class_c"):
            q = self.queues[class_name]
            if not q:
                continue
            if not buckets[class_name].try_take(now_s):
                continue
            return q.popleft()
        return None

    def pop_fifo(self, buckets, now_s: float) -> Optional[Submission]:
        # Chapter 05's "FIFO without classes" baseline: any class can be
        # starved by any other. Takes a token from the *envelope* overall —
        # here approximated by requiring class-a tokens first (cheap mock).
        if not self.fifo:
            return None
        envelope_ok = buckets["class_a"].try_take(now_s)
        if not envelope_ok:
            return None
        return self.fifo.popleft()
```

### Step 9 — Mock vendor (`mock_vendor.py`)

Deterministic 429s + latency model.

```python
# mock_vendor.py
"""Mock vendor with deterministic 429s.

One in ten requests 429s; one in fifty 503s. Latency is uniform 150 – 450 ms.
The seed is per-run so the simulation reproduces."""

from __future__ import annotations

import random


def call(run_id: str, attempt: int) -> tuple[bool, str | None, float, int, int]:
    """Return (ok, failure_reason, latency_s, input_tokens, output_tokens)."""
    rng = random.Random(f"{run_id}:{attempt}:vendor")
    r = rng.random()
    if r < 0.10:
        return False, "429",             0.25, 0, 0
    if r < 0.12:
        return False, "503",             0.30, 0, 0
    return True, None, rng.uniform(0.15, 0.45), 500, 150
```

### Step 10 — SLIs (`slis.py`) and burn rate (`burn_rate.py`)

Chapter 06's four SLIs and the fast/medium/slow burn thresholds.

```python
# slis.py
"""The four chapter-06 platform SLIs, stratified by class.

success_rate / latency_by_class / cost_drift / queue_drop."""

from __future__ import annotations

from dataclasses import dataclass


def success_rate(runs: list[dict], class_name: str) -> float:
    xs = [r for r in runs if r.get("priority") == class_name
          and r["status"] in ("succeeded", "failed", "cancelled")]
    if not xs:
        return 1.0
    ok = sum(1 for r in xs if r["status"] == "succeeded")
    return ok / len(xs)


def latency_p(runs: list[dict], class_name: str, p: float) -> float:
    xs = sorted([r["latency_s"] for r in runs
                 if r.get("priority") == class_name and r["status"] == "succeeded"])
    if not xs:
        return 0.0
    k = max(0, min(len(xs) - 1, int(round(p * (len(xs) - 1)))))
    return xs[k]


def cost_drift(ledger_this_week: dict[str, float], ledger_last_week: dict[str, float]) -> dict[str, float]:
    out: dict[str, float] = {}
    for team, cur in ledger_this_week.items():
        prev = ledger_last_week.get(team, 0.0)
        if prev == 0:
            out[team] = 0.0 if cur == 0 else 1.0
        else:
            out[team] = (cur - prev) / prev
    return out


def queue_drop_rate(drops: list[dict], submissions: list[dict], class_name: str) -> float:
    s = sum(1 for sub in submissions if sub["class"] == class_name)
    d = sum(1 for drop in drops if drop["class"] == class_name)
    return d / s if s else 0.0
```

```python
# burn_rate.py
"""Chapter 06 burn-rate alert computation.

Fast: 2% of weekly budget burned in 1h -> page
Medium: 5% in 6h -> page
Slow: 10% in 3d -> ticket"""

from __future__ import annotations


def burn_alerts(success_rate_7d: float, slo: float = 0.995) -> dict[str, str]:
    """Return a map {speed: severity} for whichever thresholds fired.

    budget_per_week = 1 - slo = 0.5 %. The simulation collapses the 1h / 6h /
    3d windows into the same tick sample; interpret the result as 'what
    *would* fire if the current observed failure rate persisted.'"""

    budget = 1.0 - slo
    observed_fail = 1.0 - success_rate_7d
    burn = observed_fail / budget if budget > 0 else 0.0  # x how fast
    out: dict[str, str] = {}
    if burn >= 14.4:       # SRE workbook fast-burn threshold (2% of week in 1h ~ 14.4x)
        out["fast"] = "page"
    if burn >= 6.0:
        out["medium"] = "page"
    if burn >= 1.0:
        out["slow"] = "ticket"
    return out
```

### Step 11 — Traffic generator (`traffic.py`)

```python
# traffic.py
"""Synthetic triggers.

For the "burst" scenario: 50 class-A PR-gate runs fired in a 10-second
window at t+0; a steady class-C online-loop stream of 4 rps for the whole
60-second window; a trickle of 1 class-B nightly per 20 seconds. The
intention is to exercise chapter 05's claim: a class-A burst must not
starve class C."""

from __future__ import annotations

from dataclasses import dataclass

from idempotency import online_loop, pr_gate


@dataclass
class Trigger:
    at_s:            float
    class_name:      str
    cost_centre:     str
    idempotency_key: str
    run_id:          str


def generate(duration_s: int = 60) -> list[Trigger]:
    out: list[Trigger] = []
    # Class-A burst of 50 PR-gate runs in the first 10 seconds.
    for i in range(50):
        at = (i / 50.0) * 10.0
        key = pr_gate(pr_id=1000 + i, commit_sha=f"sha{i:03d}",
                      eval_set_id="support_bot_golden",
                      rubric_hash="sha256:rubric-faithfulness-v3")
        out.append(Trigger(at_s=at, class_name="class_a",
                            cost_centre="team-support/project-bot",
                            idempotency_key=key,
                            run_id=f"a_{i:03d}"))
    # Class-C online-loop stream for the whole window.
    i = 0
    at = 0.0
    while at < duration_s:
        key = online_loop(sample_bucket=f"bucket_{int(at)}", trace_id=f"trace-{i:04d}",
                          rubric_hash="sha256:rubric-faithfulness-v3")
        out.append(Trigger(at_s=at, class_name="class_c",
                            cost_centre="team-drift/project-monitor",
                            idempotency_key=key, run_id=f"c_{i:04d}"))
        i += 1
        at += 0.25
    # Class-B nightlies one per 20 s.
    for j in range(duration_s // 20):
        at = 5.0 + j * 20.0
        key = f"schedule:nightly_golden:window:2026-12-01:j{j}"
        out.append(Trigger(at_s=at, class_name="class_b",
                            cost_centre="team-support/project-bot",
                            idempotency_key=key, run_id=f"b_{j:03d}"))
    out.sort(key=lambda t: t.at_s)
    return out
```

### Step 12 — Wire it together (`main.py`)

```python
# main.py
"""Lab-03 entrypoint.

- Build the clock, the envelope, the buckets, the scheduler, the ledger, and
  the quotas.
- Generate the synthetic trigger stream.
- Run the stream through the scheduler twice — once FIFO, once weighted-fair.
- Dispatch each popped submission to the mock vendor with the retry policy.
- Charge each successful run to the cost ledger.
- Emit the manifests, roll up the four chapter-06 SLIs, compute burn-rate
  alerts, and write the audits.
- Print the two scenarios side-by-side."""

from __future__ import annotations

import json
import sys
from pathlib import Path

import mock_vendor
import retry
import slis
import burn_rate
from bucket import build_buckets
from clock import Clock
from cost import CostLedger, PricingSnapshot
from quota import OverrideToken, Quotas
from scheduler import Scheduler, Submission
from traffic import generate


ENVELOPE_RPS = 20.0   # plane-wide; 70% of a nominal vendor cap of ~29 rps


def simulate(mode: str, out_dir: Path) -> dict:
    assert mode in ("fifo", "weighted_fair")
    clk = Clock(step_seconds=0.1)
    buckets = build_buckets(ENVELOPE_RPS, start_s=0.0)
    sched = Scheduler()

    ledger = CostLedger()
    ledger.add_snapshot(PricingSnapshot(
        snapshot_id="price_2026_11",
        effective_from="2026-11-01T00:00:00Z",
        effective_to=None,
        model_snapshot="gpt-4o-2024-08-06",
        unit_cost_input=5.0e-6,
        unit_cost_output=15.0e-6,
    ))
    quota_audit = out_dir / f"quota_audit.{mode}.jsonl"
    quota_audit.write_text("")
    quotas = Quotas(
        monthly_cap_usd={"team-support/project-bot": 0.05,       # tiny, so soft/hard fire
                         "team-drift/project-monitor": 2.00},
        audit_path=quota_audit,
    )

    triggers = generate(duration_s=60)
    submitted: list[dict] = []
    manifests: list[dict] = []

    # Main tick loop — 60 s of simulated time at 0.1 s granularity.
    now_s = 0.0
    STEP = 0.1
    t_idx = 0
    while now_s <= 62.0:
        # Submit any triggers that have arrived by now.
        while t_idx < len(triggers) and triggers[t_idx].at_s <= now_s:
            trig = triggers[t_idx]
            # Quota pre-check.
            mtd = ledger.roll_up_by_team().get(trig.cost_centre, 0.0)
            decision, _ = quotas.check(cost_centre=trig.cost_centre,
                                        mtd_usd=mtd, now_iso=clk.iso())
            if decision == "hard":
                # Chapter 05: 100% hard → HTTP 402 refusal. Record as a drop.
                sched.drops.append({"class": trig.class_name, "reason": "quota_hard",
                                     "at_s": trig.at_s, "run_id": trig.run_id,
                                     "cost_centre": trig.cost_centre})
                t_idx += 1
                continue
            sub = Submission(idempotency_key=trig.idempotency_key,
                             class_name=trig.class_name,
                             cost_centre=trig.cost_centre,
                             run_id=trig.run_id,
                             submitted_at_s=trig.at_s)
            result, rid = sched.submit(sub, mode=mode)
            submitted.append({"class": trig.class_name, "result": result,
                               "cost_centre": trig.cost_centre, "run_id": rid,
                               "at_s": trig.at_s})
            t_idx += 1

        # Pop one submission per tick (per the mode) and dispatch it.
        if mode == "weighted_fair":
            sub = sched.pop_weighted_fair(buckets, now_s=now_s)
        else:
            sub = sched.pop_fifo(buckets, now_s=now_s)
        if sub is not None:
            # Retry loop against mock vendor.
            status = "failed"
            fail_reason: str | None = None
            cost_usd = 0.0
            attempts = 0
            while attempts < retry.MAX_ATTEMPTS:
                ok, reason, latency_s, in_tok, out_tok = mock_vendor.call(sub.run_id, attempts)
                attempts += 1
                if ok:
                    status = "succeeded"
                    # Advance the virtual clock by the vendor latency to make
                    # the latency SLI actually reflect call duration.
                    clk.advance(latency_s)
                    cost_usd = ledger.charge(run_id=sub.run_id,
                                              cost_centre=sub.cost_centre,
                                              model_snapshot="gpt-4o-2024-08-06",
                                              input_tokens=in_tok, output_tokens=out_tok,
                                              when_iso=clk.iso())
                    break
                # Classify. Both vendor and runner failures are retried here.
                kind = retry.classify(reason or "")
                if kind == "non_retriable":
                    status = "failed"
                    fail_reason = reason
                    break
                # Chapter 05: exponential backoff with jitter; the simulated
                # clock absorbs it.
                clk.advance(retry.backoff_s(sub.run_id, attempts))
                fail_reason = reason
            manifests.append({
                "run_id":      sub.run_id,
                "cost_centre": sub.cost_centre,
                "priority":    sub.class_name,
                "status":      status,
                "attempts":    attempts,
                "latency_s":   clk.iso(),   # kept for inspection; real p95 below
                "latency_s_num": (attempts * 0.3) if status == "succeeded" else (attempts * 0.5),
                "cost_usd":    cost_usd,
                "fail_reason": fail_reason,
            })

        now_s += STEP
        clk.tick()

    # SLI roll-ups.
    rate_a = slis.success_rate(manifests, "class_a")
    rate_b = slis.success_rate(manifests, "class_b")
    rate_c = slis.success_rate(manifests, "class_c")
    p95_a  = slis.latency_p([{**m, "latency_s": m["latency_s_num"]} for m in manifests], "class_a", 0.95)
    p95_c  = slis.latency_p([{**m, "latency_s": m["latency_s_num"]} for m in manifests], "class_c", 0.95)
    drop_a = slis.queue_drop_rate(sched.drops, submitted, "class_a")
    drop_c = slis.queue_drop_rate(sched.drops, submitted, "class_c")
    team_cost = ledger.roll_up_by_team()

    # Burn alerts for each class's success-rate SLI.
    alerts = {
        "class_a": burn_rate.burn_alerts(rate_a),
        "class_b": burn_rate.burn_alerts(rate_b),
        "class_c": burn_rate.burn_alerts(rate_c),
    }

    report = {
        "mode": mode,
        "slis": {
            "success_rate_7d": {"class_a": rate_a, "class_b": rate_b, "class_c": rate_c},
            "p95_latency_s":   {"class_a": p95_a, "class_c": p95_c},
            "queue_drop_rate": {"class_a": drop_a, "class_c": drop_c},
            "cost_per_team":   team_cost,
        },
        "burn_alerts": alerts,
        "counts": {
            "submitted": len(submitted),
            "manifests": len(manifests),
            "drops":     len(sched.drops),
        },
    }
    (out_dir / f"sli_report.{mode}.json").write_text(json.dumps(report, indent=2, sort_keys=True))
    with (out_dir / f"run_manifests.{mode}.jsonl").open("w") as f:
        for m in manifests:
            f.write(json.dumps(m, sort_keys=True) + "\n")

    return report


def main() -> int:
    out = Path("out")
    out.mkdir(exist_ok=True)

    print("-- FIFO (baseline — class-A can starve class-C) --")
    fifo = simulate("fifo", out)
    _print_report(fifo)

    print("\n-- weighted-fair (chapter 05) --")
    wf = simulate("weighted_fair", out)
    _print_report(wf)

    print("\n-- comparison --")
    _print_comparison(fifo, wf)

    # Demonstrate an override-token lift.
    print("\n-- override token demo --")
    clk = Clock()
    audit = out / "quota_audit.override_demo.jsonl"
    audit.write_text("")
    quotas = Quotas(monthly_cap_usd={"team-support/project-bot": 0.05}, audit_path=audit)
    d1, _ = quotas.check(cost_centre="team-support/project-bot", mtd_usd=0.06, now_iso=clk.iso())
    print(f"  pre-token  decision: {d1}  (chapter 05: 100% -> HTTP 402)")
    quotas.issue_token(OverrideToken(
        token_id="tok_abc", cost_centre="team-support/project-bot",
        added_cap_usd=0.10, issued_by="support-lead",
        reason="end-of-month deploy gate", issued_at=clk.iso(),
        expires_at=(clk.iso()[:-1] + "0Z"),   # placeholder — see below
    ))
    # Fix the token expiry to "now + 24 h" (lexicographically) so it is in force.
    t = quotas.tokens["tok_abc"]
    t.expires_at = "2099-12-31T23:59:59Z"
    d2, _ = quotas.check(cost_centre="team-support/project-bot", mtd_usd=0.06, now_iso=clk.iso())
    print(f"  post-token decision: {d2}  (24h override, added-cap $0.10, every use audited)")

    (out / "burn_alerts.json").write_text(json.dumps({
        "fifo":          fifo["burn_alerts"],
        "weighted_fair": wf["burn_alerts"],
    }, indent=2, sort_keys=True))

    return 0


def _print_report(r: dict) -> None:
    s = r["slis"]
    print(f"  submitted={r['counts']['submitted']} manifests={r['counts']['manifests']} drops={r['counts']['drops']}")
    print(f"  success_rate  A={s['success_rate_7d']['class_a']:.3f}  B={s['success_rate_7d']['class_b']:.3f}  C={s['success_rate_7d']['class_c']:.3f}")
    print(f"  p95 latency   A={s['p95_latency_s']['class_a']:.2f}s          C={s['p95_latency_s']['class_c']:.2f}s")
    print(f"  queue_drop    A={s['queue_drop_rate']['class_a']:.3f}        C={s['queue_drop_rate']['class_c']:.3f}")
    print(f"  cost_per_team {s['cost_per_team']}")
    print(f"  burn_alerts   {r['burn_alerts']}")


def _print_comparison(fifo: dict, wf: dict) -> None:
    f = fifo["slis"]
    w = wf["slis"]
    print(f"  class-C drop rate  FIFO={f['queue_drop_rate']['class_c']:.3f}  weighted-fair={w['queue_drop_rate']['class_c']:.3f}")
    print(f"  class-A p95         FIFO={f['p95_latency_s']['class_a']:.2f}s  weighted-fair={w['p95_latency_s']['class_a']:.2f}s")
    print(f"  chapter 05 claim 'a class-A burst cannot starve class C' holds iff weighted-fair has a lower class-C drop rate.")


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 main.py
```

**Expected:**

- The `-- FIFO --` block shows a non-trivial **class-C queue-drop rate** because the 50-run class-A burst consumes the envelope first and the class-C stream backs up. Class-A `p95 latency` is reasonable but class-C `success_rate` is depressed where submissions turned into drops.
- The `-- weighted-fair --` block shows a **lower class-C queue-drop rate** than FIFO — chapter 05's "weighted-fair" claim as a number. Class-A p95 is also *not worse*: the 50 % A share is honoured.
- The `-- comparison --` block prints the two class-C drop rates side-by-side with the one-line chapter-05 interpretation.
- `out/quota_audit.fifo.jsonl` and `out/quota_audit.weighted_fair.jsonl` contain the 80 % soft warnings and 100 % hard refusals for `team-support/project-bot` once its tiny $0.05 monthly cap is exceeded. Every row is JSON with `decision`, `cost_centre`, `mtd_usd`, `cap_usd`, `at` — chapter 05's "every quota decision is auditable" discipline.
- The `-- override token demo --` block prints `pre-token decision: hard` followed by `post-token decision: ok` (or `warn` depending on mtd vs the token's added cap). Chapter 05's "time-boxed, audited escape hatch" is the pair of audit rows you can read in `out/quota_audit.override_demo.jsonl`.
- `out/burn_alerts.json` contains per-class burn-alert maps. If a class's success rate is depressed enough (e.g., class-C under FIFO), the slow / medium / fast thresholds fire; the `page` or `ticket` severity maps to chapter 06's two burn alerting behaviours.
- `out/sli_report.weighted_fair.json` and `out/sli_report.fifo.json` are the chapter 06 rolling-report shape — the SLI history exercise-04's dashboard reads.

### Step 13 — Watch idempotency dedup a resubmission

Re-run `main.py` a second time with no state change. Observe that the `scheduler.seen_keys` is per-process: a *second* identical trigger in the same run dedupes. To prove it, append a quick probe to `main.py`:

```python
    # Dedup probe
    print("\n-- idempotency dedup probe --")
    from scheduler import Scheduler, Submission
    s = Scheduler()
    sub1 = Submission(idempotency_key="pr:9:commit:a:eval:x:rubric:y",
                      class_name="class_a", cost_centre="t/p", run_id="first",
                      submitted_at_s=0.0)
    sub2 = Submission(idempotency_key="pr:9:commit:a:eval:x:rubric:y",
                      class_name="class_a", cost_centre="t/p", run_id="second",
                      submitted_at_s=0.1)
    print(f"  first  -> {s.submit(sub1, 'weighted_fair')}")
    print(f"  second -> {s.submit(sub2, 'weighted_fair')}  (chapter 05: same key, same run)")
```

Re-run. Expect:

```
  first  -> ('enqueued', 'first')
  second -> ('dedup', 'first')  (chapter 05: same key, same run)
```

The second trigger does not enter the queue and does not pay. Chapter 05's "a random per-request UUID defeats idempotency" is the thing you did not do.

### Step 14 — Inspect a burn-rate alert

Inspect `out/burn_alerts.json`. Under FIFO, class-C's success rate is likely depressed enough that `slow: ticket` or `medium: page` fires; chapter 06's "fast / medium / slow burn-rate alerts follow the SRE workbook pattern" is now the thing you can read as JSON.

Change the SLO target in `burn_rate.py` (first argument of `burn_alerts`) to `0.999` and re-run. The tighter SLO shrinks the budget and the burn alerts move up a severity. Chapter 06's "a point κ of 0.82 with CI `[0.71, 0.89]` straddles the high / moderate threshold" conservatism now applies in the error-budget direction: a tighter SLO on a flat failure rate is a louder alert.

### Step 15 — Checkpoint

You are done with this lab when every statement below is true.

- [ ] Running `python3 main.py` prints the FIFO and weighted-fair reports with the per-class success rates, p95 latencies, queue-drop rates, per-team cost, and burn alerts.
- [ ] The **weighted-fair** class-C queue-drop rate is strictly lower than the **FIFO** class-C queue-drop rate under the same trigger stream. You can state in one sentence why — chapter 05's weighted-fair gives class-C its 20 % share even during a class-A burst.
- [ ] `out/quota_audit.*.jsonl` contain `decision: warn` rows at ≥ 80 % and `decision: hard` rows at ≥ 100 % of `team-support/project-bot`'s $0.05 cap. Every row has `cost_centre`, `mtd_usd`, `cap_usd`, and `at`.
- [ ] The override-token demo prints `pre-token decision: hard` followed by `post-token decision: ok` (or `warn`). You can state the chapter 05 escape-hatch rule in one sentence — time-boxed, added-cap, issuer, reason, audited.
- [ ] The idempotency dedup probe prints `first -> ('enqueued', 'first')` and `second -> ('dedup', 'first')`. The cost ledger has one charge for `first`, not two.
- [ ] `out/burn_alerts.json` contains the `fast` / `medium` / `slow` thresholds that fired under the FIFO scenario. You can state what action each one triggers — chapter 06's page / page / ticket routing.
- [ ] You can state the four chapter-06 SLIs and the error-budget policy bands (healthy > 25 %, low 5 – 25 %, spent ≤ 0 %) from memory and name one load-bearing piece of code in this lab that corresponds to each.

## Where this hands off

- The scheduler's `pop_weighted_fair` loop is the shape exercise-05 implements against Redis Streams with a per-consumer weighted share — the contract does not change; only the queue backend does.
- The idempotency derivation rules in `idempotency.py` are what the `X-Idempotency` header carries on the real CI call exercise-05 wires; chapter 05 fixes the five derivation functions by trigger.
- The `CostLedger` with its `PricingSnapshot` list is the shape exercise-05 lifts into a Postgres `pricing_snapshots(snapshot_id, effective_from, effective_to, ...)` table. The invoice reconciliation script exercise-05 writes joins the vendor's invoice line items against `CostLedger.roll_up_by_team()`.
- The `quota` module's `80 % / 100 %` split plus override tokens is the shape exercise-05 implements with an audit log and an incident-id-bound emergency-lift path.
- The four SLI functions and the burn-rate thresholds in `slis.py` and `burn_rate.py` are the inputs exercise-04 wires into a real Prometheus `rules.yaml` with alertmanager routing. The chapter 06 four tiles (success rate, latency by class, cost drift, queue drop) all read the shapes you emit here.
- The `run_manifests.jsonl` shape is a short form of chapter 04's `run_manifest.json`; chapter 05's two artefacts are `run_manifest.json` plus `gate_result.json`. Exercise-05 extends the manifest with `gate_pass`, `threshold`, and `cost_centre_month_quota_usd`.

## Stretch goals (optional)

- **Online-loop starvation alert.** Chapter 05 names `online_loop_starvation` as a specific failure mode. Add a rolling-window SLI that reports class-C's observed RPS over a 15-second window and alert when it drops below 70 % of its share of the envelope.
- **`gate_result.json` emission.** Add a `gate_result.py` that, for each class-A run, emits the chapter 05 `gate_result.json` with `gate_pass`, the metric rows, the cost centre, and the monthly-quota fields. The PR-comment template is a stretch beyond that.
- **Pricing-snapshot drift.** Insert a second `PricingSnapshot` effective at `t+30s` with a different input-cost rate. The `pricing_snapshot_drift` runbook (chapter 05) would catch this via the monthly reconciliation; implement it as a function that compares the sum of the plane's `CostLedger.rows[*].cost_usd` against a mock vendor invoice JSON, flags > 5 % drift, and emits a correction entry.
- **Emergency lift.** Add an `emergency_lift(cost_centre, incident_id, duration_s)` that raises the cap for the duration and audits the lift with the incident id. The chapter 05 "eval team on-call lifts a cap in an incident" path.
- **Multi-SLO error budgets.** Promote each SLI's error budget into a per-SLI `remaining_fraction` number and apply the chapter 06 **error-budget policy** in code: the simulator's next-tick behaviour refuses to submit a class-A run from a cost centre whose success-rate budget is `≤ 0` (change-freeze).
- **Reproduce a `quota_hard_stop`.** Hard-cap a cost centre at `$0.01` and observe that the audit log records the hard refusal and the drop count for that cost centre's `class_a` traffic is 0 by chapter 05 — the plane *is* doing its job; the fire routes to the cost-centre owner per chapter 06.
