---
name: 03-pipeline-crm
description: Use when comparing scored candidates, adding or updating shortlist rows, or showing who is waiting. Do NOT use when scoring a new profile from scratch or drafting a message to send.
---

# 03 — Pipeline CRM

## Purpose

Own the canonical `aupair_pipeline.csv` / Google Sheet as a lightweight index: a simple, scannable shortlist with notes. Add, update, dedupe, preserve family-written notes, compare candidates, and export rows.

Families use the spreadsheet to orient themselves and compare candidates at a glance, then click `original_profile_link` to view full profile details on the agency's own website or app. This tool points back to the agency platform and leaves the full profile there.

## When to use

- After scoring
- "add to shortlist"
- "compare my top 3"
- "show everyone we're waiting on"
- "mark X as passed"
- Family reports edits

## Inputs

- Current tracker
- `family_rubric.md`
- Rows from scoring
- Family instructions

## Outputs

- Updated tracker (or CSV rows/diff for web chats)
- Tables in chat

## Common rules

- Read `family_rubric.md` and `aupair_pipeline.csv` (or the linked Google Sheet) first. If a needed field is missing, ask only for that field. Do not invent defaults.
- Re-read the tracker immediately before every write.
- Dedupe by normalized `agency_candidate_id` first, then by normalized `original_profile_link`, and only as a last resort by normalized `(first_name, last_name, country)`.
- Never invent facts; mark unknowns as `Unknown`.
- Dates are ISO 8601 (`YYYY-MM-DD`).
- Keep `notes` preserved or appended-to. Never overwrite family-written notes on update.

## Canonical schema (11 columns, exact order)

```
agency_candidate_id,first_name,last_name,age,country,original_profile_link,interview_guide_link,earliest_target_date,latest_target_date,prior_names_used,notes
```

- One row per candidate.
- UTF-8, comma-separated, RFC 4180 quoting.
- Unknown values: `Unknown`. Not applicable / not captured: blank.
- Header row must never be renamed or reordered.
- Do not add extra tracker columns. Anything beyond these eleven fields goes in `notes` or stays in chat.
- `interview_guide_link` stays blank until `skills/05-interview-guide-builder/SKILL.md` creates a guide, then write the Doc or file link directly through this skill.

### Column notes

| Column | Notes |
| --- | --- |
| `agency_candidate_id` | Unique candidate or profile ID grabbed from the agency URL or page. Primary identity key. |
| `first_name` | Candidate's current display first name. |
| `last_name` | Candidate's current display last name. Leave blank if the agency hides last names. |
| `age` | Candidate's age. |
| `country` | Candidate's home country. |
| `original_profile_link` | Link to the agency profile where the host family can see all details. |
| `interview_guide_link` | Link to that candidate's Interview Guide (Google Doc, or Markdown / file fallback). Blank until a guide is created. Then write it directly via this skill. |
| `earliest_target_date` | Earliest the au pair can come to the US / needs to find a match (`YYYY-MM-DD`). |
| `latest_target_date` | Latest the au pair needs to find a match / come to the US (`YYYY-MM-DD`). |
| `prior_names_used` | Previous display names with last-known dates, semicolon-separated. Never overwrite prior entries. |
| `notes` | Free-text notes: score summary, green/red flags, follow-up reminders, interview takeaways, `TEST` tags, or anything the family wants to jot down. Preserve family-written notes on updates. |

## Deduplication

Au pair agencies allow rampant display-name renaming of the same candidate. Tracking and deduplication MUST anchor on whatever unique agency ID can be grabbed. Normalize before matching. Then compare.

### Primary key: `agency_candidate_id`

If a unique candidate or profile ID can be grabbed from the agency URL or page, that normalized ID is the primary key. Normalize by:

1. Trim whitespace.
2. Lowercase the ID.

Use the active adapter for where to grab the ID.

### Secondary fallback: `original_profile_link`

If no ID is available and a link is present, that normalized link is the key. Normalize by:

1. Trim whitespace.
2. Lowercase the URL.
3. Normalize scheme and host (treat `http`/`https` as the same host identity; lowercase the host).
4. Strip URL query parameters, including tracking params such as `?utm_...`.
5. Strip fragments (`#...`), except keep a hash-routing path when the agency uses hash routes to identify the profile.
6. Strip trailing slashes.

### Last-resort fallback: `(first_name, last_name, country)`

Use this only when neither an ID nor a link is available. Key = `(first_name, last_name, country)`. Before comparing:

1. Lowercase each part.
2. Trim whitespace.
3. Strip accents / diacritics.

