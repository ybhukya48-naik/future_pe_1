# Prompt Logic & Methodology

## Overview

This document explains the reasoning behind each prompt structure used in this project. Understanding *why* the prompts are designed this way helps you adapt, improve, and reuse them for any local business client.

---

## Core Prompt Engineering Principles Applied

### 1. Role Assignment ("You are...")
Every prompt begins with a role declaration:
```
You are an expert website copywriter specializing in local businesses.
```
**Why it works:** AI models produce significantly higher-quality output when given an expert persona. The role anchors tone, vocabulary, and structure before a single piece of copy is written.

---

### 2. Structured Business Brief
Each prompt includes a standardised brief with 5 key fields:
```
- Main service/product
- Target audience
- Key differentiator / USP
- Tone of voice
- Location
```
**Why it works:** These five inputs map directly to the five things that differentiate copy from good to great. Without them, the AI defaults to generic output. With them, it produces contextually relevant, persuasive content.

---

### 3. Explicit Section Scaffolding
Rather than asking for "homepage copy," each prompt names every section:
```
1. Hero Headline
2. Sub-headline
3. Value Proposition Block (3 bullet points)
4. About Us Snippet
5. Social Proof Line
6. Primary CTA
```
**Why it works:** Explicit section names eliminate ambiguity and ensure the AI structures output in a usable, web-ready format. Without this, outputs become long paragraphs with no usable structure.

---

### 4. Constraints and Limits
Word limits and formatting constraints are specified directly:
```
- Hero Headline (max 10 words)
- Sub-headline (1–2 sentences)
- Value Proposition (3 bullet points — benefits, not features)
```
**Why it works:** Unconstrained copy tends to be verbose and unfocused. Constraints force the AI to make the same trade-offs a professional copywriter would: what's the most important thing to say, and how to say it in the fewest words.

---

### 5. Tone as a First-Class Variable
Tone is always specified explicitly and repeated in the closing instruction:
```
Tone: warm, empowering, and confidence-boosting
...
Keep the tone [TONE]. Write for web — short paragraphs, scannable, persuasive.
```
**Why it works:** Tone is the single biggest differentiator between copy that converts and copy that gets scrolled past. Repeating it at the end of the prompt reinforces it as a constraint that overrides the model's default neutral voice.

---

## Tone Guide by Business Type

| Business Type | Recommended Tone | What to Avoid |
|---------------|-----------------|---------------|
| Hair Salon | Warm, empowering, personal | Clinical, distant, generic |
| Cafe | Casual, cosy, conversational | Formal, polished, corporate |
| Dental Clinic | Calm, reassuring, professional | Alarming, overly technical, pushy |
| Digital Agency | Bold, confident, results-driven | Vague, over-promising, jargon-heavy |

---

## CTA Hierarchy Logic

Each CTA prompt produces three CTAs corresponding to three stages of the buyer journey:

```
Stage 1 → Hero CTA     → High intent, first impression, action-ready visitors
Stage 2 → Mid-Page CTA → Curious but hesitant visitors who need reassurance
Stage 3 → Footer CTA   → Research-mode visitors who want to ask a question
```

**Why three?** Different visitors arrive at different levels of readiness. A single CTA optimised for high-intent visitors will ignore the majority. Three CTAs address the full spectrum without being pushy.

---

## Prompt Iteration Strategy

| Step | Action |
|------|--------|
| 1 | Run the base template with real business details |
| 2 | Identify the weakest section in the output |
| 3 | Re-run with a follow-up prompt: *"Rewrite the [section] with more [quality]"* |
| 4 | Combine the best elements from 2–3 runs |
| 5 | Do a final pass: *"Make this more scannable for a website"* |

---

## Common Prompt Mistakes & Fixes

| Mistake | Problem | Fix |
|---------|---------|-----|
| No USP provided | Output is generic | Always specify at least one specific differentiator |
| Tone not specified | Defaults to neutral, flat copy | Always include a 2–3 word tone descriptor |
| No word limits | Verbose, unusable output | Add "max X words" or "X sentences" per section |
| Features not benefits | Copy lists what, not why it matters | Add: "benefits-focused, not feature-focused" |
| Generic target audience | Output doesn't speak to anyone specifically | Be specific: age, pain point, lifestyle |

---

## Workflow Summary

```
1. Fill in the business brief template
2. Choose the right prompt (homepage / services / CTA)
3. Swap all [VARIABLES] with real client details
4. Run in ChatGPT / Claude / Gemini
5. Review against tone guide and CTA hierarchy
6. Refine with follow-up prompts as needed
7. Format for delivery in Google Docs or directly into the website builder
```

---

*This document covers prompt logic for v1 of all three template prompts.*
