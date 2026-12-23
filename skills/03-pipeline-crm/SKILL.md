---
name: 03-pipeline-crm
description: Own the lean 8-column aupair_pipeline CSV or Google Sheet. Add, update, dedupe by original_profile_link or (first_name, last_name, country), preserve notes, compare candidates, and export rows for web chats.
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
- Rows from scoring
- Family instructions

## Outputs

- Updated tracker (or CSV rows/diff for web chats)
- Tables in chat

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Re-read the tracker immediately before every write.
- Dedupe by `original_profile_link`, or by `(first_name, last_name, country)` when no link is available.
- Never invent facts; mark unknowns as `Unknown`.
- Dates are ISO 8601 (`YYYY-MM-DD`).
- Keep `notes` preserved or appended-to. Never overwrite family-written notes on update.

## Canonical schema (8 columns, exact order)

```
first_name,last_name,age,country,original_profile_link,earliest_target_date,latest_target_date,notes
```

- One row per candidate.
- UTF-8, comma-separated, RFC 4180 quoting.
- Unknown values: `Unknown`. Not applicable / not captured: blank.
- Header row must never be renamed or reordered.
- Do not add extra tracker columns. Anything beyond these eight fields goes in `notes` or stays in chat.

### Column notes

| Column | Notes |
| --- | --- |
| `first_name` | Candidate's first name. |
| `last_name` | Candidate's last name. Leave blank if the agency hides last names. |
| `age` | Candidate's age. |
| `country` | Candidate's home country. |
| `original_profile_link` | Link to the agency profile where the host family can see all details. |
| `earliest_target_date` | Earliest the au pair can come to the US / needs to find a match (`YYYY-MM-DD`). |
| `latest_target_date` | Latest the au pair needs to find a match / come to the US (`YYYY-MM-DD`). |
| `notes` | Free-text notes: score summary, green/red flags, follow-up reminders, interview takeaways, or anything the family wants to jot down. Preserve family-written notes on updates. |

## Deduplication

1. If `original_profile_link` is present, that link is the key. Compare after trimming whitespace. Ignore trivial URL differences only when they clearly point to the same profile.
2. If no link is available, key = `(first_name, last_name, country)`, compared case-insensitively after trimming whitespace. A blank `last_name` is allowed when the agency hides last names.
3. If a matching row exists, update it; never append a duplicate.
4. If neither a link nor enough name/country identity is available, ask the family. Do not guess.

## Notes (preserve on update)

`notes` is family-owned free text. On re-score, outreach, interview debrief, or refresh:

- Keep existing family-written notes.
- Append new agent notes (score summary, flags, follow-up reminders, interview takeaways) rather than replacing the cell.
- Never overwrite `notes` unless the family explicitly asks to rewrite them.

Identity fields, dates, and the profile link may be refreshed when the source profile changes. If a refreshed value contradicts a previous one, mention it in chat.

## Safe-update rules

1. Re-read the tracker immediately before writing.
2. Preserve and append to `notes` on re-score or refresh.
3. Never delete rows or columns; never rename headers.
4. Never reorder rows silently; the family may sort freely, since identity is by key.
5. Respect the family's manual edits.

## Side-by-side comparison

Markdown table in chat for 2–5 candidates, using the eight tracker fields. If a score summary or flags live in `notes` or in the latest chat scorecard, include a short version in the comparison.

## CSV diff/export for free web chats

Return the changed rows **with header** and say whether each is **new** or **updated**, plus the key (`original_profile_link`, or `(first_name, last_name, country)`), so the user can paste into the right row.

## Free-tier / no-browser fallback

Ask the user to upload/paste the current CSV (or share the Sheet link if the chat can read it), then output updated rows.

## Human-in-the-loop

- Confirm before removing someone from active consideration; prefer a note over deleting the row.
- Never delete rows unless the family asks.
- Never commit real candidate data to the public repo.
