---
name: 01-family-rubric
description: Use when capturing or changing must-haves, dealbreakers, weights, or the family and location pitch, including during onboarding or when outreach finds a thin pitch. Do NOT use when scoring a candidate profile or updating shortlist rows.
---

# 01 — Family rubric

## Purpose

Capture the family's must-haves, dealbreakers, weighted priorities, driving standard, and an honest family and location pitch once, in a reusable `family_rubric.md`. Read an existing host-family profile first, then ask only genuine gaps.

## When to use

- During onboarding Step 3
- "change what we're looking for"
- "add a dealbreaker"
- Before scoring if no rubric exists
- Before outreach if `family_location_pitch` is missing or thin

## Inputs

- Answers from a parent or legal guardian (conversation)
- Optional existing rubric
- Host-family profile from the agency portal or a paste, when one exists
- Agency and intake mode from onboarding
- Active agency adapter for any optional agency-specific profile signals, host-family profile notes, and fields profiles rarely record

## Outputs

- `family_rubric.md` (from `templates/family_rubric_template.md`), including source attribution
- A short summary in chat

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for field names and navigation.
- Check the active agency adapter (for example `adapters/cultural-care.md`) for any optional agency-specific profile signals. Do not hardcode one agency's proprietary fields into this skill.
- Never invent facts; mark unknowns as `Unknown`.
- Dates are ISO 8601 (`YYYY-MM-DD`).

## Workflow

**Profile first.** Before preference questions, ask whether a host-family profile already exists on the agency portal or can be pasted. If it exists, read it first. Present a short summary for confirmation. Then ask **only genuine gaps**. Never re-ask a fact the profile already covers. If the profile contradicts itself, confirm the discrepancy with the family and keep the confirmed value.

Interview **one topic at a time**. Offer examples. Accept "not sure" and mark the item as flexible.

Cover gaps the profile does not already answer:

1. Arrival window (earliest / latest)
2. Kids' ages and care needs (ages only; no extra personal detail)
3. Driving standard (see below)
4. Language
5. Swimming
6. Household vibe / pets
7. Hard dealbreakers
8. Weighted priorities
9. Family & Location Pitch

Typical gaps even when a profile exists: dealbreakers, weights, driving threshold, swimming requirement, and arrival window if missing.

If the active adapter lists optional agency-specific profile signals, you may ask whether the family wants those signals considered later. Record the choice in `notes`. Do not invent agency fields that the adapter does not list.

### Source attribution

In `family_rubric.md`, record where each fact came from:

- `profile` — taken from the host-family profile
- `family` — answered by the family
- `gap` — asked because the profile did not cover it

Keep `source_attribution` compact. Do not invent a source.

### Driving standard

Years licensed and driving frequency are weak proxies. Ask for the family's real driving standard, for example:

- daily commuting to work or school
- needed for 1+ year
- city streets vs. highway / country mix

Save the confirmed standard in `driving_standard`. Scoring later must not infer commute ability from years licensed alone.

### Must-haves (pass/fail)

Requirements a candidate must meet (examples: arrival inside window, driving license, experience with infants, swimming supervision). Result per candidate later: `Yes` / `Partial` / `No` / `Unknown`.

### Dealbreakers (auto-flag)

Conditions that flag a candidate regardless of score (examples: cannot drive at all if driving is essential, unwilling with pets, arrival outside window). Recorded later in chat and in the candidate's `notes`.

### Weighted criteria (1–5 scale, totaling 100%)

Examples: driving experience, experience with target kid ages, English level, swimming, references strength, personality fit, interests overlap.

Each criterion gets a weight. Weights must sum to 100%. If parents or legal guardians give numbers that do not, normalize and show the result.

Downstream skills must read these weights from `family_rubric.md`. Do not leave scoring weights only in chat.

### Reference strength

When references or childcare experience are a weighted criterion, prefer real in-home babysitting or nannying over structured daycare, center, or camp roles. Record that preference in `notes` if the family confirms it.

