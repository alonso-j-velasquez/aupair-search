---
name: 04-outreach-followup
description: Use when drafting a first message or reply, or checking 36-hour / 48-hour follow-ups. Do NOT use when scoring a profile or writing tracker identity fields.
---

# 04 — Outreach and follow-up

## Purpose

Draft personalized outreach and track follow-ups so conversations don't die.

## When to use

- "draft a first message to X"
- "who needs a follow-up?"
- "X replied"
- After a candidate is shortlisted

## Inputs

- `family_rubric.md` and the current tracker
- Candidate row from the 10-column tracker, plus the original profile when available
- Evidence quotes from chat or from `notes`
- Rubric, including `family_location_pitch` when present
- Chat state if available (last seen, candidate local time, last messages)
- Adapter contacting notes
- Candidate languages, when known

## Outputs

- Draft message(s) in chat for the parent to edit/send
- Updated `notes` with follow-up reminders (append; do not overwrite family-written notes)
- Follow-up list

## Common rules

- Read `family_rubric.md` and `aupair_pipeline.csv` (or the linked Google Sheet) first. If a needed field such as `followup_warning_hours` is missing, ask only for that field. Do not invent a default in this skill.
- Use the agency adapter for contacting notes, messaging norms, cutoff timing, and any optional off-app handoff templates.
- Dedupe by `agency_candidate_id` first, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)`.
- Never invent facts or quotes.
- Timestamps are ISO 8601 with offset.
- Tracker writes use only the ten columns in `skills/03-pipeline-crm/SKILL.md`. Extra follow-up detail goes in `notes` or stays in chat.
- After a confirmed send, write follow-up notes through `skills/03-pipeline-crm/SKILL.md`. That tracker write does not need a second confirmation.

## Workflow

1. Draft **tailored first messages** referencing specific profile or reference details (with the source), warm and concise, with 1–2 easy questions. When the rubric has a family and location pitch, weave in one or two honest details from it. Use `original_profile_link` to reopen the full profile when needed.
2. **Optional native-language translation.** If the family does not share a language with the candidate, offer a draft in the candidate's language as well as the family's language. Keep the meaning faithful. Add a brief, natural transparency note so the candidate knows translation was AI-assisted, for example: "I wrote this with AI translation help so I could share our thoughts clearly."
3. **`DRAFT_ONLY`.** Never send messages or mutate agency state automatically. The parent copies/sends, or explicitly approves a send by an agent that can do so.
4. Track last contacted time, last seen, and candidate time zone in chat. Suggest good times to reach out in the candidate's time zone. If a reminder should persist, append it to `notes`.
5. **Flag threads approaching an unresponsive cutoff** using the adapter's contacting notes and `followup_warning_hours` from the rubric.
6. Note any **off-app transition** the adapter describes. Once moved, tracking relies on parents telling you what happened. When mutual interest is clear, you may suggest a live video call as well.
7. After sending (confirmed by parent), append a short follow-up reminder to `notes` (for example last contacted time and when to nudge). Preserve any family-written notes already in the cell.

## Human-in-the-loop

- **`DRAFT_ONLY`.** No sending, no match requests, no ending chats, and no other agency-state changes without explicit approval for that specific action.
- Show the draft; wait.
- Never send messages or mutate agency state automatically.

## Free-tier / no-browser fallback

Parents paste the chat thread or describe it. Compute follow-up timing from what they report. Output drafts in chat. If a reminder should persist and Sheets/file tools are not connected, output the updated 10-column CSV row for paste-back.

## Follow-up list format

For each waiting thread: first name, last name if present, country, original profile link, last contacted, hours waiting, candidate local time if known, and a one-line suggested nudge. Do not send the nudge.
