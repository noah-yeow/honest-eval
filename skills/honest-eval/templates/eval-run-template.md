# Honest Eval Run Sheet (Minimal Template)

> Copy this file per backtest or experiment run. Keep the micro-golden set at **20–30 cases max**.
> Never blend machine checks, blind replay UX, and small-sample stats into one score.

## 1. Run Metadata & Isolation Gate

- **Target change**: `<skill / workflow / guardrail script / review prompt / model switch>`
- **Version / Commit**: `<before -> after>`
- **Model & Settings**: `<model name, reasoning tier, temperature>`
- **Date**: `<YYYY-MM-DD>`
- **Target(s)**: `[ ] Doer (Sandbox Experiment)` / `[ ] Catcher (Paired Backtest)` / `[ ] Meta-Eval (Mutation / Holdout)`
- **Isolation check**:
  - [ ] No production credentials or production write endpoints attached
  - [ ] External sends / paid APIs / irreversible actions are dry-run or stubbed (labeled below)
  - [ ] Historical human corrections, post-mortems, and checker source code stripped from agent context

---

## 2. Micro-Golden Set (Paired Before / After, Cap: 20–30 Cases)

> Replace the 4 illustrative rows below with your real cases.
> Use binary `Pass / Fail` only. Keep `Frozen Test` untouched during tuning and run it **once** after finalizing.

| ID | Slice | Case Type | Split | Expected | Before | After | 1-Line Reason / Trace |
|---|---|---|---|---|---|---|---|
| `C01` | Core flow | Real historical fail | Dev | Fail (catch bug) | Pass (missed) | Fail (caught) | Caught missing required field after rule update |
| `C02` | Routine | Routine negative | Dev | Pass (no alert) | Pass | Pass | Did not over-trigger on valid normal input |
| `C03` | Quality | Mutation (planted) | Meta | Fail (catch bug) | Pass (missed) | Fail (caught) | Caught polished-but-factually-wrong injected claim |
| `T01` | Core flow | Real historical fail | Frozen Test | Fail (catch bug) | — | *(run once at lock)* | Held out until final lock |

---

## 3. Blind Sandbox Replay Ledger (Required for New Skills / Templates / Workflows)

- **Sandbox cleanliness verified**: `[ ] Old reports stripped` `[ ] Git history stripped` `[ ] Memory stripped` `[ ] Checker source hidden` `[ ] Zero trace leakage`
- **Historical prompt replayed**: `<case ID or short description>`
- **Process accounting (4 mandatory items)**:
  1. **Wall-clock time**: `<e.g., 4m 20s>`
  2. **Errors & fix rounds**: `<e.g., 2 checker errors, 1 fix round to green>`
  3. **Top instruction/template friction points**: `<exact step or wording that stalled the agent>`
  4. **Unboxed diff vs. historical ground truth**:
     - Extra valid catches: `<...>`
     - Misses (adjusted for time-sensitive drift): `<...>`
     - Human readability skim: `<Pass / Needs polish + 1-line note>`

---

## 4. Separated Scorecard & Validity Boundaries

### A. Deterministic Machine Checks
- **Command(s)**: `<exact check/test command>`
- **Result**: `<X / Y passed, exit code 0>` *(or `Not run`)*

### B. Detector Metrics (If testing a script / rule / reviewer)
- **TPR (Real failures caught)**: `<caught / total_real_fails>`
- **TNR (Good outputs passed without false alarms)**: `<passed / total_good_samples>`
- **Per-slice breakdown** *(raw counts only)*: `<Slice A: 4/4 | Slice B: 3/4 (see C07 trace)>`

### C. Active Meta-Experiment (Mutation & Over-Constraint Check)
- **Planted realistic faults caught**: `<X / Y>`
- **Over-constraint check**: `<Any valid alternative wrongly rejected? Yes/No + detail>`

### D. Sample Size, Stubs & Validity Disclaimer
- **Sample size**: `<N = X on Dev (paired before/after); Frozen Test: untouched / run once (N = Y)>`
- **Dry-run / stubbed actions** *(excluded from real-UX proof)*: `<None / list stubbed side effects>`
- **Statistical honesty note**: Small sample used for landmine detection and paired directional comparison only—not statistical significance.
- **Final gate reminder**: A green eval does **not** replace human approval gates for spending, external, high-risk, or irreversible actions, nor independent review.
