---
name: honest-eval
description: >-
  Anti-self-deception backtesting and sandbox experiments for AI skills,
  workflows, templates, guardrails, review prompts, or model/routing switches:
  blind sandbox replays, paired TPR/TNR checks, mutation experiments, and
  meta-evals. Trigger on backtest, eval experiment, blind sandbox replay,
  mutation test, or guardrail evaluation. Skip routine unit tests, product E2E
  tests, financial/trading backtests, one-off low-risk tasks, and single
  read-only reviews.
---

# Anti-Self-Deception Backtesting & Experiments (`honest-eval`)

A portable Agent Skill for testing hybrid **"AI + rules + templates + scripts"** systems before shipping—combining **historical backtesting**, **blind sandbox experiments**, and **meta-evaluation** without fooling yourself with leaked answers, synthetic green lights, or bloated eval suites.

When starting a run, copy the bundled minimal template:
`templates/eval-run-template.md`.

---

## 1. Scope Gate (Avoid Over-Engineering)

- **Skip when**:
  - Routine small code bugs (use normal unit tests)
  - Web/App end-to-end product features (use dedicated E2E tests)
  - Financial or quantitative trading backtests
  - One-off, low-cost, reversible tasks (running it once is faster than building an eval)
  - Single-shot read-only reviews
- **Use only for 3 high-leverage changes**:
  1. Creating or majorly revising reusable **skills, workflows, starter templates, or review prompts**;
  2. Writing or majorly revising **deterministic check scripts, gate rules, or automated guardrails**;
  3. Switching **core models, reasoning tiers, or routing strategies**.

---

## 2. Three Targets & Anti-Self-Deception Rules

### A. Testing the "Doer" (Executor): Can a clean agent follow the new workflow/template smoothly and reliably?

- **Capability climbing vs. regression floor & saturation**:
  - Exploring a new capability can start with low pass rates to expose gaps; existing regression baselines must stay near 100%.
  - **Once capability tasks consistently hit 100% (eval saturation), graduate them into the regression set and add harder tasks.**
  - Account for LLM stochasticity: use `pass@k` (succeeds at least once in `k` tries) for exploration/R&D, and `pass^k` (succeeds `k` times in a row) for reliable automation or gates.
- **Trajectory audit (prevent "right output, broken path")**:
  - Grade primarily on the final outcome rather than rigid step-by-step matching.
  - **Always inspect the full execution trajectory on failures** (distinguish agent mistakes from overly rigid tests), and **spot-check trajectories even on green runs** to catch privilege abuse, bizarre detours, or retry loops.
- **Per-slice floors + routine negatives (prevent "fix A, break B")**:
  - Never let a global average mask regression in a specific task slice. Track pass/total per slice, and include routine negative cases ("should NOT trigger / should NOT over-intervene").
  - Both slices and negatives count toward the 20–30 case cap. For small slices, report raw `passed / total` and inspect failures directly—do not make statistical claims.
- **Mandatory "Blind Sandbox Replay" experiment for new artifacts**:
  - Whenever you create a new template, guide, or workflow based on past failures, **never pass a sub-second mock test with hardcoded fixture data as proof of real usability**.
  - Pick real historical prompts, run a clean agent in an isolated sandbox with old reports, `git` history, cross-project memory, and checker source code completely stripped. Give it only: `original prompt + new instructions + blank template + check command`. Let it search, fill, and fix errors from scratch until green, and verify the trace for zero answer leakage.
- **Real tools first & side-effect isolation (applies to all 3 targets)**:
  - Run real commands/scripts in an isolated environment instead of static mocked tool responses (mocks hide real error formats, timeouts, and state drift).
  - **Never attach production credentials or production write endpoints.** External sends, paid calls, and irreversible actions must be dry-run or safely stubbed—explicitly labeled as such and excluded from real-UX proof.
- **Synthetic data red line**:
  - Synthetic data may only generate diverse, noisy user inputs. Never fabricate system responses (always run them through the real pipeline—except explicitly labeled side-effect stubs above and mutation injection in Section 2.C).
- **4 mandatory process metrics to report**:
  1. Actual wall-clock time;
  2. Number of errors and fix rounds;
  3. Exact places where instructions or templates caused friction;
  4. Unboxed diff against historical ground truth (extra catches / misses; adjust for time-sensitive facts; do a quick human skim for readability).

### B. Testing the "Catcher" (Detector): Can scripts, rules, or reviewers catch real historical mistakes on their own?

