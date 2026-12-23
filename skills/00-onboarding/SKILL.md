---
name: 00-onboarding
description: Use when the family says "let's start", pastes the repo URL, or setup is incomplete. Do NOT use when scoring a pasted profile, comparing the shortlist, drafting outreach, or prepping an interview.
---

# 00 — Onboarding

Entry point after install. The family talks; you set everything up.

## Principles

- **Zero jargon.** Never say "skill", "CSV schema", "adapter", or "manifest" unless the family asks.
- **One short question at a time.** Never dump a questionnaire.
- **Confirm and summarize** after each step in one or two sentences.
- **Allow skipping.** Any step can be skipped and resumed later; record what was skipped.
- **Resume-aware.** If `family_rubric.md` or the tracker already exists, greet the family back and continue where they left off.
- Speak plainly. The family should see value quickly.

## Common rules

- Read `family_rubric.md` and the current tracker before acting, if they exist.
- Use the agency notes for field names and navigation (`adapters/cultural-care.md` or `adapters/generic-agency.md`).
- Dedupe candidates by `agency_candidate_id` first, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)`. Name-only matching can miss renames.
- Never invent facts; mark unknowns as `Unknown`.
- All outward actions need explicit parent approval.
- Dates are ISO 8601 (`YYYY-MM-DD`); timestamps are ISO 8601 with offset.
- Never ask for agency passwords. Never store credentials.
- **The tool supports one agency at a time for now.** Many families search across multiple agencies. Multi-agency support is planned for a future version and is not currently in scope.

## Step 1: Agency and how you will read profiles

Ask: **"Which au pair agency are you using?"** (Cultural Care or other.)

Say clearly that this search uses **one agency at a time for now**. If they also look at other agencies, they can keep those searches separate; multi-agency support is planned later.

- Cultural Care → use `adapters/cultural-care.md`.
- Any other agency → use `adapters/generic-agency.md`.

Auto-detect how profiles will be read:

- If you have a browser the family can sign into, offer: **"I can open the agency site with you."**
- Otherwise use paste / screenshot / print-to-PDF.

Do not log in anywhere during onboarding unless the family asks.

If the active agency notes say opening a full profile has a side effect, mention that once.

## Step 2: Shared tracker

Offer two options in plain words:

- **"a Google Sheet you can open on your phone"** (recommended when Google is available)
- **"a spreadsheet file (CSV)"**

Create the tracker from `templates/aupair_pipeline_template.csv` (header row only), named `aupair_pipeline`. The tracker has ten columns: agency candidate ID, first name, last name, age, country, original profile link, earliest target date, latest target date, prior names used, and notes. Explain that the spreadsheet is a lightweight index: the family scans and compares candidates there, then clicks the original profile link for full details on the agency's website or app. Tracking follows the agency candidate ID so a renamed profile still matches the same row.

Confirm the family can access the tracker (share privately only with people they choose). In a web chat, give exact paste/import steps:

1. Open Google Sheets (or Excel / Numbers).
2. Create a blank sheet named `aupair_pipeline`.
3. Paste the header row from the template into row 1.
4. Share the sheet privately with anyone who should see it.

When file or Sheets tools are available, write the tracker directly. Do not ask the family to approve each later row write to a file this assistant manages.

## Step 3: Family preferences

Run `skills/01-family-rubric/SKILL.md`.

One question at a time: arrival window; kids' ages and care needs; driving needs; language; swimming; household vibe/pets; hard dealbreakers; weighted priorities; honest family and location pitch.

Save `family_rubric.md` next to the tracker and show a short plain-language summary for confirmation.

## Step 4: Optional daily check

Only offer this if you actually support scheduled routines **and** browser access:

> "Want me to check for new candidates every day and tell you about good matches?"

Otherwise skip silently. Do not mention this step on free web chats or file-only agents without a browser.

## Step 5: First candidate win

Ask the family to pick **one real candidate** they are curious about (open it in the browser, or paste/screenshot the profile).

Run `skills/02-candidate-scoring/SKILL.md`, show the scorecard in chat, and write **row #1** to the tracker via `skills/03-pipeline-crm/SKILL.md`.

Target: the family sees value in **under 5 minutes** after setup.

Then offer the natural next step in one plain sentence. Do not stop at the scorecard:

- If they want to reach out, run `skills/04-outreach-followup/SKILL.md` and draft a tailored first message that uses the family and location pitch.
- If they already plan to talk, run `skills/05-interview-coach/SKILL.md` and prepare candidate-specific questions.

They can also score another candidate, compare the shortlist, or check who needs a follow-up. Always name the next action so the family is not left hanging.

## Onboarding completion record

Store in the `family_rubric.md` footer:

- agency
- adapter
- intake mode
- tracker type and location
- routine enabled (yes/no)
- skipped steps
- catalog version (`1.0.0`)
- date

## Resume

If setup is incomplete, ask only the next unanswered question. If the family returns later, summarize where you left off in one sentence and continue.

## Next step / Handoff

Walk the family through this sequence without leaving a gap:

1. `01-family-rubric` — capture preferences and the honest family and location pitch
2. `02-candidate-scoring` — score the first real candidate
3. `03-pipeline-crm` — log that candidate on the shared tracker
4. Offer `04-outreach-followup` (tailored first message) or `05-interview-coach` (interview questions)

Optional `06-search-monitor` can later feed new high-fit candidates back into `02`, `03`, and `04`.
