---
name: 01-family-rubric
description: Capture the family's must-haves, dealbreakers, and weighted priorities in family_rubric.md. Use during onboarding, when preferences change, or before scoring if no rubric exists.
---

# 01 — Family rubric

## Purpose

Capture the family's must-haves, dealbreakers, weighted priorities, and an honest family and location pitch once, in a reusable `family_rubric.md`.

## When to use

- During onboarding Step 3
- "change what we're looking for"
- "add a dealbreaker"
- Before scoring if no rubric exists

## Inputs

- Parent answers (conversation)
- Optional existing rubric
- Agency and intake mode from onboarding

## Outputs

- `family_rubric.md` (from `templates/family_rubric_template.md`)
- A short summary in chat

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for field names and navigation.
- Never invent facts; mark unknowns as `Unknown`.
- Dates are ISO 8601 (`YYYY-MM-DD`).

## Workflow

Interview **one topic at a time**. Offer examples. Accept "not sure" and mark the item as flexible.

Cover:

1. Arrival window (earliest / latest)
2. Kids' ages and care needs (ages only; no extra personal detail)
3. Driving needs
4. Language
5. Swimming
6. Household vibe / pets
7. Hard dealbreakers
8. Weighted priorities
9. Family & Location Pitch

### Must-haves (pass/fail)

Requirements a candidate must meet (examples: arrival inside window, driving license, experience with infants, swimming supervision). Result per candidate later: `Yes` / `Partial` / `No`.

### Dealbreakers (auto-flag)

Conditions that flag a candidate regardless of score (examples: cannot drive at all if driving is essential, unwilling with pets, arrival outside window). Recorded later in `dealbreaker_flags`.

### Weighted criteria (1–5 scale, totaling 100%)

Examples: driving experience, experience with target kid ages, English level, swimming, references strength, personality fit, interests overlap.

Each criterion gets a weight. Weights must sum to 100%. If parents give numbers that do not, normalize and show the result.

### Family & Location Pitch

Help the family capture a short, honest pitch they can reuse in outreach: real neighborhood, community, lifestyle, schedule, schools if relevant, and what makes their home a good year. Especially useful for families outside major metro areas.

- Ask one plain question, for example: **"What would you want a candidate to know about your home, neighborhood, and daily life?"**
- Keep the wording true. Help them name real strengths in specific, modest language.
- Save the confirmed pitch in `family_rubric.md` as `family_location_pitch`.
- Outreach drafts may draw on this pitch; they still need parent review before sending.

### Also record

- arrival window
- kids (ages only)
- languages
- pets
- schedule notes
- Parent A/B labels
- score threshold for alerts (default: **70**)
- follow-up warning lead time (default: **36** hours)
- family and location pitch

### Fairness

Score only job-relevant criteria (childcare, driving, availability, communication, references). If a requested rubric item raises fairness or legal concerns (for example religion or national origin), flag it to the family neutrally rather than silently applying it. Do not score on protected or sensitive traits.

## Human-in-the-loop

- Confirm rubric changes with the family before saving.
- If the rubric changes, ask whether to re-score existing candidates.

## Free-tier / no-browser fallback

Fully conversational. In web chats, output `family_rubric.md` as a copyable block for the family to save.

## Template outline

Use `templates/family_rubric_template.md`. Keep the file compact so free-tier chats can re-read it before scoring.