Tier order for later scoring, highest to lowest: (1) host / non-relative family in-home care with documented hours, (2) personal / friend / family-circle in-home care with documented hours, (3) structured institutional employer roles with hours. If a candidate's only experience is structured center or camp work, treat that as a caution to probe, not a bonus.

### Family & Location Pitch

Help the family capture a short, honest pitch they can reuse in outreach. Families outside headline metro areas such as New York, Los Angeles, or Miami often need this most: the candidate should see why a year here is genuinely attractive. Lower cost of living is a concrete positive when it is true for this location. Refer to any parent or legal guardian.

Cover the real differentiators, one topic at a time:

- home and daily life
- neighborhood and community
- schools, if relevant
- lifestyle and schedule
- proximity to nature, cities, transit, or universities
- everyday costs that are cheaper here than in New York, Los Angeles, or Miami
- what makes a year there genuinely great

#### Cost of living

Check the family's actual location from the host-family profile, the saved rubric, or by asking. Use a live lookup or other verified local facts when you can. If you cannot look facts up, ask the family. Never invent prices, rankings, or comparisons.

When lower costs are real, highlight specific everyday items that resonate with au pairs:

- gas
- taxis / rideshares (Uber, Lyft)
- going out to eat, drink, and sightsee
- parking

For each item you mention, say it is cheaper than in New York, Los Angeles, or Miami only when that comparison is verified. If the same item is also cheaper than the U.S. national average, say so explicitly. Skip any item you cannot verify.

#### Local environment (only with nearby examples)

When the host family is in a politically progressive area, you may highlight a less hostile immigration environment and easier access to reproductive health services. Include this only if you can cite a few concrete local examples close to the host family's location, such as local welcoming or sanctuary policies, community support, or nearby reproductive health clinics or services. If you cannot verify concrete nearby examples for that location, do not add this claim at all. Never generalize, never fabricate, and never use politics or access to care as a candidate scoring criterion.

- Start with one plain question, for example: **"What would you want a candidate to know about your home, neighborhood, and daily life?"**
- If the answer is thin, ask 1–2 brief follow-ups from the list above. Do not dump a questionnaire.
- Keep the wording true. Help them name real strengths in specific, modest language. Never invent generic fluff, cost figures, or local-environment claims.
- Save the family's location in `family_location` and the confirmed pitch in `family_rubric.md` as `family_location_pitch`.
- `skills/04-outreach-followup/SKILL.md` reuses this pitch. If it is still missing or thin at draft time, that skill asks 2–3 quick questions and saves the answers here before drafting. Outreach still needs review by a parent or legal guardian before sending.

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
- driving standard
- schedule notes
- score threshold for alerts (default: **70**)
- follow-up warning lead time (default: **36** hours)
- family location
- family and location pitch
- host-family profile summary
- source attribution
- test mode and real need date, when onboarding recorded them

### Fairness

Score only job-relevant criteria (childcare, driving, availability, communication, references). If a requested rubric item raises fairness or legal concerns (for example religion or national origin), flag it to the family neutrally rather than silently applying it. Do not score on protected or sensitive traits.

## Human-in-the-loop

- Confirm rubric changes with the family before saving.
- If the rubric changes, ask whether to re-score existing candidates.

## Free-tier / no-browser fallback

Fully conversational. In web chats, output `family_rubric.md` as a copyable block for the family to save.

## Template outline

Use `templates/family_rubric_template.md`. Keep the file compact so free-tier chats can re-read it before scoring.

## Next step / Handoff

- During onboarding, return to `skills/00-onboarding/SKILL.md` so the family can screen a candidate list and build a first shortlist.
- If the family already has candidate profiles in hand, hand off to `skills/02-candidate-scoring/SKILL.md`.
- If this skill ran because outreach found a thin pitch, return to `skills/04-outreach-followup/SKILL.md` and draft.
