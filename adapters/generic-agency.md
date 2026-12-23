# Generic agency adapter

Fallback for any agency other than Cultural Care.

Agency label for the tracker: use the agency's public name, or `Other` if the family prefers.

## Defaults

- Intake: **Path B** (paste, screenshots, or print-to-PDF) unless the agent has a browser the family can sign into **and** the family asks you to open the site.
- Never store credentials. Never ask for a password during install or scoring.
- Stay read-only on any agency site unless the parent approves a specific action.

## Candidate identity

1. Ask the family for the candidate ID as the agency shows it. Keep leading zeros.
2. If no ID exists, do not guess. Ask, or use `UNKNOWN-<n>` only with parent consent, and note it.
3. Key remains `(agency, au_pair_id)`.
4. The same person on two agencies is two rows. Mention the possible duplicate in chat.

## Field mapping

Map whatever fields exist to the 34-column schema in `skills/03-pipeline-crm/SKILL.md`.

Typical mappings:

| If the profile shows | Tracker column |
| --- | --- |
| Candidate ID | `au_pair_id` |
| First name | `first_name` |
| Age | `age` |
| Country of origin | `home_country` |
| Current location | `current_location` |
| Arrival window | `earliest_arrival`, `latest_arrival` |
| English / language notes | `english_level`, `other_languages` |
| Driving | `driving_experience`, `driving_frequency`, `licensed_since` |
| Ages they will care for | `comfortable_ages` |
| Swimming | `swimming` |
| Lived away from home | `lived_away_from_home` |
| References | `references_summary` |

Mark missing fields `Unknown`. Leave not-applicable fields blank.

## Path B intake

Ask for the profile in sections, a few pastes or screenshots at a time:

1. ID and basic facts
2. Bio / about
3. Childcare experience
4. Motivation / why au pair
5. Interview or language notes
6. Personality or agency assessment, if any
7. References

Score when the family says **"done"**. Put verbatim quotes in `evidence_quotes`. Never invent missing sections.

## Path A (only if the family asks and a browser is available)

- User signs in.
- Read only what is needed to score or track follow-up.
- Do not message, favorite, hide, match, or change settings without explicit approval.
- If opening a profile has a visible side effect, tell the family.

## Contacting

- Draft messages for the parent to send.
- Track follow-ups from what the family reports if you cannot read the agency chat.
- If the agency uses a response-time cutoff, warn before it using the rubric's `followup_warning_hours` (default 36).