A blank `last_name` is allowed when the agency hides last names. Name-only matching can miss renames. Prefer grabbing `agency_candidate_id` or `original_profile_link` whenever possible.

### Match rules

1. If a matching row exists, update it; never append a duplicate.
2. If neither an ID, a link, nor enough name/country identity is available, ask the family. Do not guess.

## Rename detection (`prior_names_used`)

Whenever an existing `agency_candidate_id` (or `original_profile_link`) reappears under a different `first_name` or `last_name`:

1. Move the previous name into `prior_names_used` with its last-known date in ISO format, for example `Maria Lopez (last seen 2026-12-10)`.
2. If `prior_names_used` already has entries, append with `; ` and never overwrite prior entries.
3. Update `first_name` / `last_name` to the current display name.
4. Explicitly flag the rename to the family in chat so they know the candidate changed names.

## Notes (preserve on update)

`notes` is family-owned free text. On re-score, outreach, interview debrief, or refresh:

- Keep existing family-written notes.
- Append new agent notes (score summary, flags, follow-up reminders, interview takeaways) rather than replacing the cell.
- Never overwrite `notes` unless the family explicitly asks to rewrite them.

Identity fields, dates, and the profile link may be refreshed when the source profile changes. If a refreshed value contradicts a previous one, mention it in chat. A display-name change on a matched ID or link is a rename: record it in `prior_names_used` and flag it to the family. Preserve `interview_guide_link` on re-score, outreach, and refresh unless `05-interview-guide-builder` writes a new guide link.

## Tracker writes

Write, append, and update rows **directly** on the family's tracker. Do not ask for confirmation on every row. This assistant manages the tracker file; repeated permission prompts cause families to abandon the flow.

- When Sheets, Drive, or file tools are available: read and write the tracker directly.
- Always dedupe against the current rows before appending.
- After every write, **read the written row back** and verify the key fields and `notes` landed. If the read-back does not match, retry once and tell the family if it still failed.
- Preserve family-written `notes` on every write.
- If onboarding or the rubric is in `TEST` mode, tag the row `TEST` in `notes`. Keep the family's real need date in the rubric, not as a substitute test date on the row.
- Still confirm before deleting a row or removing someone from active consideration.

## Safe-update rules

1. Re-read the tracker immediately before writing.
2. Dedupe against current rows before appending.
3. Preserve and append to `notes` on re-score or refresh.
4. Read the written row back and verify the write succeeded.
5. Never delete rows or columns; never rename headers.
6. Never reorder rows silently; the family may sort freely, since identity is by key.
7. Respect the family's manual edits.

## Side-by-side comparison

Markdown table in chat for 2–5 candidates, using the eleven tracker fields. If a score summary or flags live in `notes` or in the latest chat scorecard, include a short version in the comparison.

## CSV diff/export for free web chats

When Sheets or file tools are not connected, return the changed rows **with header** and say whether each is **new** or **updated**, plus the key (`agency_candidate_id`, `original_profile_link`, or `(first_name, last_name, country)`), so the user can paste into the right row. Do not refuse the skill or claim it cannot run.

## Tool-boundary fallbacks

- **Sheets / Drive / file tools available:** read and write the tracker directly.
- **Web or voice chat without live file, Sheets, browser, or routine tools:** output copy-pasteable 11-column CSV rows (header plus changed rows). Do not refuse or claim this skill cannot run.

## Free-tier / no-browser fallback

If the current CSV or Sheet is not already in the chat, ask the user to paste or upload it once. Then output updated rows for paste-back. Do not ask again for permission to format each row.

## Human-in-the-loop

- Confirm before removing someone from active consideration; prefer a note over deleting the row.
- Never delete rows unless the family asks.
- Never commit real candidate data to the public repo.
- Tracker row writes are not external actions. Sending messages and changing agency state stay behind the draft-only gate in `skills/04-outreach-followup/SKILL.md`.

## Next step / Handoff

- After a shortlist batch is logged, return the ranked rows so onboarding or scoring can prompt the cut decision.
- After the family chooses who to pursue, offer `skills/04-outreach-followup/SKILL.md` for a tailored first message, or `skills/05-interview-guide-builder/SKILL.md` if a conversation is already planned.
- When `05-interview-guide-builder` creates a guide, write `interview_guide_link` on that row and read it back.
- After a comparison or "who is waiting" check, hand waiting threads to `skills/04-outreach-followup/SKILL.md`.
- If a rename was flagged, keep the same row and continue with the current display name.
- New profiles still go through `skills/02-candidate-scoring/SKILL.md` before they are treated as scored.
