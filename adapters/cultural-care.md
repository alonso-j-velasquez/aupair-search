# Cultural Care agency adapter (v1)

Portal: `https://hostfamily.culturalcare.com/`

Based on a live host-family portal audit on 2026-12-23, focused on search, shortlisting, and contacting.

Use this adapter for field names, navigation, and contacting notes. Core scoring and tracker rules live in the skills.

The tracker is a lean 10-column shortlist. Full profile details stay on the Cultural Care profile linked by `original_profile_link`. Track identity by Cultural Care's unique candidate ID, because display names can change.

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
- No notes, custom tags, ratings, pipeline stages, side-by-side comparison, or export. The lean CSV/Sheet shortlist fills that gap.
- Never favorite or hide a candidate without explicit parent approval for that specific action.

## 7.6 Profile extraction map (`#/ap-profile-detail`)

| Profile area | Fields / sections | Maps to tracker |
| --- | --- | --- |
| Left column (structured facts) | Au pair / candidate ID, first name, last name if shown, age, home country, arrival window, profile URL | `agency_candidate_id`, `first_name`, `last_name`, `age`, `country`, `original_profile_link`, `earliest_target_date`, `latest_target_date` |
| Main: `About` | Bio text | scoring in chat; short takeaways may go in `notes` |
| Main: media | Intro video and photos | qualitative only (video not transcribed in v1 unless the agent can); stay on the agency profile |
| Main: `Childcare experience` | Essay | scoring in chat; short takeaways may go in `notes` |
| Main: `Why do I want to be an au pair?` | Essay | scoring in chat; short takeaways may go in `notes` |
| Main: `Interview with Cultural Care` | English level + `Read full interview` | scoring in chat; short takeaways may go in `notes` |
| Main: `NeuroColor results` | Personality chart + `Read full report` | personality-fit scoring and interview probes in chat |
| Main: `References` | Reference cards: type, hours, employer, text + `Read more` | scoring in chat; short takeaways may go in `notes` |

- Always expand `Read full interview`, `Read full report`, and `Read more` on references to get the full text.
- Leave `last_name` blank if Cultural Care hides last names.
- Driving, languages, swimming, current location, and other profile facts stay on the agency profile. Use them for scoring in chat. Do not copy the full profile into the tracker.
- **Unique candidate ID:** grab Cultural Care's unique candidate ID from the profile URL `#/ap-profile-detail/...` when the ID is in that path, or from the profile page identifier / displayed au pair ID. Store it in `agency_candidate_id`. `Search by au pair ID` can recover the same profile later.
- **Display-name changes:** Cultural Care candidates may change display names while keeping the same underlying profile/candidate ID. Match on `agency_candidate_id`. If the ID reappears under a different name, follow the rename rule in `skills/03-pipeline-crm/SKILL.md`.
- **Side effect / view guard:** opening a full profile calls `matching/viewed` (marks it as viewed on the account) and can surface activity. Mention this once during onboarding. Score from list cards first. Open a full profile only as the family configured.

## Optional agency-specific profile signals

`01-family-rubric` and `02-candidate-scoring` may use these Cultural Care signals when Cultural Care is the active agency. They are optional adapter-level inputs, not extra tracker columns.

| Signal | Where it appears | How to use |
| --- | --- | --- |
| **NeuroColor** personality profile | `NeuroColor results` + `Read full report` | Personality-fit scoring and interview probes. Missing report = `Unknown`. |
| **English proficiency evaluation** | `Interview with Cultural Care` English level + full interview | Language / communication scoring. Missing evaluation = `Unknown`. |
| Childcare hours | Childcare experience, references, list-card facts when shown | Experience scoring. Unverified hours = `Unknown`. |
| Driving hours | Driving experience / frequency on the profile or cards | Driving scoring. Unverified hours = `Unknown`. |
| Health confirmations | Agency screening confirmations when shown on the profile | Note as present, missing, or unverified. Do not invent a pass. |

