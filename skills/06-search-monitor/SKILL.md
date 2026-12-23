---
name: 06-search-monitor
description: Use when checking saved searches or scoring pasted search-result cards for new matches. Do NOT use when deeply scoring one full profile the family already opened.
required_capabilities: [browser, routines]
---

# 06 — Search monitor (optional)

## Purpose

Periodically check saved searches and surface only new, relevant candidates.

## When to use

Use the scheduled watch only if the agent supports **browser + scheduled routines**, and only after **explicit opt-in**. The family must confirm the schedule, score threshold, and notification surface. Never enable monitoring as a side effect of onboarding or testing. During a `TEST` run, do not enable monitoring or proactive notifications.

If those capabilities are missing, do not refuse the task. Fall back to on-demand paste-in scoring of search-result cards.

## Inputs

- `family_rubric.md` and the current tracker
- Saved searches (use the active adapter's navigation notes)
- Tracker rows, keyed by `agency_candidate_id`, then `original_profile_link`, then `(first_name, last_name, country)`
- Rubric and threshold
- Adapter navigation notes

## Outputs

- Short digest of candidates that are newly added, newly active, or newly have high chat availability, **and** score at or above the threshold
- New 10-column tracker rows when the family asks to add them

## Common rules

- Read `family_rubric.md` and `aupair_pipeline.csv` (or the linked Google Sheet) first. If `alert_score_threshold` is missing, ask only for that field. Do not invent a default in this skill.
- Use the agency adapter for navigation and any view-guard notes.
- Dedupe by `agency_candidate_id` first, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)`. Name-only matching can miss renames.
- Never invent facts.
- Read `alert_score_threshold` from the rubric.
- Default check frequency: **twice daily**. Keep checks infrequent and respect agency site load.
- New rows use only: `agency_candidate_id,first_name,last_name,age,country,original_profile_link,earliest_target_date,latest_target_date,prior_names_used,notes`. Put a short score summary in `notes`. If the run is `TEST`, do not monitor; if a test row is written on request, tag `TEST` in `notes`.
- Search monitoring is strictly explicit opt-in. Name the schedule, threshold, and notification surface before enabling it.

## Workflow

1. Diff results against existing tracker rows by `agency_candidate_id` when a card or URL exposes an ID, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)` when a card has neither an ID nor a profile link. If a known ID or link reappears under a different display name, treat it as the same candidate, record the previous name in `prior_names_used`, and flag the rename.
2. Surface only **newly added**, **newly active**, or **newly high "Most available chats"** candidates above the score threshold. If the active adapter asks for pool composition, report it so the family can see whether filters are doing the work.
3. Read-only on the agency site: never hide candidates, favorite, message, or change saved searches.
4. **Card-first scoring:** follow the active adapter's view-guard notes. Score from list cards first when opening a profile has a side effect.
5. Open full profiles **only as configured by the family**. Ask once how they want this:
   - cards only (default)
   - open profiles that already clear the card-level threshold
   - open every new profile
6. If a card cannot be scored to the threshold, say what is missing rather than opening the profile unless the family allowed opening. Missing card fields are `Unknown`, never `0` and never assumed to pass.

## Human-in-the-loop

- Digest only. All follow-up actions are parent-initiated.
- Do not add rows unless parents agree to shortlist a surfaced candidate.
- After the family asks to add a candidate, write the row through `skills/03-pipeline-crm/SKILL.md` without asking again for each file edit.
- Tell the family if a check opened profiles and the adapter says that marks them viewed.

## Tool-boundary fallbacks

- **Browser + routines available:** run the scheduled watch, read the tracker, and write agreed rows directly.
- **Web or voice chat without live file, Sheets, browser, or routine tools:** do not refuse or claim this skill cannot run. Ask the family to paste search-result cards, score from those cards, and output copy-pasteable 10-column CSV rows for anyone they want to add.

## Free-tier / no-browser fallback

Offer an on-demand: **"paste your search results and I'll tell you who's new."** Score from the pasted cards. Output copy-pasteable CSV rows when Sheets or file tools are not connected.

## Next step / Handoff

- A digest is not the end of the search. For each surfaced candidate the family wants to pursue, run `skills/02-candidate-scoring/SKILL.md`, log through `skills/03-pipeline-crm/SKILL.md`, then offer `skills/04-outreach-followup/SKILL.md`.
- If a known ID or link reappeared under a new name, keep the rename alert and the same tracker row.
- Do not message anyone from the digest. Outreach stays draft-only in `04`.
