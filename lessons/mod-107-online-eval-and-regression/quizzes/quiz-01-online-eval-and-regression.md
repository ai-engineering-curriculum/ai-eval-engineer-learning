# quiz-01: Online Evaluation and Regression Detection at the App Layer

**Estimated time:** 15–20 minutes
**Covers:** chapters 01–07 of this module.

Answer each question, then check the key at the bottom. Explanations cite the chapter the answer comes from so you can re-read the relevant section if an answer surprised you.

---

## Questions

### 1. Chapter 01 names the **offline gate** (mod-106) and the **online loop** (this module) as complementary, not redundant. Which option matches the chapter's table of what each catches?

- A. The offline gate catches drift-induced regressions and the online loop catches change-induced regressions; both shapes of regression are caught by whichever gate the team happened to run first.
- B. The offline gate catches change-induced regressions on a pre-selected replay set at PR / deploy time; the online loop catches drift-induced regressions and regressions that only surface at scale by scoring a sample of live production traces on a sliding window. A team that runs only one of them is blind to the other shape — both matter and this track defends both.
- C. The online loop is a strict superset of the offline gate — once the online loop is live, the offline gate can be retired.
- D. The offline gate and the online loop must use *different* rubrics and *different* thresholds because they measure different things.

### 2. Chapter 01's vocabulary section lists **six terms** the rest of the module reuses. Which option matches the chapter's six?

- A. Sampled-trace scoring, drift (input / output / judge), cohort, sequential test / confidence sequence, pre-registration contract, CUPED.
- B. Sampling, p-value, AUC, PSI, KS, chi-squared.
- C. PR gate, deploy gate, canary, shadow, flag, rollback.
- D. SLO, SLI, error budget, blast radius, runbook, postmortem.

### 3. Chapter 01's "three time scales" table pairs a window with a sample size, with what each time scale catches, and with what each blocks. Which pairing matches the chapter?

- A. All three scales use the same window and the same sample size; only the thresholds differ.
- B. Canary / rollout stage: minutes–hours, 20–500 traces per window, catches new-change regressions on the shipped slice, blocks rollout progression. Drift monitor: hours–days, 1 000–100 000 traces, catches distribution-shift regressions, pages the on-call and can trigger a conditional auto-rollback. A/B experiment: days–weeks, full-experiment sample, catches product-decision effect sizes, blocks ship / kill / iterate.
- C. The canary scale is days–weeks; the A/B experiment is minutes.
- D. The drift monitor blocks rollout progression; the canary pages the on-call; the A/B experiment runs at minute cadence.

### 4. Chapter 02 names **four sampling strategies** that a real loop composes. A loop that boosts the sample rate on traces the safety filter flagged, but that then reports the raw mean of the sampled scores, has a bug. Which option matches the chapter's four strategies and the specific control the bug violates?

