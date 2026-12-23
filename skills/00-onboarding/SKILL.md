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
- **Profile-first.** Read an existing host-family profile before asking preference questions. Never re-ask a fact the profile already covers.
- Speak plainly. The family should see value quickly.

## Common rules

- Read `family_rubric.md` and the current tracker before acting, if they exist.
- Use the agency notes for field names and navigation (`adapters/cultural-care.md` or `adapters/generic-agency.md`).
- Dedupe candidates by `agency_candidate_id` first, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)`. Name-only matching can miss renames.
- Never invent facts; mark unknowns as `Unknown`.
- All outward actions need explicit approval from a parent or legal guardian.
- Dates are ISO 8601 (`YYYY-MM-DD`); timestamps are ISO 8601 with offset.
- Never ask for agency passwords. Never store credentials.
- **The tool supports one agency at a time for now.** Many families search across multiple agencies. Multi-agency support is planned for a future version and is not currently in scope.
- Persist onboarding state outside chat after every step: agency, tracker location, rubric answers, profile summary, current step, and test-mode flag. Later sessions must resume from that record without re-asking.

## Test mode

If the family says this is a dry run, practice, or test:

- Set `test_mode: TEST` in the onboarding record.
- Record the family's **real need date** separately from any test answers.
- Tag every tracker row written during the test with `TEST` in `notes`.
- Never enable search monitoring or proactive notifications during a test run.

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

Create the tracker from `templates/aupair_pipeline_template.csv` (header row only), named `aupair_pipeline`. The tracker has eleven columns: agency candidate ID, first name, last name, age, country, original profile link, interview guide link, earliest target date, latest target date, prior names used, and notes. The interview guide link stays blank until a candidate enters interview prep and a guide is created. Explain that the spreadsheet is a lightweight index: the family scans and compares candidates there, then clicks the original profile link for full details on the agency's website or app. Tracking follows the agency candidate ID so a renamed profile still matches the same row.

Confirm the family can access the tracker (share privately only with people they choose). In a web chat, give exact paste/import steps:

1. Open Google Sheets (or Excel / Numbers).
2. Create a blank sheet named `aupair_pipeline`.
3. Paste the header row from the template into row 1.
4. Share the sheet privately with anyone who should see it.

When file or Sheets tools are available, write the tracker directly. Do not ask the family to approve each later row write to a file this assistant manages.

## Step 3: Host-family profile, then preferences

Before preference questions, ask whether a host-family profile already exists on the agency portal, or whether they can paste it. If it exists, read it first.

Run `skills/01-family-rubric/SKILL.md`.

- Present a short summary of what the profile already covers and ask the family to confirm it.
- Ask **only genuine gaps**: facts the profile rarely records, such as dealbreakers, weights, driving standard, swimming requirement, arrival window if missing, and the honest family and location pitch.
- Never re-ask a fact the profile already covers, unless the profile contradicts itself. Then confirm the discrepancy with the family.

Save `family_rubric.md` next to the tracker, including source attribution (profile facts vs. family answers vs. gap answers), and show a short plain-language summary for confirmation.

## Step 4: First shortlist

Onboarding should produce an actionable shortlist, not a one-candidate demo.

1. Ask the family to open or paste a current candidate list (saved search, Explore results, or pasted cards).
2. Screen the list against must-haves. Say who is in, out, or unknown.
3. If the active adapter says opening a full profile marks the candidate as viewed, confirm how many profiles to open before opening any.
4. Deep-score a sequential batch **one at a time** with `skills/02-candidate-scoring/SKILL.md`. Default batch size: **5**. The family can ask for more.
5. Write one tracker row each via `skills/03-pipeline-crm/SKILL.md`.
6. Present a ranked summary. Show must-have and start-date gates above each fit score.

Then prompt the concrete cut decision:

> **"Which above-threshold candidates do you want to pursue?"**

Carry chosen candidates into `skills/04-outreach-followup/SKILL.md`. After a conversation is booked, continue to `skills/05-interview-guide-builder/SKILL.md`. Do not close with a generic "what you can ask me next" menu.

## Step 5: Optional recurring search monitor

This is the final step of one-time setup. Ask only **after** the family has seen the first shortlist and cut decision.

Skip this step entirely during a `TEST` run. Never enable monitoring as a side effect of onboarding or testing.

Only offer this if you actually support scheduled routines **and** browser access, and only as explicit opt-in. Name the schedule, score threshold, and where alerts will appear:

> "Want me to re-run this shortlist check twice a day and tell you here about new matches at or above 70?"

If they say yes, run `skills/06-monitor-setup/SKILL.md`. That skill creates the routine. Later scheduled runs invoke `skills/07-batch-check/SKILL.md`: screen new candidates against the saved rubric, skip already-tracked IDs, flag renames, score new matches, log them, and alert the family for the next cut decision. Outreach stays draft-only.

Otherwise skip silently. Do not mention this step on free web chats or file-only agents without a browser. They can still paste a new list later for an on-demand batch check.

## Onboarding completion record

Store in the `family_rubric.md` footer, and keep it updated as the current step changes:

- agency
- adapter
- intake mode
- tracker type and location
- host-family profile summary
- current step
- test_mode (`TEST` or blank)
- real_need_date
- routine enabled (yes/no)
- skipped steps
- catalog version (`1.0.0`)
- date

## Resume

If setup is incomplete, read the persisted onboarding record and ask only the next unanswered question. If the family returns later, summarize where you left off in one sentence and continue. Do not re-ask confirmed profile facts.

## Next step / Handoff

Walk the family through this sequence without leaving a gap:

1. `01-family-rubric` — read the host-family profile first, then fill only genuine gaps, including the honest family and location pitch
2. `02-candidate-scoring` — screen the list, then deep-score a sequential batch (default 5)
3. `03-pipeline-crm` — log each scored candidate on the shared tracker
4. Prompt the cut decision, then carry chosen candidates into `04-outreach-followup` and later `05-interview-guide-builder`
5. After that first shortlist and cut decision, offer optional `06-monitor-setup` as the final setup step, and only after explicit opt-in. Scheduled runs and later on-demand list checks use `07-batch-check`.