If a signal is missing or unverified, score it `Unknown`. Never treat a missing Cultural Care signal as `0` or as a pass.

## 7.7 Chat and Archive mechanics (`#/home`, `#/archived-chats`)

- Plain text + attachment messaging; shows `Last seen` and the au pair's local time; video/phone call icons; system match-request events.
- **App-first messaging:** Cultural Care chat is the first channel. Keep early outreach inside the agency app unless the family chooses an off-app handoff.
- Families report **pre-reply messaging limits and friction** in agency chat: early threads can stall before the candidate replies, and a stalled thread is easy to lose.
- Banner encouraging families to move to WhatsApp/iMessage.
- Chats frequently end for: *Unresponsive 48+ hours*, *Arrival date*, *Close to decision with another host family*. If the family wants that recorded, append it to `notes`.
- No native message templates, follow-up reminders, notes, or interview scheduler.
- The Chat `⋮` menu was not inspected in the audit. Do not assume its actions.

Follow-up default: warn at **36 hours** since the last message awaiting reply, before the **48-hour** unresponsive cutoff. Persist a reminder in `notes` when useful.

## Optional off-app handoff templates

Use only if the family wants to share an off-app contact. Drafts only; the parent sends.

**First or second message slot** (optional):

> If it's easier, we can continue on WhatsApp or email at [family contact]. Here is our family profile: [family profile PDF link].

Keep the first agency-app message short. Offer the off-app contact and family profile PDF in the first or second message only when the family asks.

## Lead times

- **Out-of-country candidates:** typically **6–8 weeks** for J-1 visa and travel logistics. Recommend **8–10+ weeks** of lead time.
- **In-country rematch candidates:** can arrive much sooner. Use the profile's arrival window rather than the out-of-country lead time.

## 7.8 Dual intake modes

### Path A — Browser agent

1. User signs in (agent does not store the password).
2. Navigate via the sidebar, not by guessing hash URLs.
3. Enable accessibility per page. If **Au pairs** blanks, reload.
4. Read list cards and profiles. Expand full sections.
5. Read chat state (`Last seen`, local time, last messages) when tracking follow-ups.
6. Write the 10-column shortlist row, including `agency_candidate_id` when it can be grabbed. Keep full details on the original profile.
7. Stay read-only unless the parent approves a specific action (message, favorite, hide, match request, end chat, gating prompt, account settings).

If the family is Matched, do not answer the "what you're looking for" prompt without asking.

### Path B — Manual intake (paste / screenshot)

For free-tier users and any agent without a signed-in browser:

1. Family copies profile text, takes screenshots section by section, or uses print-to-PDF.
2. Collect in this order, a few screenshots or pastes at a time:
   - left-column facts (including the au pair ID and profile link if they can copy them)
   - About
   - Childcare experience
   - Why do I want to be an au pair?
   - Interview with Cultural Care (`Read full interview` expanded)
   - NeuroColor results (`Read full report` expanded)
   - References (`Read more` expanded)
3. Score when the family says **"done"**.
4. Paste chat snippets for follow-up tracking (`Last seen`, local time, last messages).
5. `Search by au pair ID` helps find a candidate again.

Record `agency_candidate_id` when the au pair ID can be grabbed, and `original_profile_link` as the profile URL when known. If neither an ID nor a URL is available, leave those fields blank and dedupe by `(first_name, last_name, country)`. Name-only matching can miss renames.

## Contacting notes

- Drafts only. The parent sends. Never send or change agency chat state automatically.
- App-first: start in Cultural Care chat. Watch for pre-reply friction, warn at 36 hours, and treat 48 hours as the unresponsive cutoff.
- After a confirmed send, append a follow-up reminder to `notes`. Preserve family-written notes already in the cell.
- Once mutual interest appears, a draft may propose WhatsApp, iMessage, or a short video call. Keep using the optional off-app template only when the family wants contact details in the first or second message.
- If the family moves to WhatsApp/iMessage, ask them to report replies; the agency chat may no longer be the source of truth.
