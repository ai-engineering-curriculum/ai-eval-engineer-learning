# quiz-01: Eval-Gated CI/CD for Prompts, Chains, and Agents

**Estimated time:** 15–20 minutes
**Covers:** chapters 01–06 of this module.

Answer each question, then check the key at the bottom. Explanations cite the chapter the answer comes from so you can re-read the relevant section if an answer surprised you.

---

## Questions

### 1. Chapter 01 draws a sharp line between an **eval gate** and two things it is *not*. Which pairing matches the chapter?

- A. An eval gate is a dashboard that the on-call reviews once a week; a unit test is a dashboard rendered on CI.
- B. An eval gate is a stage that blocks a change on a pass/fail decision against pre-registered thresholds; it is **not** a dashboard (passive — someone must look at it) and **not** a unit test (asserts a stochastic system against a rubric on a replay set with a statistical threshold, not an equality check on deterministic behaviour).
- C. An eval gate is a unit test for LLMs, with exact-match assertions on reference outputs.
- D. An eval gate is a Slack alert; dashboards and unit tests are its implementation details.

### 2. Chapter 01 lists **five properties** a serviceable gate must have, each mapped to a later chapter. Which option is the chapter's actual list?

- A. Reproducible, pre-registered, declarative, runnable from CI, wired into deploy.
- B. Fast, cheap, dashboarded, Slack-integrated, auto-merging.
- C. Trace-based, judge-based, rubric-based, cost-aware, latency-aware.
- D. Pre-commit, PR, deploy, canary, rollout.

### 3. Chapter 01 names **three gate points** in the life of a change. Which statement matches the chapter's table?

- A. Pre-commit blocks the merge; the PR gate blocks the canary; the deploy gate blocks `git commit`.
- B. Pre-commit is a cheap smoke suite (advisory or blocks `git commit` if the team accepts the hook); the PR / merge gate runs the full offline suite and blocks merge to main; the deploy gate runs against the built artefact and blocks canary + progressive-rollout stages.
- C. Only the deploy gate is required; the other two are theatre.
- D. The three gates must run *different* eval configs; sharing the config across gates is explicitly discouraged.

### 4. Chapter 02 insists you **pin four things** so two CI runs on the same commit produce the same pass/fail decision. Which quadruple matches?

- A. Rubric, judge, dashboard URL, Slack channel.
- B. Model version + snapshot (plus `system_fingerprint` where the vendor emits it), sampling seed + decoding parameters, retrieval index hash, tool stubs / mocks.
- C. Prompt file hash, chain-wiring hash, agent-loop budget, PR author.
- D. GitHub commit SHA, CI runner image, Node version, Python version.

### 5. A PR adds a new fixture by **bulk-refreshing the `reference` field with whatever the current model produced on the previous run's `recorded_output`**. Chapter 02 names this failure mode and prescribes a specific control. Which pair is right?

- A. The "cold-start" problem; fix by raising the judge model's temperature.
- B. The **"insta-approve" trap** (golden-file snapshot antipattern applied to trace fixtures); fix by holding `reference` and `recorded_output` as separate fields on purpose and routing any `reference` change through a rubric-aware CODEOWNERS reviewer — never bulk-promote `recorded_output` to `reference` without human review.
- C. "Benchmark leak"; fix by rotating the judge model every quarter.
- D. "Sampling drift"; fix by rewriting the fixture to a synthetic prompt.

### 6. Chapter 02 names **four selection strategies** for sourcing fixtures from production traces and ranks one of them as the single largest source of long-term suite value. Which option matches the chapter's ranking?

- A. Synthetic LLM-generated fixtures are the top source; incident back-fills are a nice-to-have.
- B. Benchmark prompts (MMLU, HELM) are the top source; traces are the fallback.
- C. **Regression back-fills from incidents are the single largest source of long-term value**; sampled representative traffic, hand-authored edge cases, and judge-uncertainty frontier examples round out the four strategies. Chapter 03's runbook enforces "every incident adds a fixture".
- D. Fixtures from the mod-104 calibration gold set are the top source.

