---
name: 06-monitor-setup
description: Use when setting up, changing, or pausing recurring search monitoring. Do NOT use when running a candidate-batch check right now or deeply scoring one pasted profile.
required_capabilities: [browser, routines]
---

# 06 — Monitor setup (optional)

## Purpose

One-time opt-in setup for recurring search monitoring, offered as Step 5 at the end of `00-onboarding`. Also used later to change schedule, score threshold (default 70), alert channel, or profile-opening policy, and to pause or disable monitoring.

## When to use

- Use when setting up, changing, or pausing recurring search monitoring.
- Offer this as the final step of one-time onboarding, after the family has seen the first shortlist and cut decision.
- Do NOT use when running a candidate-batch check right now or deeply scoring one pasted profile.

## Inputs

- `family_rubric.md` and the current tracker
- Family answers for schedule, threshold, alert channel, and profile-opening policy
- Existing routine state, if monitoring is already on

## Outputs

- Creates, updates, or pauses the scheduled routine whose run prompt invokes `skills/07-batch-check/SKILL.md`
- Saved monitor settings: schedule, threshold, alert channel, profile-opening policy, paused/enabled
- Never runs setup questions during a scheduled run

## Guardrails

- Strictly explicit opt-in. Name the schedule, score threshold (default 70), and alert channel before enabling.
- Skip entirely in `TEST` mode.
- Never enable monitoring as a side effect of onboarding or testing.
- Respect standing no-unprompted-contact rules. Monitoring never messages a candidate.
- Only offer scheduled setup if the agent supports **browser + scheduled routines**. Otherwise skip silently and leave on-demand checks to `07-batch-check`.

## Workflow

1. Confirm this is setup, a settings change, or a pause — not a live batch check.
2. If the run is `TEST`, stop. Do not create or resume a routine.
3. Ask one question at a time:
   - schedule (default: twice daily)
   - score threshold (default: **70**)
   - alert channel
   - profile-opening / view-count policy: cards only (default), open profiles that already clear the card-level threshold, or open every new profile
4. Confirm the choices. Then create or update the scheduled routine. The routine's run prompt must invoke `07-batch-check` only. Do not put setup questions in that run prompt.
5. To pause or disable, stop the routine and record that monitoring is off. Do not delete tracker rows.

## Human-in-the-loop

- No routine is created without explicit opt-in.
- Changing schedule, threshold, alert channel, or opening policy needs family confirmation.
- Pausing is allowed on request. Never message candidates from this skill.

## Free-tier / no-browser fallback

Not available as a scheduled routine. Tell the family they can still ask for a batch check with `07-batch-check` by pasting new search results.

## Next step / Handoff

- After setup, the scheduled routine invokes `skills/07-batch-check/SKILL.md`.
- If the family wants a check right now, hand off to `07-batch-check`. Do not run the batch inside this skill.
- If they want to score one opened profile, hand off to `skills/02-candidate-scoring/SKILL.md`.
