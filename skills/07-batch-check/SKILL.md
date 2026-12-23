---
name: 07-batch-check
description: Use when checking a new candidate batch, manually or on a scheduled monitor run, against the saved rubric and tracker. Do NOT use when configuring or pausing the monitor schedule, or deeply scoring one standalone profile the family already opened.
required_capabilities: []
optional_capabilities: [browser]
---

# 07 — Batch check

## Purpose

Execution-only candidate-batch check. Use it **on demand** when the family says "check the latest candidate batch" or pastes a new list, and **on schedule** when the routine configured in `06-monitor-setup` invokes it.

## When to use

- Use when checking a new candidate batch (manually or on a scheduled monitor run) against the saved rubric and tracker.
- Do NOT use when configuring or pausing the monitor schedule (`06-monitor-setup`).
- Do NOT use when deeply scoring one standalone profile the family already opened (`02-candidate-scoring`).

## Inputs

- Saved `family_rubric.md` and `aupair_pipeline`
- New candidate list from a live saved search (browser optional) or pasted cards
- Monitor settings from `06-monitor-setup` when this is a scheduled run: threshold, alert channel, profile-opening policy
- Adapter navigation and view-guard notes

## Outputs

- Ranked new matches at or above the threshold
- New or updated 11-column tracker rows, verified by read-back
- Rename alerts when a tracked ID reappears under a new display name
- A concrete cut-decision prompt; outreach stays draft-only

## Common rules

- Read `family_rubric.md` and `aupair_pipeline.csv` (or the linked Google Sheet) first. If `alert_score_threshold` is missing, ask only for that field. Do not invent a default in this skill.
- Use the agency adapter for navigation and any view-guard notes.
- Dedupe by `agency_candidate_id` first, then by `original_profile_link`, and only as a last resort by `(first_name, last_name, country)`. Name-only matching can miss renames.
- Never invent facts.
- Never run monitor-setup questions during a scheduled batch check.
- New rows use only: `agency_candidate_id,first_name,last_name,age,country,original_profile_link,interview_guide_link,earliest_target_date,latest_target_date,prior_names_used,notes`. Leave `interview_guide_link` blank until a guide is created. Put a short score summary in `notes`. If the run is `TEST`, tag `TEST` in `notes`.
- Browser is optional. Use it only when checking live saved searches. Pasted lists do not need a browser.

## Workflow

1. Read saved `family_rubric.md` and `aupair_pipeline`.
2. Screen new candidates against must-haves.
3. Skip already-tracked `agency_candidate_id`s. If a known ID or link reappears under a different display name, treat it as the same candidate, record the previous name in `prior_names_used`, and flag the rename.
4. Respect the profile-opening / view-count confirmation policy. If opening a full profile marks the candidate as viewed, confirm how many profiles to open before opening any, unless a scheduled run already has that policy saved.
5. Deep-score above-threshold new matches via `skills/02-candidate-scoring/SKILL.md`, one at a time.
6. Log rows via `skills/03-pipeline-crm/SKILL.md`, with read-back verification.
7. Present ranked new matches and alert the family for the concrete cut decision: **"Which above-threshold candidates do you want to pursue?"**
8. Carry chosen candidates into `skills/04-outreach-followup/SKILL.md`. Strict `DRAFT_ONLY`. Never message automatically.

If a card cannot be scored to the threshold, say what is missing rather than opening the profile unless the family allowed opening. Missing card fields are `Unknown`, never `0` and never assumed to pass.

If the active adapter asks for pool composition, report it so the family can see whether filters are doing the work.

Read-only on the agency site: never hide candidates, favorite, message, or change saved searches.

## Human-in-the-loop

- Alert and shortlist only. All follow-up actions are initiated by a parent or legal guardian.
- Log scored new matches through `03` without asking again for each file edit.
- Ask the cut decision. Never message a candidate from a batch check.
- Tell the family if a check opened profiles and the adapter says that marks them viewed.

## Tool-boundary fallbacks

- **Browser available:** check live saved searches, then score and log.
- **No browser:** ask the family to paste search-result cards. Do not refuse or claim this skill cannot run.
- **Web or voice chat without live file or Sheets tools:** output copy-pasteable 11-column CSV rows for new matches.

## Free-tier / no-browser fallback

Offer: **"paste your search results and I'll tell you who's new."** Score from the pasted cards. Output copy-pasteable CSV rows when Sheets or file tools are not connected.

## Next step / Handoff

- After scoring and logging new matches, prompt the cut decision, then carry chosen candidates into `skills/04-outreach-followup/SKILL.md`.
- If a known ID or link reappeared under a new name, keep the rename alert and the same tracker row.
- To change schedule, threshold, alert channel, opening policy, or to pause monitoring, hand off to `skills/06-monitor-setup/SKILL.md`.
- Do not message anyone from the batch. Outreach stays draft-only in `04`.