### 7. Chapter 03 lists **four threshold shapes**. Which option matches the chapter's rule of thumb for which shape fits which risk profile?

- A. Always use absolute thresholds — delta thresholds are "statistical noise."
- B. **Delta vs baseline for quality metrics on established surfaces** (catches drift the absolute floor cannot); **absolute for cost / latency SLOs** (the SLO is the number); **composite** when both apply; **distribution / tail** (e.g., `p05 >= 0.60`, `count(score < 0.5) <= 3`) when a small number of very bad outputs is worse than a small average drop — especially for safety and refusal.
- C. Composite thresholds are the only valid shape; the other three are a gradual introduction.
- D. Distribution thresholds are only for cost; quality always uses a mean.

### 8. Chapter 03's `warn` vs `block` discussion includes a specific mechanism to prevent `warn` from becoming forever. Which option matches the chapter?

- A. The team votes monthly on which metrics stay at `warn`.
- B. A new threshold ships at `warn` **with a mandatory `block_by: <date>` field**; on that date, if the severity is still `warn`, the CI job itself fails — forcing a promote-or-revise decision. The percent of metrics still at `warn` is a monitored SLI on the program itself (> 25% is a smell).
- C. `warn` is removed from the schema entirely — the only valid severity is `block`.
- D. `warn` is renamed to `info` every quarter.

### 9. Chapter 03 says every metric in the threshold file **must have a runbook**, and lists five sections it must contain. Which option matches?

- A. Metric id, owner email, Slack channel, PagerDuty rotation, dashboard URL.
- B. **What the metric measures** (in one sentence), **why the threshold is what it is** (with cited evidence — a mod-104 calibration table, a mod-107 regression, a stakeholder ask), **first step** when it fires (the concrete command or query, not "investigate"), **common causes** (three or four historical movers with one-line diagnostics), and **escalation** (who to page if unresolved within N hours).
- C. Markdown-formatted apology, retrospective link, three bullet points of "what we learned", and a diagram.
- D. Only the first step is required; the other four are "aspirational".

### 10. Chapter 03 leans on **CODEOWNERS** as the enforcement contract behind pre-registration. Which pairing matches the chapter?

- A. CODEOWNERS is a GitHub UI nicety that has no effect on the merge decision.
- B. CODEOWNERS routes threshold-file, rubric, runbook, and fixture changes to a named eval team's review — so a prompt-change PR **cannot silently loosen a threshold or promote `recorded_output` to `reference` in the same commit**. Without CODEOWNERS, the pre-registered file is a suggestion.
- C. CODEOWNERS replaces the threshold file; the thresholds live in CODEOWNERS comments.
- D. CODEOWNERS is optional and is replaced by Slack approvals in most teams.

### 11. Chapter 04 compares the **four runner shapes** (Promptfoo YAML, DeepEval pytest, vendor SDK runners, home-grown). Which statement matches the chapter's recommendation and trade-offs?

- A. Home-grown is the default; frameworks are a last resort.
- B. **Default: Promptfoo for the PR gate** (shortest path from zero to a PR-comment-posting gate; most immediately code-reviewable YAML); **DeepEval** is a co-equal choice if the team already lives in pytest; **vendor SDK runners (Braintrust / Weave / Langfuse / LangSmith)** earn their keep on rich diff review and historical rollups and are the natural release-gate view if the team already runs that vendor for mod-102 traces; **home-grown is reserved for multi-turn and trajectory rubrics** the frameworks do not cover — and even then only for the scorer, not the CI wiring.
- C. The vendor runners are strictly better than Promptfoo on every axis.
- D. DeepEval and Promptfoo are not safe to run in the same job and must never be combined.

### 12. Chapter 04 is explicit that **thresholds must not be duplicated per runner**. Which option matches the chapter's two patterns for keeping `thresholds.yaml` as a single source of truth, and which one does chapter 05's PR gate actually use?

