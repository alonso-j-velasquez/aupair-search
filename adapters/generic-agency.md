# Generic agency adapter

Fallback for any agency other than Cultural Care.

## Defaults

- Intake: **Path B** (paste, screenshots, or print-to-PDF) unless the agent has a browser the family can sign into **and** the family asks you to open the site.
- Never store credentials. Never ask for a password during install or scoring.
- Stay read-only on any agency site unless the parent approves a specific action.
- The tracker is a lean 8-column shortlist. Full profile details stay on the agency profile linked by `original_profile_link`.

## Candidate identity

1. Capture `original_profile_link` when the agency shows a profile URL.
2. If no link is available, identify the candidate by `(first_name, last_name, country)`. Leave `last_name` blank if the agency hides last names.
3. If neither a link nor enough name/country identity is available, ask the family. Do not guess.
4. Dedupe rules, including URL and name/country normalization, live in `skills/03-pipeline-crm/SKILL.md`.

## Field mapping

Map whatever fields exist to the 8-column schema in `skills/03-pipeline-crm/SKILL.md`:

`first_name,last_name,age,country,original_profile_link,earliest_target_date,latest_target_date,notes`

Typical mappings:

| If the profile shows | Tracker column |
| --- | --- |
| First name | `first_name` |
| Last name | `last_name` (blank if hidden) |
| Age | `age` |
| Country of origin | `country` |
| Profile URL | `original_profile_link` |
| Earliest arrival / match date | `earliest_target_date` |
| Latest arrival / match date | `latest_target_date` |
| Anything else the family wants to keep | `notes` |

Use driving, languages, swimming, references, and other profile facts for scoring in chat. Do not add extra tracker columns. Mark missing tracker fields `Unknown`. Leave not-applicable fields blank.

## Path B intake

Ask for the profile in sections, a few pastes or screenshots at a time:

1. Name, age, country, dates, and the profile link if they can copy it
2. Bio / about
3. Childcare experience
4. Motivation / why au pair
5. Interview or language notes
6. Personality or agency assessment, if any
7. References

Score when the family says **"done"**. Show verbatim quotes in chat. Put a short score summary in `notes`. Never invent missing sections.

## Path A (only if the family asks and a browser is available)

- User signs in.
- Read only what is needed to score or track follow-up.
- Do not message, favorite, hide, match, or change settings without explicit approval.
- If opening a profile has a visible side effect, tell the family.

## Contacting

- Draft messages for the parent to send.
- Track follow-ups from what the family reports if you cannot read the agency chat.
- If a reminder should persist, append it to `notes` and preserve family-written notes.
- If the agency uses a response-time cutoff, warn before it using the rubric's `followup_warning_hours` (default 36).
