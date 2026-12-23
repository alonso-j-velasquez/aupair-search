# Cultural Care agency adapter (v1)

Agency label for the tracker: `Cultural Care`

Portal: `https://hostfamily.culturalcare.com/`

Based on a live host-family portal audit on 2026-12-23, focused on search, shortlisting, and contacting.

Use this adapter for field names, navigation, and contacting notes. Core scoring and tracker rules live in the skills.

**Never store credentials** in the repo, CSV, prompts, or logs. The user signs in themselves, or the agent's platform vault fills the login.

---

## 7.1 Login flow

- Entry: `https://hostfamily.culturalcare.com/#/onboard`, which leads to `/login`.
- Single-step login: **Email + Password**.
- The portal is a **Flutter web canvas** app. Accessibility must be enabled ("Enable accessibility") on each page for reliable reading by automation.
- Never ask the family to paste a password into chat.

## 7.2 Navigation caveats

- Hash URLs stay on `#/home` for most views.
- `#/matches` fails on direct load. Navigate via the sidebar: `Home`, `Au pairs`, `Chat`, `Support`, `Profile`, `Notifications`.
- Enabling accessibility on **Au pairs** can blank the view until the page is reloaded.

## 7.3 Matched-status caveats

- The `Applications` tab is locked while the family is **Matched**.
- When Matched, opening `Au pairs` shows a gating prompt: "Tell us what you're looking for so we can provide a better experience." Choosing an option (for example "Just browsing") may save a preference on the account. Ask the family before selecting anything.

## 7.4 Search and filters inventory

- Tabs: `Explore`, `Suggested`, `Applications`.
- Sort: `Recommended`, `Recently active`, `Most available chats`.
- 14 filter dropdowns: arrival date, current location, age groups, age, gender, home country, language, personality traits, interests, dietary restrictions, religion, pets, driving frequency, driving experience.
- 4 checkboxes: swimming supervision, lived away from home, single parent, LGBTQIA+ family.
- Plus: `Search by au pair ID`, `Saved Searches`, `Hidden au pairs`.
- Sub-options inside each of the 14 dropdowns were not enumerated in the audit. Do not invent filter values; read them from the live UI or ask the family.

Do not apply religion, national origin, or other sensitive filters as scoring criteria. See the fairness guardrail in `skills/02-candidate-scoring/SKILL.md`.

## 7.5 Shortlisting today

- Only a flat **Favorites** bookmark (accessible from the profile page, not the list cards) and **Hide this au pair**.
- No notes, custom tags, ratings, pipeline stages, side-by-side comparison, or export. The CSV/Sheet pipeline fills that gap.
- Never favorite or hide a candidate without explicit parent approval for that specific action.

## 7.6 Profile extraction map (`#/ap-profile-detail`)

| Profile area | Fields / sections | Maps to CSV |
| --- | --- | --- |
| Left column (structured facts) | Au pair ID (copyable), driving license date and driving frequency, languages, swimming, education, diet/allergies, and other basics (age, country, location, arrival) | `au_pair_id`, `licensed_since`, `driving_frequency`, `other_languages`, `swimming`, `age`, `home_country`, `current_location`, `earliest_arrival`, `latest_arrival` |
| Main: `About` | Bio text | evidence quotes, flags |
| Main: media | Intro video and photos | qualitative only (video not transcribed in v1 unless the agent can) |
| Main: `Childcare experience` | Essay | `comfortable_ages`, evidence quotes |
| Main: `Why do I want to be an au pair?` | Essay | evidence quotes, flags |
| Main: `Interview with Cultural Care` | English level + `Read full interview` | `english_level`, evidence quotes |
| Main: `NeuroColor results` | Personality chart + `Read full report` | personality-fit scoring, interview probes |
| Main: `References` | Reference cards: type, hours, employer, text + `Read more` | `references_summary`, evidence quotes |

- Always expand `Read full interview`, `Read full report`, and `Read more` on references to get the full text.
- **Side effect:** opening a profile calls `matching/viewed` (marks it as viewed on the account). Mention this once during onboarding. The search monitor scores from list cards first and opens profiles only as the family configured.

## 7.7 Chat and Archive mechanics (`#/home`, `#/archived-chats`)

- Plain text + attachment messaging; shows `Last seen` and the au pair's local time; video/phone call icons; system match-request events.
- Banner encouraging families to move to WhatsApp/iMessage.
- Chats frequently end for: *Unresponsive 48+ hours*, *Arrival date*, *Close to decision with another host family* (structured end reasons; record in `end_or_pass_reason`).
- No native message templates, follow-up reminders, notes, or interview scheduler.
- The Chat `⋮` menu was not inspected in the audit. Do not assume its actions.

Follow-up default: warn at **36 hours** since the last message awaiting reply, before the 48-hour unresponsive cutoff.

## 7.8 Dual intake modes

### Path A — Browser agent

1. User signs in (agent does not store the password).
2. Navigate via the sidebar, not by guessing hash URLs.
3. Enable accessibility per page. If **Au pairs** blanks, reload.
4. Read list cards and profiles. Expand full sections.
5. Read chat state (`Last seen`, local time, last messages) when tracking follow-ups.
6. Write results to the tracker.
7. Stay read-only unless the parent approves a specific action (message, favorite, hide, match request, end chat, gating prompt, account settings).

If the family is Matched, do not answer the "what you're looking for" prompt without asking.

### Path B — Manual intake (paste / screenshot)

For free-tier users and any agent without a signed-in browser:

1. Family copies profile text, takes screenshots section by section, or uses print-to-PDF.
2. Collect in this order, a few screenshots or pastes at a time:
   - left-column facts (including au pair ID)
   - About
   - Childcare experience
   - Why do I want to be an au pair?
   - Interview with Cultural Care (`Read full interview` expanded)
   - NeuroColor results (`Read full report` expanded)
   - References (`Read more` expanded)
3. Score when the family says **"done"**.
4. Paste chat snippets for follow-up tracking (`Last seen`, local time, last messages).
5. `Search by au pair ID` helps find a candidate again.

Record `profile_url_or_ref` as the profile URL when known, otherwise a reference such as `screenshots YYYY-MM-DD`.

## Contacting notes

- Drafts only. The parent sends.
- After a confirmed send, update `last_contacted_at` and `next_followup_due`.
- If the family moves to WhatsApp/iMessage, ask them to report replies; the agency chat may no longer be the source of truth.