- A. Four strategies are **uniform-random**, **stratified per cohort**, **deterministic-hash on a stable id** (OTel's `TraceIdRatioBased`), and **bias-toward-interesting**. The bug is that bias-toward-interesting makes the sample *biased* unless the aggregator computes an **inverse-probability-weighted** estimator; chapter 02's scored row therefore carries `sample_weight` on every row and the aggregator reads it. Raw-mean of a biased sample is the wrong estimator — the bias is worth taking but the weighting is required.
- B. The four strategies are uniform, random, biased, and periodic; weighting is unnecessary if the boost multiplier is less than 10×.
- C. The deterministic-hash sampler is incompatible with stratified sampling; teams must pick one.
- D. Bias-toward-interesting is explicitly forbidden because it introduces bias; the only safe sampler is uniform random.

### 5. Chapter 02's scored-row schema is "boring but load-bearing." A junior engineer proposes dropping `judge_model_snapshot`, `rubric_hash`, `sample_weight`, and `cohort_keys` to shrink the row. Which option matches the chapter's rationale for keeping each?

- A. The columns are stylistic; any subset is fine so long as `score` is present.
- B. Dropping them is fine as long as you can reconstruct them later from the trace backend.
- C. `judge_model_snapshot` and `rubric_hash` are needed for chapter 03's **judge-drift attribution** (which snapshot / which prompt produced the score); `sample_weight` is needed for chapter 05's unbiased weighted estimator and effective-sample-size calculation; `cohort_keys` are needed for chapter 04's canary gate and chapter 06's A/B slicing. Each missing column silently breaks a specific downstream chapter.
- D. The schema is vendor-specific and the columns can be renamed per vendor; portability is not a goal.

### 6. Chapter 03 distinguishes **three drift levels**, each with a distinct runbook. One hard rule separates judge-drift from the other two. Which option matches the chapter?

- A. Judge drift never triggers a product rollback. The judge is **measurement infrastructure**; a measurement-layer alert calls for measurement-layer remediation — pin the judge snapshot, revert the rubric, re-calibrate against the gold set — not a change to the product. Input drift and output drift can escalate to a product-side decision after cohort attribution; judge drift ends at the eval team.
- B. All three drift types trigger auto-rollback by default; the operator must opt out per metric.
- C. Judge drift is the only type that triggers auto-rollback, because the measurement is suspect.
- D. Input drift and judge drift are the same thing — both measure "the world changed."

### 7. Chapter 03's test-choice matrix pairs a drift situation with a defensible test. A team is monitoring the frequency of `cohort_keys.locale` against a frozen two-week reference and wants a threshold-anchored dashboard the data-science team can read. Which option matches the chapter?

- A. KS two-sample on the raw locale strings.
- B. MMD with a Gaussian kernel, since locales are "high-dimensional."
- C. Population Stability Index (PSI) with fixed bins, read against the industry bands (< 0.1 stable, 0.1–0.25 moderate, > 0.25 significant) — ubiquitous in industry; a shared vocabulary with data-science teams. The bands are heuristic; anchor them per surface, not to the folk defaults.
- D. Benjamini–Hochberg; PSI is for Bayesian monitors only.

### 8. Chapter 03 is explicit that a drift monitor at nominal α = 0.05 fired across many metrics × cohorts × windows becomes a pager-generator without correction. Which option matches the chapter's prescribed correction and its rationale?

- A. Lower α to 0.0001 for every test and page on every result; this preserves power.
- B. Multiple-testing correction across the metric × cohort × window family is required. **Benjamini–Hochberg (BH)** is the production-scale default because **Bonferroni** is over-conservative when the tests are correlated. BH controls the family-wide false-discovery rate while preserving power on real signals.
- C. Correction is unnecessary if anytime-valid inference (chapter 05) is used per test; anytime-valid controls the family rate automatically.
- D. Drift alerts cannot be corrected; teams should accept the false-positive rate as "signal of complexity."

### 9. Chapter 04 compares **shadow eval** and **live-slice eval** and names the default sequence. Which option matches the chapter?

- A. Shadow eval mirrors a fraction of production requests through the candidate in parallel with production and **discards the candidate's reply from the user path** — answers "if this had shipped, would the score have moved?" with zero user-visible blast radius but roughly doubled inference cost, and is blind to user-visible latency and downstream tool effects. Live-slice eval actually routes a small fraction of traffic through the candidate — answers "is the served cohort healthy?" with real blast radius but observes latency and side-effects. Default sequence: shadow for one to four hours, promote iff shadow gate passes, live-slice at 1–5 % for four to twenty-four hours, promote iff live-slice gate passes, then progressive rollout.
- B. Shadow and live-slice are the same thing; the chapter uses the terms interchangeably.
- C. Live-slice has zero blast radius; shadow is user-visible.
- D. Shadow-only rollouts are sufficient for a model-snapshot bump because latency effects are irrelevant.

### 10. Chapter 04 adds a third clause to the mod-106 thresholds file at the canary gate: a **per-cohort delta**. A team sets the per-cohort delta equal to the aggregate delta and relaxes the absolute floor per cohort to "reduce false positives." Which option matches the chapter's rule?

- A. Both moves are fine; the gate should defer to the cohort owner.
- B. The per-cohort delta must be *looser* than the aggregate delta because per-cohort sample sizes are smaller and the CI is wider — setting the same delta per cohort is the recipe for a gate that fails on noise. The **absolute floor is not relaxed per cohort**: a cohort whose score falls below the floor is failing regardless of aggregate. Safety-metric floors keep the strictest per-cohort clause; the false-positive cost is a rolled-back deploy, the false-negative cost is a shipped safety regression — do not relax safety.
- C. Both clauses should be identical across aggregate and per-cohort; any other choice is "cherry-picking."
- D. The absolute floor should be relaxed to the p05 of the per-cohort distribution to control false positives.

### 11. Chapter 04 names **four rollback shapes**: code-only, model-version, retrieval-index, and the one this module adds. Which option matches the chapter?

- A. The fourth shape is "restart the pod"; it has no dependency on a flag system.
- B. The fourth shape is **feature-flag flip** — when the canary is behind a flag, flipping the flag off is the rollback. Sub-second effect; observable on the flag provider's dashboard; no re-deploy needed. The runbook per metric names whether the metric's rollback is a flag flip or a redeploy; the on-call reads that at 3 a.m., they do not derive it. The rollback contract is **rehearsed** — a gate that fires on Tuesday for the first time and the on-call cannot execute the rollback in five minutes is a broken contract regardless of whether the eval side was correct.
- C. The fourth shape is "declare an incident and rename the service"; it is used when the flag system is unavailable.
- D. There are only three rollback shapes; chapter 04 does not add one.

### 12. Chapter 05 explains why repeatedly running a fixed-`n` t-test on a sliding-window aggregate is a **pager-generator**, and prescribes the alternative. Which option matches the chapter?

- A. The fix is to raise α to 0.5 so that any deviation fires an alert.
- B. The fix is to run the t-test only on prime-numbered minutes to break autocorrelation.
- C. Continuous re-evaluation of a fixed-`n` p-value against accumulating data is **peeking**; under the law of the iterated logarithm the true Type-I rate approaches 1 as the observation period lengthens, so a nominal α = 0.05 monitor on an unbounded stream will *always* eventually see a `p < 0.05` window under the null. The fix is **anytime-valid inference** — procedures (mSPRT / GLR / confidence sequences) whose false-positive rate is controlled for the entire observation period, at any stopping time. The online loop's default is a confidence sequence on the metric mean; the fixed-`n` test is reserved for a single retrospective look.
- D. The fix is to replace the t-test with a one-sample z-test on the mean.

### 13. Chapter 05 recommends different anytime-valid procedures for different metric shapes. A team is monitoring (a) rubric scores in `[0, 1]` with unknown variance, (b) a binary refusal / no-refusal metric, and (c) wants the *change-point time* as an output on a rate metric. Which option matches the chapter's defaults?

- A. (a) Hoeffding CS; (b) Empirical-Bernstein CS; (c) mSPRT.
- B. (a) mSPRT on a Gaussian prior; (b) Empirical-Bernstein CS; (c) betting-style CS.
- C. (a) **Empirical-Bernstein (`eb_cs`)** confidence sequence — adaptively uses the observed variance and gives near-fixed-`n` width on high-variance metrics; (b) **Hoeffding CS** — the variance `p(1-p)` is bounded by `0.25` so Hoeffding is essentially tight on binary metrics; (c) **GLR** — a generalised likelihood ratio test can return both reject-null and the estimated change-point time on rate / count metrics.
- D. A single fixed-`n` t-test re-run every minute on all three; the "sequential" family is theoretical.

### 14. Chapter 05 ships one interface — `eval_delta(candidate_scores, reference_scores, alpha, null_delta, method)` — that both the drift monitor and the canary gate consume. The interface takes `(score, sample_weight)` pairs and returns a `SeqResult` with a `verdict` field. Which option matches the chapter's two rules about how this composes with multiple-testing correction?

- A. `alpha` in `eval_delta` is the family-wide FDR; multiple-testing correction is automatic.
- B. `alpha` in `eval_delta` is the **per-metric-per-cohort** rate; multiple-testing correction across metrics × cohorts is applied *outside* with a Benjamini–Hochberg pass before deciding to page. Anytime-valid inference controls Type-I rate *per test*; multiple-testing correction controls it *across* the family. Both are needed; neither replaces the other.
- C. Sample weights are ignored by `eval_delta`; weighting happens in the sampler only.
- D. `eval_delta` returns a boolean; `verdict` and the CI are not first-class outputs.

### 15. Chapter 06 names the **four layers** of the A/B stack and the two layers the eval program owns. A senior engineer proposes that the eval program also own the sample-size / MDE / power calculation and the novelty-effect correction. Which option matches the chapter's delegation boundary?

- A. The eval program owns all four layers once mod-107 is complete.
- B. The eval program owns **metric definitions** and **variance-reduction covariates** for its AI-specific metrics — the bottom two layers of the stack. **Experiment design** (sample-size / MDE / power, novelty-effect and primacy-effect correction, network interference / spillover, multi-experiment interaction, ship / iterate / kill on a mixed result) and the **experiment platform** itself are peer-owned — `model-evaluation-engineer` (peer, ML Engineering family, level 30) and `senior-ml-engineer` on the product team. Interfacing means publishing metrics as first-class KPIs, publishing CUPED covariates, filing the pre-registration bundle, and reading the platform's readout — not re-deriving the methodology.
- C. The peer owns metric definitions; the eval program owns experimental design.
- D. The eval program is not involved with the A/B platform at all.

### 16. Chapter 06 describes **CUPED**'s variance-reduction effect and the eval program's specific contribution to it. A team has a candidate covariate with historical `ρ = 0.6` between covariate and metric on the same unit-of-assignment. Which option matches the chapter's mechanics and the eval program's role?

- A. CUPED-adjusted metric is `Y_cuped = Y - θ · (X - E[X])` with `θ = Cov(Y, X) / Var(X)`; the variance of the treatment-effect estimator shrinks by a factor of `(1 - ρ²)`. At `ρ = 0.6` that is a 64 % reduction in required sample size. The eval program's role is to **supply the covariate** — usually the *same rubric score, measured on the same unit-of-assignment in a pre-experiment window* — and publish it to the A/B platform as a first-class metric; the platform's CUPED implementation handles the adjustment. The eval program does not implement the estimator.
- B. CUPED is a Bayesian shrinkage estimator; the eval program implements the full posterior inference in-house.
- C. CUPED shrinks variance by a factor of `ρ`; at `ρ = 0.6` that is a 40 % reduction.
- D. CUPED is a post-hoc correction applied after the readout, not before enrolment.

### 17. Chapter 07 is explicit that the three personas — PM, on-call, safety-reviewer — each need a distinct dashboard, not a "master dashboard." A team ships one dashboard with every chart on it and routes every alert to one Slack channel. Which option matches the chapter's prescribed channel-mapping and the anti-pattern this violates?

- A. One dashboard and one channel is correct; splitting is premature optimisation.
- B. **PM**: weekly email digest of the PM dashboard; no pages; Slack channel receives the digest link. **On-call**: PagerDuty (or Opsgenie) for severity=block; Slack `#surface-name-eval-alerts` for severity=warn; runbook link embedded in the payload. **Safety reviewer**: weekly review meeting with the safety-reviewer dashboard as the standing agenda item; ad-hoc escalation via a named channel like `#ai-safety-escalations`, **not** PagerDuty — safety escalations are policy work, not incident work. The anti-patterns the one-dashboard-one-channel approach triggers: every persona learns to filter out the channel and eventually all channels; Slack degrades to background noise; PagerDuty loses commanding authority when warns are routed to it.
- C. Only the on-call needs a dashboard; the PM and safety reviewer read PagerDuty.
- D. Safety escalations should always go to PagerDuty to maximise urgency.

### 18. Chapter 07 names a dashboard the **eval team** reads about itself. Which option matches the chapter's rationale and its listed panels?

- A. The eval team does not need a dashboard; the three persona dashboards cover everything.
- B. The **loop-health** dashboard. When the loop itself is degraded, the three persona dashboards are showing under-sampled numbers and none of the downstream trust holds. Panels: actual sample rate per surface vs. target; judge-tier composition (`f_OSS / f_mid / f_frontier`) vs. plan; monthly spend to date vs. cap; `judge_missed` rate per surface; aggregator lag per window size; alerts per severity per week; median time-to-runbook-resolution per severity. Rotate this dashboard through the eval team's stand-up.
- C. A "master dashboard" that combines every metric across all three personas.
- D. A per-rubric score matrix identical to the safety-reviewer view.

---

## Answer key

1. **B.** Chapter 01's "offline gate and online loop" table names the complementarity: the offline gate scores a pre-selected replay set on the artefact (change-induced regressions, blocks merge / canary promotion); the online loop scores a sample of live production traces on a sliding window (drift-induced regressions and scale-only regressions, fires alerts and can trigger auto-rollback or a page). A team that runs only one is blind to the other shape of regression.
2. **A.** Chapter 01's "Vocabulary the module reuses" section lists exactly these six: sampled-trace scoring, drift (input / output / judge), cohort, sequential test / confidence sequence, pre-registration contract, and CUPED. Each is defined in the chapter and reused across chapters 02–07.
3. **B.** Chapter 01's "What 'online' means at three time scales" table pairs the canary / rollout window (minutes–hours, 20–500 traces per window) with new-change regressions and rollout progression; the drift monitor (hours–days, 1 000–100 000 traces) with distribution-shift regressions and on-call paging / conditional auto-rollback; the A/B experiment (days–weeks, full-experiment sample) with product-decision effect sizes and the ship / kill / iterate decision. The same score stream feeds all three at different windows and thresholds.
4. **A.** Chapter 02's "The sampler" section lists the four strategies and the bias they combine: uniform-random (default baseline), stratified per cohort (per-cohort rate — ~30–50 scored traces per cohort per window), deterministic-hash (hash a stable id; keeps sessions consistent across turns and makes workers idempotent — OTel's `TraceIdRatioBased` is the reference), and bias-toward-interesting (boost on thumbs-down, tool-call errors, safety-filter triggers). The aggregator must do **inverse-probability weighting** on the biased stream; the scored-row schema therefore carries `sample_weight` on every row. "The bias is worth taking; the weighting is required."
5. **C.** Chapter 02's "The scored-row schema (source of truth)" section walks each column and names the downstream chapter it supports: `judge_model_snapshot` and `rubric_hash` for chapter 03's judge-drift attribution; `sample_weight` for chapter 05's unbiased weighted estimator and effective sample size `(Σw)² / Σw²`; `cohort_keys` for chapter 04's canary gate and chapter 06's A/B slicing; `cost_usd` for the mod-111 cost roll-ups. "The schema is boring but load-bearing; treat it that way."
6. **A.** Chapter 03's "Judge drift: monitoring the judge itself" section states this explicitly: "Judge-drift alerts must not trigger a rollback. The judge is measurement infrastructure; a measurement-layer alert calls for measurement-layer remediation (pin the judge snapshot, revert the rubric, re-calibrate), not a change to the product. Runbooks for judge drift end at the eval team, not at the on-call for the product surface." Exercise-02 reinforces this — the three judge-drift runbooks explicitly forbid product-side rollback.
7. **C.** Chapter 03's "Choosing the test: a decision matrix" table pairs a categorical / bucketed attribute wanting a threshold-anchored monitor with **PSI** against fixed bins, read against the industry bands (< 0.1 stable, 0.1–0.25 moderate shift, > 0.25 significant shift). The chapter is explicit the bands are heuristic and not universally correct — anchor them per surface, not to the folk defaults.
8. **B.** Chapter 03's "Thresholds and severity, not just test statistics" section quantifies the pager-generator effect (10 metrics × 20 cohorts × 24 windows / day at α = 0.05 fires ~2 400 times / day) and prescribes multiple-testing correction. Benjamini–Hochberg is the production-scale default; Bonferroni is over-conservative when the tests are correlated. Chapter 05 reinforces that anytime-valid inference controls Type-I rate *per test* and multiple-testing correction controls it *across* the family — they are complementary, not alternatives.
9. **A.** Chapter 04's "Shadow, live-slice, and the two questions each answers" section states exactly this: shadow eval answers "if this candidate had shipped, would the score have moved?" at zero user-visible blast radius but doubled inference cost on the shadowed slice, blind to user-visible latency and downstream tool effects; live-slice eval answers "is the shipped version healthy on the shipped cohort?" with blast radius equal to the slice but visible latency and cascading-effect coverage. Default sequence: shadow (1–4 h) → promote iff pass → live-slice at 1–5 % (4–24 h) → promote iff pass → progressive rollout.
10. **B.** Chapter 04's "Per-cohort thresholds: absolute floor and delta" section states both halves of the rule: the per-cohort tolerance is *looser* than the aggregate delta (smaller per-cohort n, wider CI — same tolerance fails on noise), but the absolute floor is *not* relaxed per cohort (a cohort below floor is failing regardless of aggregate), and safety-metric floors are the strictest per-cohort clause. "Do not degrade the safety floor to reduce false positives — the false-positive cost is a rolled-back deploy, the false-negative cost is a shipped safety regression."
11. **B.** Chapter 04's "Rollback shapes at the online loop" section names the fourth shape — feature-flag flip — as what the online loop adds to mod-106's three (code-only, model-version, retrieval-index). Sub-second effect; observable on the flag provider's dashboard; no re-deploy. The chapter also reinforces that the rollback contract is **rehearsed** ("a gate that fires on Tuesday for the first time and the on-call cannot execute the rollback in five minutes is a broken contract regardless of whether the eval side was correct") and that the runbook per metric names which shape applies.
12. **C.** Chapter 05's "Why peeking is fatal, quantified" section states the mathematical result (law of the iterated logarithm → true Type-I rate approaches 1 under continuous monitoring with fixed-`n` tests) and the empirical anchors (~20 % at N=1 000, ~30 % at N=10 000 against a nominal 5 %). The prescribed fix is anytime-valid inference: mSPRT, GLR, or confidence sequences. "The recommended default is a bounded-variable confidence sequence on the metric mean, per cohort, per metric. The canary gate declares FAIL iff the upper bound on the delta-vs-reference is below -|Δ|; the drift monitor declares PAGE iff the CS excludes the reference-window mean."
13. **C.** Chapter 05's "Betting-style confidence sequences" and summary sections pair the three metric shapes with their recommended procedures: Empirical-Bernstein CS (`eb_cs`) for bounded rubric scores `[0, 1]` with unknown variance (adaptively uses observed variance; near-fixed-`n` width on high-variance streams); Hoeffding CS for binary metrics because `p(1-p) ≤ 0.25` makes Hoeffding essentially tight; GLR when the change-point time is needed as output on rate / count metrics.
14. **B.** Chapter 05's `eval_delta` interface description and its "Multiple testing across metrics and cohorts" section make both rules explicit: `alpha` in `eval_delta` is the per-metric-per-cohort rate; BH correction across the current family is applied outside, before paging. "Anytime-valid inference controls Type-I rate per test; multiple-testing correction controls it across the family. Both matter; neither replaces the other." Chapter 05 also notes that `(score, sample_weight)` pairs flow through to `n_effective` and the running mean.
15. **B.** Chapter 06's "The eval program's contribution to the A/B stack" diagram and "The delegation boundary" section name exactly these two eval-program rows (metric definitions, variance-reduction covariates) and the five peer-owned topics (sample-size / MDE / power, novelty / primacy effects, network interference / spillover, multi-experiment interaction, ship / iterate / kill on a mixed result). "The peer's job is to defend the methodology of the readout. The eval program's job is to defend the metric the readout is computed on. Both defences are load-bearing."
16. **A.** Chapter 06's "CUPED: variance reduction from pre-experiment data" section walks the formula (`Y_cuped = Y - θ · (X - E[X])`, `θ = Cov(Y, X) / Var(X)`, variance reduction `(1 - ρ²)` on the treatment-effect estimator), gives the sample-size numbers (`ρ = 0.6` → 64 % reduction, `ρ = 0.8` → 82 %), and names the eval program's specific role: supply the covariate (usually the same rubric score on the same unit-of-assignment in a pre-experiment window — `ρ` is typically 0.4–0.7) and publish it to the platform as a first-class metric; the platform applies the adjustment.
17. **B.** Chapter 07's "Alert channels: match the channel to the persona" section prescribes exactly this mapping: PM gets a weekly email digest (no pages); on-call gets PagerDuty for severity=block and Slack for severity=warn with runbook link embedded; safety reviewer gets a weekly review meeting and a named ad-hoc escalation channel (not PagerDuty, because safety escalations are policy work, not incident work). The one-dashboard / one-channel pattern triggers the chapter's named anti-patterns: all personas subscribed to all channels filter out most and eventually all; every alert going to Slack degrades Slack to background noise and dilutes PagerDuty.
18. **B.** Chapter 07's "The eval program's own dashboard" section names the loop-health dashboard and lists the seven panels verbatim (actual sample rate vs. target, tier composition, monthly spend vs. cap, `judge_missed` rate, aggregator lag, alerts per severity per week, median time-to-runbook-resolution). "When the loop is degraded, the personas' dashboards are showing under-sampled numbers and none of the downstream trust holds. Rotate this dashboard through the eval team's stand-up."
