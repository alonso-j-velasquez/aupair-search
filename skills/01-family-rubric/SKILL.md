---
name: 01-family-rubric
description: Use when capturing or changing must-haves, dealbreakers, weights, or the family pitch, including during onboarding. Do NOT use when scoring a candidate profile or updating shortlist rows.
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
- Active agency adapter for any optional agency-specific profile signals

## Outputs

- `family_rubric.md` (from `templates/family_rubric_template.md`)
- A short summary in chat

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for field names and navigation.
- Check the active agency adapter (for example `adapters/cultural-care.md`) for any optional agency-specific profile signals. Do not hardcode one agency's proprietary fields into this skill.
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

If the active adapter lists optional agency-specific profile signals, you may ask whether the family wants those signals considered later. Record the choice in `notes`. Do not invent agency fields that the adapter does not list.

### Must-haves (pass/fail)

Requirements a candidate must meet (examples: arrival inside window, driving license, experience with infants, swimming supervision). Result per candidate later: `Yes` / `Partial` / `No` / `Unknown`.

### Dealbreakers (auto-flag)

Conditions that flag a candidate regardless of score (examples: cannot drive at all if driving is essential, unwilling with pets, arrival outside window). Recorded later in chat and in the candidate's `notes`.

### Weighted criteria (1–5 scale, totaling 100%)

Examples: driving experience, experience with target kid ages, English level, swimming, references strength, personality fit, interests overlap.

Each criterion gets a weight. Weights must sum to 100%. If parents give numbers that do not, normalize and show the result.

Downstream skills must read these weights from `family_rubric.md`. Do not leave scoring weights only in chat.

### Family & Location Pitch

Help the family capture a short, honest pitch they can reuse in outreach: real neighborhood, community, lifestyle, schedule, schools if relevant, and what makes their home a good year. Especially useful for families outside major metro areas.

- Ask one plain question, for example: **"What would you want a candidate to know about your home, neighborhood, and daily life?"**
- Keep the wording true. Help them name real strengths in specific, modest language.
- Save the confirmed pitch in `family_rubric.md` as `family_location_pitch`.
- Outreach drafts may draw on this pitch; they still need parent review before sending.

### U.S. J-1 program sanity-check

When capturing schedule notes, run a brief **U.S. Department of State J-1 au pair program** sanity-check so later sample schedules stay inside program rules. This is a program guardrail, not legal advice.

Flag a proposed schedule if it would:

- exceed **45 hours per week**
- exceed **10 hours per day**
- give less than **1.5 consecutive days off each week**
- omit **one full weekend off each month**
- skip the **3-day adult-at-home transition** at arrival
- make the au pair the **sole caregiver for an infant under 3 months**

If the family's stated needs would break one of these limits, say so plainly and help them rewrite the schedule notes. Save the corrected notes in `schedule_notes`.

### Also record

- arrival window
- kids (ages only)
- languages
- pets
- schedule notes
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
