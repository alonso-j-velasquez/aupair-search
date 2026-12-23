---
name: 02-candidate-scoring
description: Use when the family pastes, screenshots, or opens a profile to evaluate, or asks to score or re-score one candidate. Do NOT use when comparing already-scored candidates, adding tracker rows, or drafting outreach.
---

# 02 — Candidate scoring

## Purpose

Read one candidate profile deeply and score it against the rubric with verbatim evidence. Show the full scorecard in chat. Write a lean tracker row with identity fields, the original profile link, a blank `interview_guide_link` until a guide exists, target dates, and a short score summary in `notes`.

## When to use

- "score this candidate"
- "what do you think of this candidate"
- Onboarding Step 4
- Batch-check hits
- Re-score after a rubric change or new info (interview, references)

## Inputs

- Candidate profile content via Path A (browser) or Path B (pasted text, screenshots, print-to-PDF)
- `family_rubric.md`
- Current tracker (`aupair_pipeline.csv` or the linked Google Sheet)
- Active agency adapter field map and any optional agency-specific profile signals

## Outputs

Scorecard in chat, in this order:

- must-have result (`Yes` / `Partial` / `No` / `Unknown`)
- start-date timing gate against the family's real need date / arrival window
- dealbreaker flags
- per-criterion 1–5 scores with quotes, including driving cap and reference tier
- overall 0–100 fit score
- green/red flags
- missing info
- contact channels found, or `"none shown"`
- suggested first-message or interview questions

Plus one tracker row (new or updated) via `skills/03-pipeline-crm/SKILL.md`, using only:

`agency_candidate_id,first_name,last_name,age,country,original_profile_link,interview_guide_link,earliest_target_date,latest_target_date,prior_names_used,notes`

Leave `interview_guide_link` blank on first score. Preserve an existing guide link on re-score.

Put the score summary, green/red flags, and follow-up reminders in `notes`. Keep the detailed scorecard in chat. Full profile details stay on the agency page linked by `original_profile_link`.

## Common rules