- **Triage failures into 4 buckets first**:
  1. Mechanically verifiable format/tool errors -> **write deterministic code first** (do not pay an LLM to judge what code can assert);
  2. Reproducible semantic/logic blind spots -> add to the detector eval set;
  3. One-off situational context or temporary personal preference -> **never hard-code into a permanent regression set**;
  4. **Capture the raw scene**: whenever a real failure worth keeping happens, save the unspoiled `original input + raw AI output` immediately (**redact credentials and personal/customer data first, keep everything else intact**)—do not rely solely on compressed post-mortems.
- **5 anti-self-deception rules**:
  1. **Pair bad cases with known-good outputs (ban blended accuracy)**:
     Use binary `Pass / Fail + 1-sentence reason` (no vague 1–5 scales). Always report **True Positive Rate (TPR: real bugs caught)** and **True Negative Rate (TNR: good outputs passed without false alarms)** separately.
  2. **Three-way split to prevent memorization**:
     - `Train`: a handful of clear positive/negative anchors (allowed in prompts).
     - `Dev`: tuning set used to inspect disagreements and refine rules/prompts (never paste into prompts).
     - `Frozen Test`: hidden holdout evaluated **once** after finalizing to estimate real performance—if you tune against it, it is contaminated and void.
  3. **Blind the outcome to prevent hindsight bias**:
     Strip out human correction quotes, post-mortem summaries, and prompt hints. Test strictly against the original point-in-time input.
  4. **Heterogeneous isolation to prevent self-preference leakage**:
     Never let the same model family generate mock answers and grade them, or self-review in the same context. Use a heterogeneous judge in a fresh, tool-free context.
  5. **Acknowledge criteria drift**:
     Human quality bars evolve as models improve. Historical failures are not eternal scripture; re-evaluate or retire stale cases when models or goals change.

### C. Testing the Eval Itself (Active + Passive Meta-Experiments & Statistical Honesty)

- **Active meta-experiments (do not wait for production failure)**:
  - **Mutation experiments / fault injection (avoid trivial mutants)**:
    Deliberately inject 2–3 realistic bugs into known-good passing samples—matched to the gatekeeper's job:
    - For deterministic scripts: inject machine-checkable faults (missing required fields, boundary violations, broken references).
    - For LLM reviewers: inject subtle semantic bugs ("clean formatting, confident tone, silently broken logic or facts")—never obvious strawman errors.
    Verify 100% detection within each gatekeeper's scope; any miss exposes a blind spot in the gatekeeper itself.
  - **Over-constraint check**:
    If a blind replay produces a valid alternative phrasing/solution that gets mechanically rejected, check whether the test or script is overly rigid before blaming the agent.
  - **Pre-finalization adversarial sanity check**:
    Before locking a change, run one short adversarial pass targeting your own draft: ask "which entire scenario is missing?" and "how does each rule itself fail?"
- **Passive meta-eval (post-incident feedback + forward holdout)**:
  - Whenever an eval passes green but independent review or real usage fails, fix the artifact **and** diagnose which check layer missed it, then add the unspoiled raw case to the eval set.
  - After tuning rules/prompts, freeze the version and compare against **newly arriving real tasks (forward holdout)**. If historical scores are high while fresh tasks drop sharply, suspect backtest overfitting (multiple-testing PBO risk) alongside task shift, criteria drift, and small-sample noise.
- **Small-sample statistical honesty**:
  - Sets of 5–20 cases are only for catching obvious landmines, **paired before/after comparisons on the exact same cases** (run on Dev/regression sets—keep Frozen Test untouched), and directional signal.
  - Never treat tiny score differences on small samples as statistically significant. Never set `temperature=0` to fake stability. Treat underlying core model upgrades as behavior changes that warrant re-running the core micro-set.

---

## 3. Maintenance Budget, Separated Reporting & Retirement

1. **Micro-golden set cap**: Keep **20–30 cases per topic** (scannable in ~60 seconds). Add cases only on real failures or when capability cases saturate; once at capacity, replace one old case for each new one. Archive obsolete cases when a skill, script, or workflow is retired.
2. **Mandatory separated reporting**: Report **deterministic machine checks**, **blind sandbox replay process ledger (time / rounds / friction)**, and **sample size + validity limits** separately. Mark unrun items as missing—never blend them. **A green eval never replaces human approval gates for high-risk actions or independent review.**
3. **Prune & retire rule**: If a check or step goes unused across 3+ major changes—or proves performative with cost exceeding value—trim or retire it and clean up stale references in your project.