- A. **Loader macro** — a small `thresholds.py` module every runner calls via a JavaScript / Python shim — or **emit-then-check** — each runner emits raw per-fixture scores, a downstream `apply-thresholds.py` script reads the emitted JSON plus the threshold file, applies the pass/fail, and exits with the CI status. Chapter 05's PR gate uses **emit-then-check** because it keeps runner-specific complexity out of the shared thresholds config and lets you run Promptfoo + DeepEval in parallel against one threshold file.
- B. Hard-code the thresholds in each runner's config; the duplication is "a feature, not a bug".
- C. Thresholds live in Slack; both runners are configured to poll Slack every 10 minutes.
- D. Only the loader-macro pattern is valid; emit-then-check is explicitly deprecated.

### 13. Chapter 05 walks the **minimum viable `eval-gate.yml`** workflow. Which combination of practical rules matches the chapter?

- A. Run on `on: push`, every file path, no timeout, unlimited concurrency, bake the production API key in the workflow YAML.
- B. Trigger on `pull_request` with a **tight `paths` filter** (prompts, chains, agents, tools, eval directory, and the workflow file itself); `concurrency: cancel-in-progress: true` keyed on `github.head_ref` so rebases do not pay N× for the eval; explicitly-scoped **least-privilege permissions** (`contents: read`, plus `pull-requests: write` and `checks: write` where required); a hard `timeout-minutes` budget around 15 minutes; a **judge-response cache** keyed on fixture + rubric hashes; and a **sticky** PR comment (one comment, updated in place) linking to the runbook per failing metric.
- C. Include the API key as a plaintext env var so other workflows can reuse it.
- D. Run on `**/*` paths — any change should re-run the full eval, including a README edit.

### 14. Chapter 05 insists the **PR comment report** has six named sections. A reviewer opens a PR and sees a wall of raw JSON with no runbook link. Which pair of fixes matches the chapter's prescribed report shape?

- A. The report is fine — raw JSON is more "machine-readable"; reviewers should parse it.
- B. The reviewer should open the vendor UI; the PR comment is a formality.
- C. The report must be Markdown with (1) **a header carrying the pin fingerprint** — commit, gate-config version, model + `system_fingerprint`, retrieval index hash, judge model; (2) a **summary table** (current / baseline / delta / threshold / severity / verdict), sorted blockers-first with the words `PASS` / `FAIL`; (3) a **top-regressions** section listing the 3–5 worst-moving fixtures per failed metric *with the judge's rationale*; (4) a **pin-diff vs main** section explicitly surfacing any snapshot / judge / index change; (5) **runbook links** per failing metric; (6) a **warn-severity separate section** so advisory findings don't clutter the main verdict. Every fact is machine-produced from `pr-eval.json` + `thresholds.yaml` + the pin header.
- D. The PR comment should only list `PASS` / `FAIL`; detail belongs in a separate ticket.

### 15. Chapter 05 explains why a second workflow runs on **`push` to `main`** after the merge, in addition to the PR gate. Which option matches the chapter's two reasons?

- A. Redundancy for its own sake; running the eval twice doubles confidence.
- B. The first reason is that the PR gate computes the delta against `main`'s baseline — once merged, the baseline is *this* commit, so the push job re-writes the baseline artefact for the next PR to compare against. The second reason is that some large / long-tail suites (safety, adversarial) are **too expensive for every PR** and only run post-merge on a schedule.
- C. GitHub requires it by policy.
- D. The push-job gate is the only gate that blocks the merge; the PR gate is ornamental.

### 16. Chapter 06 names **three deploy-gate stages**, each with a different runner, budget, and blocking severity. A green PR gate just merged. Which option matches chapter 06's stages and what each blocks?

- A. One stage: full rollout. There is no canary.
- B. **Stage 1 — offline pass on the built artefact** (re-runs the eval config against the exact image / bundle / model that will ship; blocks promotion to canary; catches build-time dependency drift and vendor snapshot drift between merge and build). **Stage 2 — canary** (shadow + live-slice eval scored by the mod-107 online judge on sampled canary traces; blocks progression past canary). **Stage 3 — progressive rollout** (per-stage gate on each newly-included cohort; auto-rollback or auto-halt on blocker; stage advances only while the gate stays green).
- C. Three stages, but every stage must use a *different* threshold file to avoid "confirmation bias".
- D. Three stages, each owned by the eval team; the platform team is not involved.

