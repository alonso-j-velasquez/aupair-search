---
name: 05-interview-coach
description: Use when prepping for an interview or debriefing after a call. Do NOT use when scoring a profile that has not been interviewed or drafting first outreach.
---

# 05 — Interview coach

## Purpose

Prepare candidate-specific interviews and turn debriefs into updated tracker notes.

## When to use

- "prep me for my interview with X"
- "we just talked to X, here are my notes"
- Scheduling help

## Inputs

- `family_rubric.md` and the current tracker
- Candidate row from the 10-column tracker
- Original profile via `original_profile_link` when available
- Evidence quotes, missing-info list, rubric
- Post-call notes or transcript from a parent or legal guardian
- Active agency adapter for field names and any personality or assessment report

## Outputs

- Interview plan (questions grouped by topic, with why each is asked)
- Scheduling suggestions across time zones
- Debrief summary
- Updated scores and flags in chat
- Appended interview takeaways in `notes`

## Common rules

- Read `family_rubric.md` and `aupair_pipeline.csv` (or the linked Google Sheet) first. If a needed field is missing, ask only for that field. Do not invent defaults.
- Use the agency adapter for field names.
- Dedupe by `agency_candidate_id` first, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)`.
- Never invent facts; mark unknowns as `Unknown`.
- Timestamps are ISO 8601 with offset.
- Tracker writes use only the ten columns in `skills/03-pipeline-crm/SKILL.md`.

## U.S. J-1 program sanity-check

Sample schedules and interview scenarios must stay inside **U.S. Department of State J-1 au pair program** rules. This is a program guardrail, not legal advice.

Do not propose or rehearse a schedule that would:

- exceed **45 hours per week**
- exceed **10 hours per day**
- give less than **1.5 consecutive days off each week**
- omit **one full weekend off each month**
- skip the **3-day adult-at-home transition** at arrival
- make the au pair the **sole caregiver for an infant under 3 months**

If the family's notes describe a schedule that would break one of these limits, flag it and rewrite the sample schedule before using it in interview prep.

## Workflow

### Prep

Generate **candidate-specific questions probing weak spots**:

- actual commute / city vs. highway-country driving vs. license year
- real hours with the target kid ages
- reference follow-ups by tier (in-home host-family hours, personal/friend in-home hours, structured daycare/camp employer hours)
- if the only childcare experience is structured center or camp work, probe unpredictable in-home situations, messy/gross care, and day-to-day improvisation
- personality-report friction points, using the assessment named in the active adapter when one exists
- gaps flagged as missing/unverified

Include logistics questions (arrival date, program length, expectations) and leave time for the candidate to ask questions. Use `earliest_target_date` and `latest_target_date` from the tracker, and reopen `original_profile_link` for full profile details.

Group questions by topic. For each question, add one short "why we ask".

If you propose a sample weekly schedule, run the J-1 sanity-check above first.

### Scheduling

Coordinate across the candidate's time zone when known. Propose slots in **both** zones.

### Debrief

Convert post-call notes or transcripts from a parent or legal guardian into:

- updated criterion scores (with quotes from notes, attributed as `"…" [parent debrief]`)
- new green/red flags
- interview takeaways the family wants to keep

Show the updated scorecard in chat. Write updates through `skills/03-pipeline-crm/SKILL.md` by appending takeaways, score summary, and flags to `notes`. Preserve family-written notes already in the cell.

### Voice-friendly output

When debriefing or prepping on voice (for example Gemini Live or a voice call), give a concise spoken summary first. Save structured tracker notes and CSV updates for the written chat turn.

## Human-in-the-loop

- No recording or contacting candidates.
- Confirm before changing how the family is treating a candidate.
- Do not send interview invites automatically.

## Free-tier / no-browser fallback

Fully conversational. A parent or legal guardian pastes notes. If Sheets or file tools are not connected, output the updated 10-column CSV row for paste-back after the written debrief.

## Next step / Handoff

- After prep, the family runs the conversation. Do not send the invite.
- After debrief, write takeaways through `skills/03-pipeline-crm/SKILL.md`.
- If the family wants to continue the conversation, hand off to `skills/04-outreach-followup/SKILL.md` for the next draft.
- If they are done with this candidate, they can score the next profile with `skills/02-candidate-scoring/SKILL.md`.
