---
name: 06-search-monitor
description: Optional watch for new candidates. Requires browser and scheduled routines. Scores from list cards first; opening full profiles is configurable because Cultural Care marks profiles viewed. Alert score threshold default 70.
required_capabilities: [browser, routines]
---

# 06 — Search monitor (optional)

## Purpose

Periodically check saved searches and surface only new, relevant candidates.

## When to use

Only if the agent supports **browser + scheduled routines**. Enabled during onboarding Step 4 or later on request.

If those capabilities are missing, do not offer this. Skip silently.

## Inputs

- Saved searches (Cultural Care: named saved searches)
- Tracker rows, keyed by `original_profile_link` or `(first_name, last_name, country)`
- Rubric and threshold
- Adapter navigation notes

## Outputs

- Short digest of candidates that are newly added, newly active, or newly have high chat availability, **and** score at or above the threshold
- New 8-column tracker rows if parents agree

## Common rules

- Read `family_rubric.md` and the current tracker before acting.
- Use the agency adapter for navigation.
- Dedupe by `original_profile_link`, or by `(first_name, last_name, country)` when no link is available.
- Never invent facts.
- Default alert score threshold: **70** (`alert_score_threshold` in the rubric).
- Default check frequency: **twice daily**. Keep checks infrequent and respect agency site load.
- New rows use only: `first_name,last_name,age,country,original_profile_link,earliest_target_date,latest_target_date,notes`. Put a short score summary in `notes`.

## Workflow

1. Diff results against existing tracker rows by `original_profile_link`, or by `(first_name, last_name, country)` when a card has no profile link.
2. Surface only **newly added**, **newly active**, or **newly high "Most available chats"** candidates above the score threshold.
3. Read-only on the agency site: never hide candidates, favorite, message, or change saved searches.
4. **Card-first scoring:** on Cultural Care, opening a profile marks it viewed (`matching/viewed`). Score from list cards first.
5. Open full profiles **only as configured by the family**. Ask once how they want this:
   - cards only (default)
   - open profiles that already clear the card-level threshold
   - open every new profile
6. If a card cannot be scored to the threshold, say what is missing rather than opening the profile unless the family allowed opening.

## Human-in-the-loop

- Digest only. All follow-up actions are parent-initiated.
- Do not add rows unless parents agree.
- Tell the family if a check opened profiles and marked them viewed.

## Free-tier / no-browser fallback

Not available. Instead offer an on-demand: **"paste your search results and I'll tell you who's new."**
