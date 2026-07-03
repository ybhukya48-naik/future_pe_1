# Services Page Copy Prompt Template

## Purpose
Generate detailed service descriptions for a local business website. This prompt produces individual service cards with names, descriptions, benefits, and pricing guidance copy.

---

## Prompt Template

```
You are an expert website copywriter for local businesses.

Write a Services page for a [BUSINESS TYPE] called "[BUSINESS NAME]".

Business Details:
- Location: [LOCATION]
- Target audience: [TARGET AUDIENCE]
- Tone of voice: [TONE]

Services to describe:
1. [SERVICE 1 NAME] — [brief note on what it involves]
2. [SERVICE 2 NAME] — [brief note on what it involves]
3. [SERVICE 3 NAME] — [brief note on what it involves]
4. [SERVICE 4 NAME] — [brief note on what it involves]

For each service, write:
- **Service Name** (as a heading)
- **Short Description** (2–3 sentences): What is it, who is it for, what result does it deliver?
- **Key Benefits** (2 bullet points): Outcome-focused, not feature-focused
- **Ideal For** line: One sentence describing the perfect customer for this service

Also write:
- A **Services Page Intro** (2 sentences at the top of the page) that sets the tone
- A **Closing Line** (1 sentence) that transitions the visitor toward the CTA

Keep the tone [TONE]. Avoid jargon. Write for web — scannable and persuasive.
```

---

## Variables to Replace

| Variable | Description | Example |
|----------|-------------|---------|
| `[BUSINESS TYPE]` | Type of business | `cafe` |
| `[BUSINESS NAME]` | Actual business name | `The Corner Bean` |
| `[LOCATION]` | City or area | `Brighton` |
| `[TARGET AUDIENCE]` | Who the business serves | `remote workers and students` |
| `[TONE]` | Voice/style | `casual, cosy, and inviting` |
| `[SERVICE X NAME]` | Name of each service | `Specialty Coffee`, `Brunch Menu` |

---

## Tips for Best Results

- List 3–5 services for best output quality (too many dilutes descriptions)
- Add a brief note about each service to guide the AI — don't leave it blank
- For clinics/agencies, specify whether copy should be technical or plain-English
- Ask for "outcome-focused" benefits to avoid feature-list copy