### 17. Chapter 06 compares **shadow eval** and **live-slice eval** at the canary stage. Which pairing matches the chapter?

- A. Shadow eval = mirror a fraction of real production requests through the *new* candidate in parallel with production **without returning the candidate's reply to the user**, score both replies with the online judge — blast radius zero but costs doubled inference on the shadowed slice; answers *"if this had shipped, would the eval scores have moved?"* **Live-slice eval** = actually *serve* a small cohort (1% of tenants / 5% of sessions) through the new candidate and score the served replies — observes user-visible impact (latency, downstream tool effects) at the cost of real exposure on the slice. Common pattern: shadow first, then live-slice, both required to pass thresholds before promotion.
- B. Shadow and live-slice are synonyms; pick whichever is easier to pronounce.
- C. Shadow eval always ships the candidate to 100% of traffic; live-slice is a 0% control.
- D. Live-slice eval has zero blast radius; shadow eval is user-visible.

### 18. Chapter 06 defines the **interface** the eval program hands the platform team as a specific set of artefacts, and is explicit that this is *not* "the eval team owns the deploy pipeline". Which option matches the chapter's four artefacts?

- A. A single large Python service that wraps Argo / Spinnaker / LaunchDarkly.
- B. **A gate script per stage** (`offline.sh` / `canary.sh` / `rollout-stage.sh`, each exits 0/non-zero and writes a structured JSON result, env-injected inputs, no coupling to the deploy pipeline); **a machine-readable JSON result schema** (`verdict`, `metrics[]`, `failures[]`, `pin_diff`, `runbook_urls[]`); **a runbook per gate** (chapter 03 shape, extended with deploy-pipeline specifics: which pipeline stage fired, how to rollback, how to re-promote); **a rehearsed, idempotent rollback contract** — a single documented command (image tag pin, flag flip, index restore) that the platform team runs to reverse the change.
- C. A Slack channel and a wiki page.
- D. The eval program owns the deploy pipeline; the platform team is a stakeholder.

### 19. Chapter 06 lists **three shapes of rollback** for an LLM app, each with its own prerequisites. The canary gate fires because a new chunker + embedding model shipped and faithfulness regressed. Which rollback shape matches, and what prerequisite does chapter 06 insist on?

- A. **Code-only rollback** — revert the merge commit and redeploy the previous image.
- B. **Model-version rollback** — flip the model snapshot pin to the previous `-YYYY-MM-DD` and redeploy; prerequisite is that the platform team holds the previous snapshot's pin as an artefact.
- C. **Retrieval-index rollback** — point the retrieval index pointer back at the previous build; prerequisite is that the previous index build still exists (write down a retention rule, e.g., "keep the last 3 indices"). The runbook per metric names which of the three shapes applies — a gate that fires without stating the rollback shape leaves the on-call to figure it out at 3am.
- D. All rollbacks are blue/green code rollbacks; the chapter explicitly rejects the model-version and retrieval-index shapes.

### 20. Chapter 06 covers **feature flags** as a canary and rollback knob. Which option matches the chapter's rule about what flags do and do not change?

- A. Feature flags remove the need for the gate — if a flag is on, the eval is unnecessary.
- B. **Flags do not remove the need for the gate; they change the mechanism by which the gate acts.** As a canary knob, the artefact ships with the candidate behind the flag and the flag controls the slice — the canary script scores traces from the flag-on cohort. As a rollback knob, a failing gate flips the flag off (rollback in seconds, observable on a dashboard) without a re-deploy — with the explicit trade-off that **the deploy artefact does not roll back**, so the *next* deploy still contains the change. Either shape is fine; make one of them explicit in the runbook.
- C. Flags are explicitly forbidden by chapter 06.
- D. Flags are only a dashboard concern and have no interaction with the gate.

