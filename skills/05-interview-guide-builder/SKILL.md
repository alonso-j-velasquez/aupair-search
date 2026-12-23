---
name: 05-interview-guide-builder
description: Use when a candidate is entering interview prep, building or updating a per-candidate Interview Guide, scheduling a call, or debriefing after a conversation. Do NOT use when scoring a profile that has not been interviewed or drafting first outreach.
---

# 05 — Interview guide builder

## Purpose

Build one editable Interview Guide per au pair who is entering interview prep, then turn post-call notes into updated scores, flags, and tracker takeaways. The guide is a live cheat sheet a parent or legal guardian can edit during the call and use afterward.

## When to use

- "prep me for my interview with X"
- "build an interview guide for X"
- A candidate is entering interview prep after outreach
- "we just talked to X, here are my notes"
- Scheduling help

## Inputs

- `family_rubric.md` and the current tracker
- Candidate row from the 11-column tracker, including `interview_guide_link` when a guide already exists
- Original profile via `original_profile_link` when available
- Evidence quotes, missing-info list, scoring flags, and the rubric
- Post-call notes from the candidate's Google Doc, or pasted notes / transcript from a parent or legal guardian
- Active agency adapter for field names and any personality or assessment report
- `family_location`, `family_location_pitch`, `languages`, `schedule_notes`, `driving_standard`, and kid-care needs from the rubric
- Scheduled time, when known, in both the host family's time zone and the candidate's time zone

## Outputs

- One filled Interview Guide per candidate (Google Doc by default; Markdown or formatted chat when Docs/Drive is not connected)
- `interview_guide_link` written to that candidate's tracker row through `skills/03-pipeline-crm/SKILL.md`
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
- Tracker writes use only the eleven columns in `skills/03-pipeline-crm/SKILL.md`.
- Fill every Interview Guide for that specific candidate. Do not hand the family a blank template.
- Use inclusive family wording. Speak to any parent or legal guardian. Do not assume a two-parent household.

## Core deliverable: per-candidate Interview Guide

Default output for each candidate entering interview prep is **one Google Doc per au pair**, titled:

`Interview Guide — <First Last> (<agency_candidate_id>)`

If last name is hidden, use the first name only. If `agency_candidate_id` is missing, use `Unknown` in the title and say so.

The Doc is a live cheat sheet: the host family can edit it during the call, jot answers inline, and keep post-call notes in the same document.

If Google Docs/Drive is not connected (free-tier / no-Drive fallback), generate a complete Markdown document named:

`interview_guide_<first>_<last>_<agency_candidate_id>.md`

or formatted chat output ready to copy into Google Docs. Use lowercase names in the filename. If last name is blank, omit that segment.

Fill **all content** specifically for that candidate using `family_rubric.md`, the candidate's profile (`original_profile_link`), scoring / evidence / flags, and location context. Reopen `original_profile_link` for full profile details. Use `earliest_target_date` and `latest_target_date` from the tracker.

If a guide already exists for this candidate (`interview_guide_link` is filled), update that same document when prep changes. Do not create a second guide unless the family asks.

### Document structure

Each Interview Guide starts with a compact header, then **4 clear parts**, then a live/post-call notes area.

**Header** (compact):

- Name
- `agency_candidate_id`
- Country
- Age
- `original_profile_link`
- Target dates (`earliest_target_date`, `latest_target_date`)
- Scheduled time in both time zones, or `Unknown` if not yet booked

**1. Questions the host family absolutely needs answered**

Candidate-specific questions that probe:

- weak spots from scoring
- missing or unverified facts
- real driving experience vs. license year, including commute / city vs. highway-country mix when that is the family's driving standard
- real hours with the target kid ages
- reference follow-ups by tier: in-home host / non-relative family with hours > personal / friend in-home with hours > structured institutional daycare / camp. If the only childcare experience is structured center or camp work, probe caution, improvisation, and messy-care situations
- personality-report friction points, using the assessment named in the active adapter when one exists
- logistics: arrival date, program length, schedule, and expectations

For each question, include a short **"why we ask"** and inline space to jot answers during the call.

