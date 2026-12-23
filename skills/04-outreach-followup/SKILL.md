---
name: 04-outreach-followup
description: Use when drafting a first message or reply, differentiating the family and location, translating outreach, proposing a live conversation, or checking 36-hour / 48-hour follow-ups. Do NOT use when scoring a profile or writing tracker identity fields.
---

# 04 — Outreach and follow-up

## Purpose

Draft personalized outreach that shows why this family and location would be a good year, then track follow-ups so conversations do not die. Families outside headline metro areas such as New York, Los Angeles, or Miami need this differentiation most.

## When to use

- "draft a first message to X"
- "who needs a follow-up?"
- "X replied"
- After a candidate is shortlisted
- After the family chooses which shortlisted candidates to pursue

## Inputs

- `family_rubric.md` and the current tracker
- Candidate row from the 10-column tracker, plus the original profile when available
- Evidence quotes from chat or from `notes`
- Rubric, including `family_location_pitch`
- Chat state if available (last seen, candidate local time, last messages)
- Adapter contacting notes and messaging policy
- Candidate languages, when known
- Score summary, must-have result, timing gate, missing driving evidence, and contact-channel check from `notes` or the latest scorecard
- Family WhatsApp/phone and email, only if the family explicitly provides them for outreach

## Outputs

- Draft message(s) in chat for the parent to edit/send
- Updated `family_location_pitch` when outreach captured missing differentiators
- Updated `notes` with outreach timestamps and follow-up reminders (append; do not overwrite family-written notes)
- Follow-up list

## Common rules

- Read `family_rubric.md` and `aupair_pipeline.csv` (or the linked Google Sheet) first. If a needed field such as `followup_warning_hours` is missing, ask only for that field. Do not invent a default in this skill.
- Use the agency adapter for contacting notes, messaging norms, cutoff timing, and any optional off-app handoff templates.
- Dedupe by `agency_candidate_id` first, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)`.
- Never invent facts, quotes, or family/location details.
- Timestamps are ISO 8601 with offset.
- Tracker writes use only the ten columns in `skills/03-pipeline-crm/SKILL.md`. Extra follow-up detail goes in `notes` or stays in chat.
- After a confirmed send, write follow-up notes through `skills/03-pipeline-crm/SKILL.md`. That tracker write does not need a second confirmation.
- **`DRAFT_ONLY`.** Never send messages or mutate agency state automatically.

## Workflow

1. **High-fit focus and tailored outreach.** Prefer candidates the family chose from the shortlist, especially those who cleared must-haves, passed the start-date gate, and scored well against the rubric. If the family asks who to write first, start with the highest-fit waiting candidates. In every draft, cite specific details from the candidate's profile, references, and score/rubric fit (with the source). Use `original_profile_link` to reopen the full profile when needed.
2. **Honest family and location differentiation.** Check `family_location_pitch` in `family_rubric.md` for the family's real pitch: home, neighborhood, schools, community, lifestyle, schedule, proximity to nature, cities, transit, or universities, and what makes a year there genuinely great. This matters especially when the family is outside headline metro areas such as New York, Los Angeles, or Miami.
   - If the pitch is missing or thin, pause drafting. Ask 2–3 quick plain-English questions, one at a time or as a brief pair, to capture real differentiators. Confirm the wording, save it back to `family_location_pitch` in `family_rubric.md`, then draft.
   - Never invent generic fluff such as "great community" or "wonderful lifestyle" without a real detail from the family.
   - Weave the confirmed differentiators naturally into first messages and follow-ups so the candidate sees why this family and location is an attractive year, alongside the childcare details.
3. **Structured intra-app first message.** Check the latest contact-channel report. When no direct contact is exposed on the profile, default to this intra-app opener:
   - (a) a tailored opening line referencing a specific profile detail
   - (b) 1–2 honest family/location differentiators
   - (c) 1–2 easy fit questions covering missing must-haves or unknowns, including missing driving evidence
   - (d) the family's WhatsApp/phone and email, using placeholders such as `[family WhatsApp]` and `[family email]` unless the family explicitly provides them for outreach, plus an explicit invitation to move to WhatsApp/iMessage and a request for her number
   Follow the agency adapter's messaging policy. The parent sends. Never send automatically.
4. **English first, then native-language outreach.** Always show the family the **English version first** to approve, then the candidate-language version to send. Do this even if the family speaks the candidate's language. Keep the meaning faithful. Add a simple, honest transparency note that translation was AI-assisted, for example: "I wrote this with AI translation help so I could share our thoughts clearly."
5. **`DRAFT_ONLY`.** Show the draft and wait. The parent copies/sends, or explicitly approves a send by an agent that can do so.
6. **Response-rate and timeout discipline.** After a confirmed send, record the outreach timestamp in tracker `notes` (ISO 8601 with offset). Warn at `followup_warning_hours` from the rubric (typically 36) before the agency timeout named in the adapter. Suggest a light follow-up draft or moving on. Track last seen and candidate time zone in chat, and suggest good times to reach out in the candidate's time zone.
7. **Fast handoff from agency portal chat to real conversation.** Once mutual interest appears, draft a warm message proposing WhatsApp, iMessage, or a short video call while momentum is still there. Respect the agency adapter's messaging policy. Once moved off-app, tracking relies on parents telling you what happened.
8. After sending (confirmed by parent), append a short follow-up reminder to `notes` (last contacted time and when to nudge). Preserve any family-written notes already in the cell. If the run is in `TEST` mode, keep the `TEST` tag in `notes`.

## Human-in-the-loop

- **`DRAFT_ONLY`.** No sending, no match requests, no ending chats, and no other agency-state changes without explicit approval for that specific action.
- Show the draft; wait.
- Never send messages or mutate agency state automatically.
- Confirm pitch wording before saving it to `family_rubric.md`.

## Free-tier / no-browser fallback

Parents paste the chat thread or describe it. Compute follow-up timing from what they report. Output drafts in chat. If a reminder should persist and Sheets/file tools are not connected, output the updated 10-column CSV row for paste-back. If the pitch is missing, still ask the 2–3 differentiator questions and output an updated `family_rubric.md` block.

## Follow-up list format

For each waiting thread: first name, last name if present, country, original profile link, last contacted, hours waiting, candidate local time if known, and a one-line suggested nudge. Do not send the nudge.

## Next step / Handoff

- If the candidate replies with interest, stay in this skill for the reply, then offer a WhatsApp, iMessage, or video-call handoff that follows the adapter policy.
- If a live conversation is booked, hand off to `skills/05-interview-coach/SKILL.md`.
- If the thread hits the warning window, draft a light follow-up or suggest moving on to the next high-fit candidate via `skills/02-candidate-scoring/SKILL.md` and `skills/03-pipeline-crm/SKILL.md`.
- Do not leave the family with a draft and no next action.