- Read `family_rubric.md` and `aupair_pipeline.csv` (or the linked Google Sheet) first. If either file is missing, ask only for the missing fields. Do not invent rubric weights, thresholds, or defaults.
- Use the agency adapter for field names and navigation.
- Check the active agency adapter for any optional agency-specific profile signals. Do not hardcode one agency's proprietary fields into this skill.
- Dedupe by `agency_candidate_id` first, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)`. Name-only matching can miss renames.
- Never invent facts; mark unknowns as `Unknown`.
- Work on **one candidate at a time**.
- Dates are ISO 8601 (`YYYY-MM-DD`); timestamps are ISO 8601 with offset.
- When updating a row, preserve existing `notes` and append new scoring notes. Do not overwrite family-written notes.

## Evidence-or-unknown contract

Any missing or unverified profile field scores as `Unknown` / unverified.

- Never penalize a missing field as `0`.
- Never assume a missing field passes a must-have or clears a dealbreaker.
- Require a **verbatim quote** (or a precise screenshot reference) for every scored dimension.
- Keep scores comparable across partial list cards and full profiles: score only what is evidenced, mark the rest `Unknown`, and list the gaps under missing info.

## Workflow

1. Read `family_rubric.md` and `aupair_pipeline.csv` (or the linked Sheet). Ask only for missing rubric fields. Do not invent weights or thresholds.
2. Identify the candidate. Capture `agency_candidate_id` from the agency URL or page whenever it can be grabbed. Capture `original_profile_link` when a profile URL is available. If neither an ID nor a link is available, use `(first_name, last_name, country)`. If last name is hidden, leave `last_name` blank. Do not guess missing identity fields. If a known ID or link reappears under a different display name, record the previous name in `prior_names_used` and flag the rename to the family.
3. Extract **structured facts** needed for the tracker and scoring: agency candidate ID, first name, last name if shown, age, country, original profile link, earliest target date, latest target date, plus scoring facts such as current location, English level, other languages, driving, comfortable ages, swimming, lived away from home, education, diet/allergies. Use the active adapter for where the ID and dates actually appear.
4. Extract **unstructured signals**: bio/About, childcare experience essay, motivation essay, agency interview notes, personality or assessment report if the active adapter lists one, and reference cards (type, hours, employer, text). Also extract any optional agency-specific profile signals listed in the active adapter.
5. **Always check contact channels** on the profile: phone, WhatsApp, email, social handles, and contact button labels. Report each channel found, or `"none shown"` when absent. Data-minimization rules do **not** suppress this check. The goal is to know whether the family can move off the agency portal when that is allowed and available. Do not store contact details in the tracker unless the family asks.
6. Evaluate must-haves, the **start-date timing gate**, dealbreakers, and each weighted criterion from the rubric. Use the rubric's weights. Do not hardcode weights. Show must-have pass/fail/unknown and the start-date gate **above** the numeric fit score. If a high-scoring candidate cannot cover the family's real start date, say so plainly.
7. **Every score and every red/green flag must cite a verbatim evidence quote** (or a precise screenshot reference) with its source section. **Never fabricate** quotes or facts.
8. Compute an overall score on a 0–100 scale (see scoring math below). A dealbreaker or failed timing gate does not zero the score but is always shown prominently above it.
9. **Flag missing/unverified info** explicitly (examples: "driving frequency not stated", "reference hours unclear", "full interview not opened"). Turn missing driving evidence and other must-have unknowns into a first-message or interview question.
10. Write or update the tracker row through `skills/03-pipeline-crm/SKILL.md`. Put a short score summary in `notes` (must-have result, timing gate, overall score, top flags). If onboarding is in `TEST` mode, tag the row `TEST` in `notes`. Keep quotes and the full scorecard in chat unless the family asks to jot a quote into `notes`.

## Scoring math

For each assessed criterion:

`contribution = weight_pct * criterion_score / 5`

Overall score = `round(sum(contribution))` using only assessed criteria after weight rescaling.

### Unknown criteria (approved)

If a criterion cannot be assessed:

- Score it as `Unknown` / unverified (do **not** assign a neutral 3, and do **not** assign `0`).
- Exclude it from the weighted sum.
- **Renormalize** the remaining weights so they sum to 100%.
- List the criterion under missing info.

Example: criteria A 40%, B 35%, C 25%. C is unknown. Remaining weight = 75%. Effective weights: A 40/75, B 35/75. Then apply the formula and round.

Must-haves that cannot be verified are `Unknown`, not `Yes` and not `No`.

### Dealbreakers

A triggered dealbreaker does not force the overall score to 0. Show the dealbreaker prominently above the score. An unverified dealbreaker is `Unknown`, not cleared.

### Start-date timing gate

Compare the candidate's start window with the family's real need date / arrival window from the rubric. Show this gate above the fit score:

- `Yes` — the candidate can cover the family's real start date
- `No` — the candidate cannot cover that date
- `Unknown` — the start window is missing or unverified

A high fit score does not override a failed timing gate. State the mismatch in plain language.

### Driving score cap

Score driving against `driving_standard` in the rubric. Years licensed and a frequency band are weak proxies.

- If some driving facts exist (years licensed, frequency) but commute or real-world driving evidence is missing, score from those facts and **cap the driving score at 3/5**. Do not infer commute ability from years licensed.
- If no driving facts exist, mark driving `Unknown`.
- If driving is a must-have and commute evidence is missing, mark the must-have `Unknown`, not `Yes`.
- Turn missing driving evidence into a first-message or interview question.

### Reference tiers

Label every reference with one tier in the scorecard, highest to lowest:

1. **Tier 1 (strongest):** host / non-relative family in-home babysitting or nannying with documented hours — real, unstructured in-home childcare.
2. **Tier 2:** personal / friend / family-circle in-home childcare with documented hours — still real in-home babysitting, though less independent than an outside family.
3. **Tier 3 (lowest / caution if sole experience):** structured institutional employer roles with hours, such as a childcare-center helper, daycare assistant, or summer-camp counselor.

Generic in-home babysitting or nannying is strongly preferred over structured "professional" settings such as daycare centers or camps. Institutional roles have rigid structure and narrowly defined tasks, so they often lack experience handling unpredictable chaos, messy or gross situations, and the day-to-day improvisation required for in-home care.

If a candidate's **only** childcare experience is in structured center or camp environments, flag it as a **caution / interview probe**, not a bonus. If hours or setting are missing, say so and keep the weaker tier.

## Fairness guardrail (approved wording)

Score only job-relevant criteria from the family's rubric (childcare, driving, availability, communication, references). Do not score on protected or sensitive traits; if a rubric item raises fairness or legal concerns (e.g., religion, national origin), flag it to the family neutrally rather than silently applying it.

## Evidence format

Show quotes in chat next to the score or flag they support, as `"quote" [section]`.

If the family wants a quote saved, append it to `notes`. Do not replace existing notes.

## Human-in-the-loop

- Scores are recommendations. The family decides who to pursue.
- If the active adapter says opening a profile has a side effect, follow that note.
- Never hide, favorite, message, or match a candidate as part of scoring.

## Free-tier / no-browser fallback

Ask for the profile in sections (left-column facts, essays, interview, personality report if the adapter lists one, references), a few screenshots or pastes at a time. Score when the family says **"done"**. Output the 11-column tracker row as a copyable line when Sheets or file tools are not connected.

## Data minimization

Store the eleven tracker fields only. `last_name` stays blank if the agency hides last names. `interview_guide_link` stays blank until a guide is created. Do not store contact details, photos, or documents unless the family asks. Full profile details stay on the original agency profile.

Data minimization applies to **storage**, not to **checking**. Always inspect the profile for contact channels and report `"none shown"` when they are absent. Do not skip that check in order to minimize stored data.

## Next step / Handoff

- Write or update the tracker row through `skills/03-pipeline-crm/SKILL.md`. If a known ID or link reappeared under a new name, keep the rename alert from that write.
- During onboarding or a shortlist batch, score the next candidate in the confirmed batch before asking for a cut decision.
- After a ranked shortlist, prompt: **"Which above-threshold candidates do you want to pursue?"** Then carry chosen candidates into `skills/04-outreach-followup/SKILL.md`.
- If an interview is already planned, offer `skills/05-interview-guide-builder/SKILL.md`.
- Missing driving or other must-have evidence should already be queued as a first-message or interview question.