**2. Questions we anticipate this specific au pair will ask — plus prepared answers**

Tailor likely questions to this candidate's profile, background, home country, interests, driving / social priorities, and the host family's setup. Pair each with an honest, ready-to-say answer grounded in `family_rubric.md`. Never invent family or location facts.

**3. Family & location pitch / positioning talking points (ready at any time during the call)**

Concise, ready-to-use talking points on why this host family and location are a great match. Draw from `family_location_pitch` and verified local facts:

- verified local cost-of-living advantages vs. NYC / LA / Miami (and the U.S. average when lower) for gas, rideshares / taxis, going out to eat / drink / sightsee, and parking
- conditional progressive-area immigration and reproductive health notes **only** when verified local examples can be cited
- shared language highlight if the host family speaks the au pair's native language
- authentic family-life highlights from the rubric

Skip any item you cannot verify. Never invent prices, rankings, or local-environment claims.

**4. Non-negotiables & clarity checkpoints**

Talking points for what is absolutely important for the host family, ready to clarify immediately if the au pair does not seem clear or aligned. Pull from `family_rubric.md`, including schedule realities, driving expectations, house rules, kid-care needs, and J-1 boundaries. If you include a sample weekly schedule, run the J-1 sanity-check first.

**5. Live & Post-Call Notes**

An editable section at the bottom for real-time notes during the call and post-call takeaways. Leave clear space for answers, surprises, and next steps.

After the guide is created, write `interview_guide_link` on that candidate's row through `skills/03-pipeline-crm/SKILL.md`. Leave the field blank until a guide exists. Preserve family-written `notes`.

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

1. Read the rubric, tracker row, profile, score evidence, flags, and location pitch.
2. Build the filled Interview Guide with the header and five sections above.
3. Create the Google Doc when Docs/Drive is connected; otherwise produce the Markdown file or copy-ready chat document.
4. Write `interview_guide_link` through `skills/03-pipeline-crm/SKILL.md`.
5. Show the family where to open the guide. Do not send it to the candidate.

### Scheduling

Coordinate across the candidate's time zone when known. Propose slots in **both** zones. Put the agreed time in the guide header when it is known.

### Debrief

Read notes back from the candidate's Google Doc when `interview_guide_link` is available. If Docs/Drive is not connected, use pasted notes or a transcript from a parent or legal guardian.

Convert those notes into:

- updated criterion scores (with quotes from notes, attributed as `"…" [parent debrief]`)
- new green/red flags
- interview takeaways the family wants to keep

Show the updated scorecard in chat. Write updates through `skills/03-pipeline-crm/SKILL.md` by appending takeaways, score summary, and flags to `notes`. Preserve family-written notes already in the cell. Keep `interview_guide_link` unless the family asks to replace the guide.

### Voice-friendly output

When debriefing or prepping on voice (for example Gemini Live or a voice call), give a concise spoken summary first. Save the full Interview Guide, structured tracker notes, and CSV updates for the written chat turn.

## Human-in-the-loop

- No recording or contacting candidates.
- Confirm before changing how the family is treating a candidate.
- Do not send interview invites automatically.
- The family edits the Interview Guide; this skill does not treat the Doc as a message to the candidate.

## Free-tier / no-browser fallback

Fully conversational. A parent or legal guardian pastes the profile, rubric, and later the call notes. If Google Docs/Drive is not connected, output the complete Markdown Interview Guide or formatted chat document ready to copy into Google Docs. If Sheets or file tools are not connected, output the updated 11-column CSV row for paste-back, including `interview_guide_link` when a guide was produced (or a note that the family should paste the Doc / file link into that cell). After the written debrief, output the updated row with appended `notes`.

## Next step / Handoff

- After prep, the family runs the conversation from the Interview Guide. Do not send the invite.
- After debrief, write takeaways through `skills/03-pipeline-crm/SKILL.md`.
- If the family wants to continue the conversation, hand off to `skills/04-outreach-followup/SKILL.md` for the next draft.
- If they are done with this candidate, they can score the next profile with `skills/02-candidate-scoring/SKILL.md`.
