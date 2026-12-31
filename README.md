# honest-eval

An **anti-self-deception backtesting & experimentation** Agent Skill for hybrid **"AI + rules + templates + scripts"** systems—designed for Claude Code, Codex, Antigravity, Cursor, and other `SKILL.md`-compatible coding agents.

**Languages:** English | [中文](README.zh.md)

---

## Why This Exists

When you edit an AI skill, prompt, workflow, review rubric, or guardrail script, it is surprisingly easy to fool yourself into thinking it works:
- Passing a sub-second mock test with hardcoded fixtures while a real agent gets stuck on your instructions.
- Testing a reviewer only on bad cases (high catch rate, massive false alarms on good work).
- Tuning prompts on the same examples you use to "prove" accuracy.
- Writing a 500-case eval suite that rots after two weeks.

`honest-eval` turns hard-won evaluation discipline—**historical backtesting**, **blind sandbox experiments**, and **meta-evaluation**—into a lightweight, portable skill + a 1-page practical run sheet.

## What It Covers

1. **Test the "Doer" (Sandbox Experiments)**: Blind sandbox replay from scratch (stripped of old reports, git history, memory, and checker source), trajectory audits, per-slice floors + routine negatives, and 4 mandatory process metrics (time, fix rounds, friction points, unboxed diff).
2. **Test the "Catcher" (Paired Backtesting)**: Error triage (deterministic code before LLM judges), paired binary `Pass / Fail` evaluation reporting **TPR** and **TNR** separately, `Train / Dev / Frozen Test` three-way split, outcome blinding, and heterogeneous judge isolation.
3. **Test the Eval Itself (Meta-Experiments)**: Realistic mutation/fault injection ("polished format, silently wrong logic"), over-constraint checks, forward holdout against newly arriving real tasks, and small-sample statistical honesty.
4. **Sustainable Scale**: Hard cap of **20–30 cases per topic** (scannable in 60 seconds), separated reporting, and a clear retirement rule.

---

## Repository Layout

```text
skills/
├── honest-eval/                        # English skill (recommended for EN workflows)
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── templates/eval-run-template.md  # Minimal practical template (EN)
└── honest-eval-zh/                     # Chinese skill (recommended for ZH workflows)
    ├── SKILL.md
    ├── agents/openai.yaml
    └── templates/eval-run-template.md  # Minimal practical template (ZH)
```

> Pick **one** language skill to install (`honest-eval` or `honest-eval-zh`) to avoid duplicate triggers.

---

## Install

### Option 1: Skills CLI (Claude Code, Codex, Cursor, etc.)

```bash
# English version
npx skills add noah-yeow/honest-eval --skill honest-eval

# Chinese version
npx skills add noah-yeow/honest-eval --skill honest-eval-zh
```

### Option 2: Manual copy

Clone this repo and copy `skills/honest-eval` (or `skills/honest-eval-zh`) into your agent's skills directory:
- **Claude Code**: `~/.claude/skills/honest-eval` or `.claude/skills/honest-eval`
- **Codex / Open Agent Skills**: `~/.agents/skills/honest-eval` or `.agents/skills/honest-eval`

---

## Minimal Practical Template

Start a run by copying the bundled 1-page template:
- English: [`skills/honest-eval/templates/eval-run-template.md`](skills/honest-eval/templates/eval-run-template.md)
- Chinese: [`skills/honest-eval-zh/templates/eval-run-template.md`](skills/honest-eval-zh/templates/eval-run-template.md)

## Example Prompts

- *"Design a paired backtest for our updated code-review prompt using 12 historical cases (TPR/TNR) and 2 realistic mutation experiments."*
- *"Run a blind sandbox experiment on this new workflow template using a real historical task—strip old reports and checker source, and give me the 4-item process ledger."*

## License

[MIT](LICENSE)
