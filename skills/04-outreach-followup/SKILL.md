---
name: 04-outreach-followup
description: Draft personalized outreach and track follow-ups. Never send automatically. Warn at 36 hours before a 48-hour unresponsive cutoff. Use for first messages, follow-up lists, and replies.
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

- Candidate row from the 8-column tracker, plus the original profile when available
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

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for contacting notes.
- Dedupe by `original_profile_link`, or by `(first_name, last_name, country)` when no link is available.
- Never invent facts or quotes.
- Timestamps are ISO 8601 with offset.
- Tracker writes use only the eight columns in `skills/03-pipeline-crm/SKILL.md`. Extra follow-up detail goes in `notes` or stays in chat.

## Workflow

1. Draft **tailored first messages** referencing specific profile or reference details (with the source), warm and concise, with 1–2 easy questions. When the rubric has a family and location pitch, weave in one or two honest details from it. Use `original_profile_link` to reopen the full profile when needed.
2. **Optional native-language translation.** If the family does not share a language with the candidate, offer a draft in the candidate's language as well as the family's language. Keep the meaning faithful. Add a brief, natural transparency note so the candidate knows translation was AI-assisted, for example: "I wrote this with AI translation help so I could share our thoughts clearly."
3. **NEVER send automatically.** The parent copies/sends, or explicitly approves a send by an agent that can do so.
4. Track last contacted time, last seen, and candidate time zone in chat. Suggest good times to reach out in the candidate's time zone. If a reminder should persist, append it to `notes`.
5. **Flag threads approaching the 48-hour unresponsive cutoff.** Cultural Care chats can end as "Unresponsive 48+ hours". Warn at a configurable lead time. Default: **36 hours** since the last message awaiting reply (`followup_warning_hours` in the rubric).
6. Note the **WhatsApp/iMessage transition**: Cultural Care shows a banner encouraging families to move to WhatsApp/iMessage. Once moved, tracking relies on parents telling you what happened. When mutual interest is clear, you may suggest a live video call as well.
7. After sending (confirmed by parent), append a short follow-up reminder to `notes` (for example last contacted time and when to nudge). Preserve any family-written notes already in the cell.

Default reminder: last outbound message + 36 hours, which is before the 48-hour cutoff.

## Human-in-the-loop

- No sending, no match requests, no ending chats without explicit approval for that specific action.
- Show the draft; wait.

## Free-tier / no-browser fallback

Parents paste the chat thread or describe it. Compute follow-up timing from what they report.

## Follow-up list format

For each waiting thread: first name, last name if present, country, original profile link, last contacted, hours waiting, candidate local time if known, and a one-line suggested nudge. Do not send the nudge.
