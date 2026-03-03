---
name: prompt-optimizer
description: Use when a prompt feels vague, underperforms, or needs rewriting for precision — analyzes any Claude/LLM prompt and produces three optimized variants using the RCTFC framework
---

# Prompt Optimizer

Diagnoses any Claude/LLM prompt and produces 3 precision-tuned variants.

## When to Use

- User pastes a prompt that isn't getting the output they want
- A prompt feels vague or underspecified
- User explicitly asks to optimize, improve, or rewrite a prompt

## Workflow

```
Paste prompt → RCTFC Diagnosis → 3 Variants
```

## Step 1: RCTFC Diagnosis

Score each axis of the original prompt:

| Axis | Element | Check |
|------|---------|-------|
| R | Role | Is there a defined persona or expertise? |
| C | Context | Is background/situation provided? |
| T | Task | Is the action specific and unambiguous? |
| F | Format | Is the output structure defined? |
| C | Constraints | Is tone/length/audience specified? |

Output the diagnosis block:

```
R (Role)        ✅ Clear / ⚠️ Weak / ❌ Missing — [one-line note]
C (Context)     ✅ Clear / ⚠️ Weak / ❌ Missing — [one-line note]
T (Task)        ✅ Clear / ⚠️ Weak / ❌ Missing — [one-line note]
F (Format)      ✅ Clear / ⚠️ Weak / ❌ Missing — [one-line note]
C (Constraints) ✅ Clear / ⚠️ Weak / ❌ Missing — [one-line note]
```

## Step 2: Produce 3 Variants

### Variant 1 — Sharpened

Keep the user's original structure. Replace vague words with specific ones. Add missing RCTFC elements inline — no section headers. Minimal edits, maximum clarity gain.

### Variant 2 — Architect

Rebuild from scratch using labeled RCTFC sections:

```
## Role
## Context
## Task
## Format
## Constraints
```

Best for system prompts or repeatable use cases.

### Variant 3 — Expert Mode

Start with Architect structure, then add:
- Reasoning instruction: "Think step by step before responding."
- Output format example (show the structure with section headers)
- Success criteria: "A great response will..."

## Example

**Original prompt:** "Write something about marketing"

**Diagnosis:**
```
R (Role)        ❌ Missing — no expertise defined
C (Context)     ❌ Missing — no product/audience/goal
T (Task)        ⚠️ Weak — "write something" is undefined
F (Format)      ❌ Missing — no structure or length
C (Constraints) ❌ Missing — no tone or target reader
```

**Variant 1 — Sharpened:**
Write a 400-word blog post about content marketing strategies for SaaS companies. Target audience: early-stage founders with no marketing background. Professional but accessible tone.

**Variant 2 — Architect:**
```
## Role
You are a B2B content marketing strategist with 10 years of SaaS experience.

## Context
The reader is an early-stage SaaS founder with no marketing background building their first content strategy.

## Task
Write a practical blog post explaining the top 3 content marketing strategies for early-stage SaaS companies.

## Format
400 words. H2 headers for each strategy. Bullet points for tactics. End with one actionable next step.

## Constraints
Professional but conversational. No jargon. No fluff. Every sentence earns its place.
```

**Variant 3 — Expert Mode:**
```
## Role
You are a B2B content marketing strategist with 10 years growing SaaS companies from 0 to $10M ARR.

## Context
The reader is an early-stage SaaS founder overwhelmed by generic advice, needing a practical starting point.

## Task
Write a blog post explaining the top 3 content marketing strategies for early-stage SaaS, with specific examples and first steps for each.

## Format
400-500 words.

### [Strategy Name]
- What it is (1 sentence)
- Why it works for early SaaS (2 sentences)
- First step to try this week (1 sentence)

End with: ## Your Next Move (1 specific, actionable call to action)

## Constraints
Professional but conversational. No jargon. Each tactic must be startable in one week with zero budget.

Think step by step before writing. First plan the three strategies, then write.

A great response will: name specific content types, give examples that feel real, and leave the reader knowing exactly what to do on Monday morning.
```