---

## Answer key

1. **B.** Chapter 01's "The eval gate: definition and non-definition" section states exactly these two non-definitions: an eval gate is *not* a dashboard (dashboards are passive, gates are active) and *not* a unit test (rubric + replay set + statistical threshold, not equality on deterministic behaviour). Options A, C, D all mis-attribute the properties.
2. **A.** Chapter 01's "The five properties of a serviceable gate" section lists exactly these five, each tagged with the chapter that builds it: reproducible (ch. 02), pre-registered (ch. 03), declarative (ch. 04), runnable from CI (ch. 05), wired into deploy (ch. 06). Option D confuses the three *gate points* with the five *properties*.
3. **B.** Chapter 01's "three gate points" table pairs pre-commit (advisory, optional block on `git commit`), PR / merge gate (blocks merge to main), and deploy gate (blocks canary + progressive-rollout stages). The three gates deliberately re-use the **same** eval config (chapter 04); the difference is runner, budget, and blocking severity — option D inverts this.
4. **B.** Chapter 02's "The four things you always pin" section: model + snapshot (`gpt-4o-2024-11-20`, not `gpt-4o`; `system_fingerprint` where available), sampling seed + decoding parameters, retrieval index hash (SHA-256 over `(doc_id, doc_version_hash)` plus index build parameters), and tool stubs keyed by tool name + argument hash. Miss any one and two CI runs on the same commit flake.
5. **B.** Chapter 02's "Golden files, snapshot testing, and the 'insta-approve' trap" section names this failure mode explicitly and prescribes two controls: (1) **never store the current model output as ground truth without human review** — `reference` is what the surface *should* produce, `recorded_output` is what it *did* produce; keep them separate on purpose; (2) treat a fixture update as a **semantic change** that requires rubric-aware CODEOWNERS review. Bulk-refreshing `reference` from `recorded_output` is the tell that the pattern has broken.
6. **C.** Chapter 02's "Sourcing fixtures from production traces" section lists the four strategies in decreasing order of importance and names **regression back-fills** as the single largest source of long-term suite value — every incident adds a fixture that would have caught it; chapter 03's runbook makes this a hard contract, not a soft one. Sampled traffic, hand-authored edge cases, and judge-uncertainty frontier examples round out the four.
7. **B.** Chapter 03's "Threshold shapes" section states the rule of thumb verbatim: **delta for quality**, **absolute for cost / latency SLOs**, **composite when both apply**, **distribution / tail** when a small number of very bad outputs matters more than a small average drop — specifically for safety and refusal. Option A inverts the rule; options C and D reject shapes the chapter requires.
8. **B.** Chapter 03's "`warn` vs `block`" section defines this exact mechanism: every new `warn` threshold ships with a mandatory `block_by: <date>` field that the CI job reads; on the date, if the severity is still `warn`, the gate fails, forcing a promote-or-revise decision. The chapter also notes that the percent of metrics at `warn` is a monitored SLI on the eval program itself, with > 25% treated as a program-health smell (handed to mod-112 chapter 03).
9. **B.** Chapter 03's "The runbook: what to write, where it lives" section lists these five parts verbatim, in this order. The chapter is explicit that step 3 must be "run `X`, look at `Y`" and not "investigate". If a runbook is missing when the gate fires, the CI check itself flags it as a gate config bug — no metric ships without a runbook.
10. **B.** Chapter 03's "CODEOWNERS and the review contract" section names threshold file, rubric files, runbook files, and fixture files as CODEOWNERS-protected, and spells out the consequence: a PR that loosens a threshold or promotes `recorded_output` to `reference` requires eval-team review, surfaced as a required check on the PR. Without CODEOWNERS, the pre-registered threshold file is a suggestion.
11. **B.** Chapter 04's framework bake-off criteria table and its "Default recommendation" paragraph say exactly this: Promptfoo for the PR gate as the shortest path; DeepEval is co-equal for pytest-fluent teams; vendor runners earn their keep on diff review and historical rollups and are the natural release-gate view if the team already uses the vendor for mod-102 traces. Home-grown is reserved for the two shapes the frameworks still miss (multi-turn dialog, trajectory rubrics) — and even there only for the **scorer**, never the CI wiring, because "the CI wiring is where you want the framework's work."
12. **A.** Chapter 04's "Reading the threshold file from every runner" section names exactly two patterns — loader macro and emit-then-check — and prefers emit-then-check for portability. Chapter 05's PR-gate workflow calls `python eval/apply_thresholds.py --scores pr-eval.json --thresholds eval/thresholds.yaml` after the runner emits raw scores, which is the emit-then-check pattern. This is what lets Promptfoo and DeepEval run in parallel against one threshold file.
13. **B.** Chapter 05's "Minimum viable workflow" and "Handling secrets, budget, and rate limits" sections list every one of these practices: tight `paths` filter, `concurrency: cancel-in-progress`, least-privilege `permissions`, 15-minute `timeout-minutes`, judge-response cache keyed on fixture + rubric hashes, and a sticky PR comment via `marocchino/sticky-pull-request-comment@v2` or equivalent. A dedicated low-cap API key, capped concurrency, and no secret concatenation into log lines are additional practical rules in the same section.
14. **C.** Chapter 05's "The PR report: what the reviewer actually reads" section lists these six sections in exactly this order, and insists every fact on the report is machine-produced from `pr-eval.json` + `thresholds.yaml` + the pin header — nobody types the report. The pin-diff section is called out specifically because it saves "the reviewer twenty minutes of confusion when a metric moved for a non-code reason."
15. **B.** Chapter 05's "PR-gate vs push-to-main-gate" section states exactly these two reasons: the push job rewrites the baseline artefact that the *next* PR's delta threshold compares against, and some long-tail suites (safety / adversarial) are too expensive for every PR so they run post-merge on a schedule. The push-gate job is not the merge-blocker; the PR gate is.
16. **B.** Chapter 06's "Three deploy-gate stages" table pairs offline (full replay set vs built artefact; blocks canary promotion), canary (shadow + live-slice vs sampled production traffic scored by the mod-107 online judge; blocks progression past canary), and progressive rollout (per-stage gate on each cohort; auto-rollback or auto-halt on blocker; advance only while green). All three use the same eval config (ch. 04) and same threshold file (ch. 03); the difference is runner, budget, and blocking severity.
17. **A.** Chapter 06's "The canary: shadow eval vs live-slice eval" section states exactly these two shapes. Shadow is safer (zero user impact) but costs doubled inference and cannot observe user-visible latency / tool effects; live-slice observes those at the cost of real user exposure on the slice. The common pattern the chapter gives is "shadow first for one hour, then live-slice for four hours", both scored and both required to pass before promotion.
18. **B.** Chapter 06's "The interface: what the eval program hands the platform team" section names these four artefacts verbatim and is explicit that this is "not 'the eval team owns the deploy pipeline' — it is a small set of scripts and JSON documents the platform team's existing tooling reads." The chapter's analogy is the database-migration contract: migration scripts on the eval side, mechanism to run / monitor / rollback on the platform side.
19. **C.** Chapter 06's "Rollback in an LLM app" section names the three rollback shapes — **code-only** (revert + redeploy), **model-version** (flip the snapshot pin; previous snapshot must still be held by the platform team), and **retrieval-index** (roll back the index pointer; previous build must still exist, which requires a retention rule like "keep the last 3 indices"). A new chunker + embedding is a retrieval-index rollback. The chapter's rule is that the per-metric runbook names which shape the rollback is — otherwise the on-call is deciding at 3am.
20. **B.** Chapter 06's "Coordinating with feature flags" section states exactly this: flags do not remove the need for the gate; they change the *mechanism* by which the gate acts. Flag-as-canary-knob and flag-as-rollback-knob are both valid, and the explicit trade-off of flag-as-rollback is that the deploy artefact does not roll back with the flag — the *next* deploy still contains the change — which must be documented in the runbook.
