# prompt-optimizer

A Claude Code skill that diagnoses any LLM prompt using the RCTFC framework and rewrites it into 3 precision-tuned variants.

## Install

```bash
mkdir -p ~/.claude/skills/prompt-optimizer
curl -o ~/.claude/skills/prompt-optimizer/SKILL.md \
  https://raw.githubusercontent.com/higherearnings23-design/prompt-optimizer/main/SKILL.md
```

## Use

In any Claude Code session, paste your prompt and say:

> "Optimize this prompt: [your prompt here]"

Claude will run an RCTFC diagnosis and return 3 variants: **Sharpened** (minimal fix), **Architect** (full rebuild), and **Expert Mode** (architect + reasoning + success criteria).

## What is RCTFC?

A 5-axis framework for prompt precision: **R**ole, **C**ontext, **T**ask, **F**ormat, **C**onstraints.

| Axis | Element | What it adds |
|------|---------|--------------|
| R | Role | Defines Claude's expertise or persona |
| C | Context | Provides background and situation |
| T | Task | Makes the request specific and unambiguous |
| F | Format | Specifies output structure |
| C | Constraints | Sets tone, length, and audience |

## Example

**Before:** `"Write something about marketing"`

**After (Expert Mode):**
```
## Role
You are a B2B content marketing strategist with 10 years growing SaaS companies.

## Context
The reader is an early-stage founder with no marketing background.

## Task
Write a blog post on the top 3 content marketing strategies for early-stage SaaS.

## Format
400-500 words. H2 per strategy. Bullet points for tactics. End with one next step.

## Constraints
Conversational tone. No jargon. Every tactic startable in one week with zero budget.

Think step by step before writing.
A great response will leave the reader knowing exactly what to do on Monday morning.
```

## License

MIT
