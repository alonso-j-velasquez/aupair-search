---
name: 02-candidate-scoring
description: Read one candidate profile deeply and score it against the family rubric with verbatim evidence quotes. Use for "score this candidate", onboarding's first candidate, monitor hits, or re-score after new information.
---

# 02 — Candidate scoring

## Purpose

Read one candidate profile deeply and score it against the rubric with verbatim evidence.

## When to use

- "score this candidate"
- "what do you think of au pair 12345"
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

Plus one tracker row (new or updated) via `skills/03-pipeline-crm/SKILL.md`.

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for field names and navigation.
- Every candidate is keyed by `(agency, au_pair_id)`.
- Never invent facts; mark unknowns as `Unknown`.
- Work on **one candidate at a time**.
- Dates are ISO 8601 (`YYYY-MM-DD`); timestamps are ISO 8601 with offset.

## Workflow

1. Identify `(agency, au_pair_id)`. If no ID is visible, ask the family for it or use a stable placeholder and flag it. Do not guess an ID.
2. Extract **structured facts**: age, home country, current location, arrival dates, English level, other languages, driving license date/frequency/experience, comfortable ages, swimming, lived away from home, education, diet/allergies.
3. Extract **unstructured signals**: bio/About, childcare experience essay, "Why do I want to be an au pair?" essay, agency interview (English level + full interview), personality report (Cultural Care: NeuroColor), reference cards (type, hours, employer, text).
4. Evaluate must-haves (pass/fail), dealbreakers (auto-flag), and each weighted criterion on a 1–5 scale.
5. **Every score and every red/green flag must cite a verbatim evidence quote** (or a precise screenshot reference) with its source section. **Never fabricate** quotes or facts.
6. Compute `overall_score` on a 0–100 scale (see scoring math below). A dealbreaker does not zero the score but is always shown prominently.
7. **Flag missing/unverified info** explicitly (examples: "driving frequency not stated", "reference hours unclear", "full interview not opened").
8. Suggest stage: `New` by default, or `Shortlisted` if the family says so.

## Scoring math

For each assessed criterion:

`contribution = weight_pct * criterion_score / 5`

`overall_score = round(sum(contribution))` using only assessed criteria after weight rescaling.

### Unknown criteria (approved)

If a criterion cannot be assessed:

- Score it as unknown (do **not** assign a neutral 3).
- Exclude it from the weighted sum.
- **Renormalize** the remaining weights so they sum to 100%.
- List the criterion under missing info.

Example: criteria A 40%, B 35%, C 25%. C is unknown. Remaining weight = 75%. Effective weights: A 40/75, B 35/75. Then apply the formula and round.

### Dealbreakers

A triggered dealbreaker does not force `overall_score` to 0. Show the dealbreaker prominently above the score.

## Fairness guardrail (approved wording)

Score only job-relevant criteria from the family's rubric (childcare, driving, availability, communication, references). Do not score on protected or sensitive traits; if a rubric item raises fairness or legal concerns (e.g., religion, national origin), flag it to the family neutrally rather than silently applying it.

## Evidence format

Store quotes in `evidence_quotes` as `; `-separated `"quote" [section]`.

In chat, show the quote next to the score or flag it supports.

## Human-in-the-loop

- Scores are recommendations; parents' votes override.
- Opening a Cultural Care profile marks it viewed. Mention this once during onboarding.
- Never hide, favorite, message, or match a candidate as part of scoring.

## Free-tier / no-browser fallback

Ask for the profile in sections (left-column facts, essays, interview, personality report, references), a few screenshots or pastes at a time. Score when the family says **"done"**. Output the tracker row as a copyable line.

## Data minimization

Store first name and agency ID. Do not store contact details, photos, or documents unless the family asks.
