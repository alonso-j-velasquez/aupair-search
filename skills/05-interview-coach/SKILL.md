---
name: 05-interview-coach
description: Prepare candidate-specific interviews and turn debriefs into updated tracker notes. Use for interview prep, scheduling across time zones, and post-call notes.
---

# 05 — Interview coach

## Purpose

Prepare candidate-specific interviews and turn debriefs into updated tracker notes.

## When to use

- "prep me for my interview with X"
- "we just talked to X, here are my notes"
- Scheduling help

## Inputs

- Candidate row from the 8-column tracker
- Original profile via `original_profile_link` when available
- Evidence quotes, missing-info list, rubric
- Post-call notes or transcript from parents

## Outputs

- Interview plan (questions grouped by topic, with why each is asked)
- Scheduling suggestions across time zones
- Debrief summary
- Updated scores and flags in chat
- Appended interview takeaways in `notes`

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for field names.
- Dedupe by `original_profile_link`, or by `(first_name, last_name, country)` when no link is available.
- Never invent facts; mark unknowns as `Unknown`.
- Timestamps are ISO 8601 with offset.
- Tracker writes use only the eight columns in `skills/03-pipeline-crm/SKILL.md`.

## Workflow

### Prep

Generate **candidate-specific questions probing weak spots**:

- actual daily/highway driving vs. license year
- real hours with the target kid ages
- reference follow-ups (hours, duties, employer)
- personality-report friction points (Cultural Care: NeuroColor)
- gaps flagged as missing/unverified

Include logistics questions (arrival date, program length, expectations) and leave time for the candidate to ask questions. Use `earliest_target_date` and `latest_target_date` from the tracker, and reopen `original_profile_link` for full profile details.

Group questions by topic. For each question, add one short "why we ask".

### Scheduling

Coordinate across the candidate's time zone when known. Propose slots in **both** zones.

### Debrief

Convert post-call parent notes/transcripts into:

- updated criterion scores (with quotes from notes, attributed as `"…" [parent debrief]`)
- new green/red flags
- interview takeaways the family wants to keep

Show the updated scorecard in chat. Write updates through `skills/03-pipeline-crm/SKILL.md` by appending takeaways, score summary, and flags to `notes`. Preserve family-written notes already in the cell.

## Human-in-the-loop

- No recording or contacting candidates.
- Confirm before changing how the family is treating a candidate.
- Do not send interview invites automatically.

## Free-tier / no-browser fallback

Fully conversational. Parents paste notes.
