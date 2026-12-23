---
name: 03-pipeline-crm
description: Own the canonical 34-column aupair_pipeline CSV or Google Sheet. Add, update, dedupe by (agency, au_pair_id), track stages, preserve parent-edited columns, compare candidates, and export rows for web chats.
---

# 03 — Pipeline CRM

## Purpose

Own the canonical `aupair_pipeline.csv` / Google Sheet: add, update, dedupe, stage tracking, parent votes and notes, comparisons, exports.

## When to use

- After scoring
- "add to shortlist"
- "move X to Interview 1"
- "compare my top 3"
- "show everyone we're waiting on"
- "mark X as passed"
- Parents report edits

## Inputs

- Current tracker
- Rows from scoring
- Parent instructions

## Outputs

- Updated tracker (or CSV rows/diff for web chats)
- Tables in chat

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Re-read the tracker immediately before every write.
- Every candidate is keyed by `(agency, au_pair_id)`.
- Never invent facts; mark unknowns as `Unknown`.
- Dates are ISO 8601 (`YYYY-MM-DD`); timestamps are ISO 8601 with offset.

## Canonical schema (34 columns, exact order)

```
agency,au_pair_id,first_name,age,home_country,current_location,earliest_arrival,latest_arrival,stage,overall_score,must_have_pass,dealbreaker_flags,english_level,other_languages,driving_experience,driving_frequency,licensed_since,comfortable_ages,swimming,lived_away_from_home,references_summary,top_green_flags,top_red_flags,evidence_quotes,parent_a_vote,parent_b_vote,shared_notes,au_pair_last_seen,au_pair_timezone,last_contacted_at,next_followup_due,end_or_pass_reason,profile_captured_at,profile_url_or_ref
```

- One row per candidate.
- UTF-8, comma-separated, RFC 4180 quoting.
- Multi-value cells use `; ` as separator.
- Unknown values: `Unknown`. Not applicable / not captured: blank.
- Header row must never be renamed or reordered.
- Parents may add extra columns to the right; preserve them.

### Column notes

| Column | Notes |
| --- | --- |
| `agency` | Part of the canonical key. Examples: `Cultural Care`, `Au Pair in America`, `Other`. |
| `au_pair_id` | Canonical key within an agency. Keep leading zeros. Plain text in Sheets. |
| `stage` | Parent-owned. See stages below. |
| `overall_score` | Integer 0–100 from scoring. |
| `must_have_pass` | `Yes` \| `Partial` \| `No` |
| `dealbreaker_flags` | `; `-separated ids/short labels; blank if none. |
| `parent_a_vote` / `parent_b_vote` | `Yes` \| `Maybe` \| `No` \| blank. Parent-owned. |
| `shared_notes` | Parent-owned free text. |
| `end_or_pass_reason` | Parent-owned. Required when moving to `Passed`. |
| `profile_url_or_ref` | URL or reference such as `screenshots 2026-12-23`. |

## Deduplication

1. Key = `(agency, au_pair_id)`, compared case-insensitively after trimming whitespace.
2. If a row with the key exists, update it; never append a duplicate.
3. If `au_pair_id` is missing, do not guess; ask the family, or add the row with `au_pair_id = UNKNOWN-<n>` and note it in `shared_notes` only with parent consent.
4. Same person across two agencies = two rows (different keys); mention the possible duplicate in chat.

## Stages

`New` → `Shortlisted` → `Messaged` → `Interview 1` → `Interview 2` → `References` → `Finalist` → `Matched`

`Passed` from any stage. Record `end_or_pass_reason` when moving to `Passed`.

Confirm stage changes to `Passed` or `Matched`. Never delete rows; use `Passed`.

## Parent-owned columns (preserve on re-score)

Never overwrite these unless a parent explicitly asks:

- `stage`
- `parent_a_vote`
- `parent_b_vote`
- `shared_notes`
- `end_or_pass_reason`

Agent-owned columns (scores, extracted facts, flags, quotes, capture time) may be refreshed. If a refreshed value contradicts a previous one, mention it in chat.

## Safe-update rules

1. Re-read the tracker immediately before writing.
2. Preserve parent-owned columns on re-score or refresh.
3. Never delete rows or columns; never rename headers.
4. Never reorder rows silently; parents may sort freely, since identity is by key.
5. For Google Sheets, keep values as plain text where leading zeros matter (`au_pair_id`).
6. Respect parents' manual edits.

## Side-by-side comparison

Markdown table in chat for 2–5 candidates:

- key facts
- must-have result
- dealbreakers
- overall score
- top green/red flags
- votes
- stage

## CSV diff/export for free web chats

Return the changed rows **with header** and say whether each is **new** or **updated**, plus the key `(agency, au_pair_id)`, so the user can paste into the right row.

## Free-tier / no-browser fallback

Ask the user to upload/paste the current CSV (or share the Sheet link if the chat can read it), then output updated rows.

## Human-in-the-loop

- Stage changes to `Passed` or `Matched` are confirmed.
- Never delete rows.
- Never commit real candidate data to the public repo.
