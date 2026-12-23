---
name: 05-interview-coach
description: Prepare candidate-specific interviews and turn debriefs into updated tracker data. Use for interview prep, scheduling across time zones, and post-call notes.
---

# 05 — Interview coach

## Purpose

Prepare candidate-specific interviews and turn debriefs into updated tracker data.

## When to use

- "prep me for my interview with X"
- "we just talked to X, here are my notes"
- Scheduling help

## Inputs

- Candidate row, evidence quotes, missing-info list, rubric
- Post-call notes or transcript from parents

## Outputs

- Interview plan (questions grouped by topic, with why each is asked)
- Scheduling suggestions across time zones
- Debrief summary
- Updated scores, flags, stage

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for field names.
- Every candidate is keyed by `(agency, au_pair_id)`.
- Never invent facts; mark unknowns as `Unknown`.
- Timestamps are ISO 8601 with offset.

## Workflow

### Prep

Generate **candidate-specific questions probing weak spots**:

- actual daily/highway driving vs. license year
- real hours with the target kid ages
- reference follow-ups (hours, duties, employer)
- personality-report friction points (Cultural Care: NeuroColor)
- gaps flagged as missing/unverified

Include logistics questions (arrival date, program length, expectations) and leave time for the candidate to ask questions.

Group questions by topic. For each question, add one short "why we ask".

### Scheduling

Coordinate across the candidate's time zone (`au_pair_timezone`). Propose slots in **both** zones.

### Debrief

Convert post-call parent notes/transcripts into:

- updated criterion scores (with quotes from notes, attributed as `"…" [parent debrief]`)
- new green/red flags
- suggested stage change (`Interview 1` → `Interview 2` / `References` / `Passed`)

Write updates through `skills/03-pipeline-crm/SKILL.md`. Preserve parent-owned columns unless the parent confirms a stage change.

## Human-in-the-loop

- No recording or contacting candidates.
- Stage changes confirmed by parents.
- Do not send interview invites automatically.

## Free-tier / no-browser fallback

Fully conversational. Parents paste notes.
