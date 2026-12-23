---
name: 02-candidate-scoring
description: Read one candidate profile deeply and score it against the family rubric with verbatim evidence quotes. Use for "score this candidate", onboarding's first candidate, monitor hits, or re-score after new information.
---

# 02 — Candidate scoring

## Purpose

Read one candidate profile deeply and score it against the rubric with verbatim evidence. Show the full scorecard in chat. Write a lean tracker row with identity fields, the original profile link, target dates, and a short score summary in `notes`.

## When to use

- "score this candidate"
- "what do you think of this candidate"
- Onboarding Step 5
- Search monitor hits
- Re-score after a rubric change or new info (interview, references)

## Inputs

- Candidate profile content via Path A (browser) or Path B (pasted text, screenshots, print-to-PDF)
- `family_rubric.md`
- Adapter field map

## Outputs

Scorecard in chat:

- must-have result
- dealbreaker flags
- per-criterion 1–5 scores with quotes
- overall 0–100
- green/red flags
- missing info
- suggested interview questions

Plus one tracker row (new or updated) via `skills/03-pipeline-crm/SKILL.md`, using only:

`first_name,last_name,age,country,original_profile_link,earliest_target_date,latest_target_date,notes`

Put the score summary, green/red flags, and follow-up reminders in `notes`. Keep the detailed scorecard in chat. Full profile details stay on the agency page linked by `original_profile_link`.

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for field names and navigation.
- Dedupe by `original_profile_link`, or by `(first_name, last_name, country)` when no link is available.
- Never invent facts; mark unknowns as `Unknown`.
- Work on **one candidate at a time**.
- Dates are ISO 8601 (`YYYY-MM-DD`); timestamps are ISO 8601 with offset.
- When updating a row, preserve existing `notes` and append new scoring notes. Do not overwrite family-written notes.

## Workflow

1. Identify the candidate. Capture `original_profile_link` when a profile URL is available. If no link is available, use `(first_name, last_name, country)`. If last name is hidden, leave `last_name` blank. Do not guess missing identity fields.
2. Extract **structured facts** needed for the tracker and scoring: first name, last name if shown, age, country, original profile link, earliest target date, latest target date, plus scoring facts such as current location, English level, other languages, driving, comfortable ages, swimming, lived away from home, education, diet/allergies.
3. Extract **unstructured signals**: bio/About, childcare experience essay, "Why do I want to be an au pair?" essay, agency interview (English level + full interview), personality report (Cultural Care: NeuroColor), reference cards (type, hours, employer, text).
4. Evaluate must-haves (pass/fail), dealbreakers (auto-flag), and each weighted criterion on a 1–5 scale.
5. **Every score and every red/green flag must cite a verbatim evidence quote** (or a precise screenshot reference) with its source section. **Never fabricate** quotes or facts.
6. Compute an overall score on a 0–100 scale (see scoring math below). A dealbreaker does not zero the score but is always shown prominently.
7. **Flag missing/unverified info** explicitly (examples: "driving frequency not stated", "reference hours unclear", "full interview not opened").
8. Write or update the tracker row. Put a short score summary in `notes` (overall score, must-have result, top flags). Keep quotes and the full scorecard in chat unless the family asks to jot a quote into `notes`.

## Scoring math

For each assessed criterion:

`contribution = weight_pct * criterion_score / 5`

Overall score = `round(sum(contribution))` using only assessed criteria after weight rescaling.

### Unknown criteria (approved)

If a criterion cannot be assessed:

- Score it as unknown (do **not** assign a neutral 3).
- Exclude it from the weighted sum.
- **Renormalize** the remaining weights so they sum to 100%.
- List the criterion under missing info.

Example: criteria A 40%, B 35%, C 25%. C is unknown. Remaining weight = 75%. Effective weights: A 40/75, B 35/75. Then apply the formula and round.

### Dealbreakers

A triggered dealbreaker does not force the overall score to 0. Show the dealbreaker prominently above the score.

## Fairness guardrail (approved wording)

Score only job-relevant criteria from the family's rubric (childcare, driving, availability, communication, references). Do not score on protected or sensitive traits; if a rubric item raises fairness or legal concerns (e.g., religion, national origin), flag it to the family neutrally rather than silently applying it.

## Evidence format

Show quotes in chat next to the score or flag they support, as `"quote" [section]`.

If the family wants a quote saved, append it to `notes`. Do not replace existing notes.

## Human-in-the-loop

- Scores are recommendations. The family decides who to pursue.
- Opening a Cultural Care profile marks it viewed. Mention this once during onboarding.
- Never hide, favorite, message, or match a candidate as part of scoring.

## Free-tier / no-browser fallback

Ask for the profile in sections (left-column facts, essays, interview, personality report, references), a few screenshots or pastes at a time. Score when the family says **"done"**. Output the 8-column tracker row as a copyable line.

## Data minimization

Store the eight tracker fields only. `last_name` stays blank if the agency hides last names. Do not store contact details, photos, or documents unless the family asks. Full profile details stay on the original agency profile.
