# Cultural Care agency adapter (v1)

Portal: `https://hostfamily.culturalcare.com/`

Based on a live host-family portal audit on 2026-12-23, focused on search, shortlisting, and contacting, plus a later live dry-run pass on the same portal.

Use this adapter for field names, navigation, and contacting notes. Core scoring and tracker rules live in the skills.

The tracker is a lean 11-column shortlist. Full profile details stay on the Cultural Care profile linked by `original_profile_link`. Track identity by Cultural Care's unique candidate ID, because display names can change. `interview_guide_link` stays blank until an Interview Guide is created.

**Never store credentials** in the repo, CSV, prompts, or logs. The user signs in themselves, or the agent's platform vault fills the login.

---

## 7.1 Login flow

- Entry: `https://hostfamily.culturalcare.com/#/onboard`, which leads to `/login`.
- Single-step login: **Email + Password**.
- The portal is a **Flutter web canvas** app. Accessibility must be enabled ("Enable accessibility") on each page for reliable reading by automation.
- A notifications prompt may appear. Dismiss it with **"Not now"**.
- Generic **"Request failed"** sign-in errors can occur with no CAPTCHA. Reload and retry once with the saved login before reporting the exact error. Do not guess the cause.
- Never ask the family to paste a password into chat.

## 7.2 Navigation caveats

- Hash URLs stay on `#/home` for most views. Navigate via the sidebar: `Home`, `Au pairs`, `Chat`, `Support`, `Profile`, `Notifications`.
- `#/matches` fails on direct load.
- Enabling accessibility helps reliable reading and can blank a view until the page is reloaded.

## 7.3 Matched-status caveats

- The `Applications` tab is locked while the family is **Matched**. `Suggested` can be empty.
- When Matched, clicking `Au pairs` opens **"Tell us what you're looking for"** with: Apply for program renewal [locked], Just browsing, View current au pair information, Host multiple au pairs.
- Selecting an option may save a preference on the account. Always ask the family before clicking. The prompt can reappear after reload.

## 7.4 Search and filters inventory

- Tabs: `Explore`, `Suggested`, `Applications`.
- Sort: `Recommended`, `Recently active`, `Most available chats`.
- 14 filter dropdowns: arrival date, current location, age groups, age, gender, home country, language, personality traits, interests, dietary restrictions, religion, pets, driving frequency, driving experience.
- 4 checkboxes: swimming supervision, lived away from home, single parent, LGBTQIA+ family.
- Plus: `Search by au pair ID`, `Saved Searches`, `Hidden au pairs`.
- Sub-options inside each of the 14 dropdowns were not enumerated in the audit. Do not invent filter values; read them from the live UI or ask the family.

Do not apply religion, national origin, or other sensitive filters as scoring criteria. See the fairness guardrail in `skills/02-candidate-scoring/SKILL.md`.

**Explore pool composition:** report the pool so the family knows whether filters are doing the work, for example if all current results are from one country or language.

## 7.5 Shortlisting today

- Only a flat **Favorites** bookmark (accessible from the profile page, not the list cards) and **Hide this au pair**.
- No notes, custom tags, ratings, pipeline stages, side-by-side comparison, or export. The lean CSV/Sheet shortlist fills that gap.
- Never favorite or hide a candidate without explicit approval from a parent or legal guardian for that specific action.

## 7.6 Profile extraction map (`#/ap-profile-detail`)

| Profile area | Fields / sections | Maps to tracker |
| --- | --- | --- |
| Left column (structured facts) | Au pair / candidate ID, first name, last name if shown, age, home country, arrival window, profile URL | `agency_candidate_id`, `first_name`, `last_name`, `age`, `country`, `original_profile_link`, `earliest_target_date`, `latest_target_date` |
| Main: `About` | Bio text | scoring in chat; short takeaways may go in `notes` |
| Main: media | Intro video and photos | qualitative only (video not transcribed in v1 unless the agent can); stay on the agency profile |
| Main: `Childcare experience` | Essay | scoring in chat; short takeaways may go in `notes` |
| Main: `Why do I want to be an au pair?` | Essay | scoring in chat; short takeaways may go in `notes` |
| Main: `Interview with Cultural Care` | English level + `Read full interview` | scoring in chat; short takeaways may go in `notes` |
| Main: `NeuroColor results` | On-page personality summary. Full report is a PDF download. | personality-fit scoring from the on-page summary; detailed scores `Unknown` unless the family asks to download the PDF |
| Main: `References` | Reference cards: type, hours, employer, text + `Read more` | scoring in chat; short takeaways may go in `notes` |

- Always expand `Read full interview` and `Read more` on references to get the full text.
- Leave `last_name` blank if Cultural Care hides last names.
- Driving, languages, swimming, current location, and other profile facts stay on the agency profile. Use them for scoring in chat. Do not copy the full profile into the tracker.
- **Profile URL and candidate ID:** every profile URL stays `https://hostfamily.culturalcare.com/#/ap-profile-detail` with **no ID in the URL**. Link-only dedupe fails. Extract `"Au pair ID: ESP########"` (shown with a copy icon on the profile) into `agency_candidate_id`. `Search by au pair ID` can recover the same profile later. Keep `original_profile_link` as the profile URL even though it is not unique.
- **Display-name changes:** Cultural Care candidates may change display names while keeping the same underlying profile/candidate ID. Match on `agency_candidate_id`. If the ID reappears under a different name, follow the rename rule in `skills/03-pipeline-crm/SKILL.md`.
- **No direct contact info exposed:** profiles do not show phone, WhatsApp, email, or social handles, including in-country rematch candidates. The only profile contact button is `"Chat with [name]"`. There is no Message, Call, Video call, or Send match request button on the profile. Do not waste steps hunting for numbers. Report `"none shown"` and default straight to the intra-app opener offering the family's WhatsApp and email.
- **Side effect / view guard:** opening a full profile calls `matching/viewed` (marks it as viewed on the account) and can surface activity. Mention this once during onboarding. Confirm how many profiles to open. Score from list cards first. Open a full profile only as the family configured.

## Host-family profile

Read the Cultural Care host-family profile before asking preference questions.

- Summary ages can be newer than About Us narrative ages. Confirm discrepancies with the family.
- After confirming the profile summary, ask only gaps profiles rarely record: dealbreakers, driving threshold, swimming requirement, and arrival window if missing.

## Present vs. absent candidate fields

Present on typical profiles: driving years band, licensed since, daily/weekly frequency, English level, comfortable ages, preferred number of children, skilled swimmer, pets by species, start window by month, rematch status and program time left, live-in preference.

Absent on most profiles — convert these to opener or interview questions: commute-driving evidence, city vs. country mix, smoking/vaping status, numeric childcare hours, last name, latest target date beyond the start window.

## Optional agency-specific profile signals

`01-family-rubric` and `02-candidate-scoring` may use these Cultural Care signals when Cultural Care is the active agency. They are optional adapter-level inputs, not extra tracker columns.

| Signal | Where it appears | How to use |
| --- | --- | --- |
| **NeuroColor** personality profile | `NeuroColor results` on-page summary. `Read full report` is a PDF download, not inline. | Score from the on-page summary. Mark detailed scores `Unknown` unless the family asks to download the PDF. Missing report = `Unknown`. |
| **English proficiency evaluation** | `Interview with Cultural Care` English level + full interview | Language / communication scoring. Missing evaluation = `Unknown`. |
| Childcare hours | Childcare experience, references, list-card facts when shown | Numeric hours are often absent. Unverified hours = `Unknown`. Ask in the opener or interview. |
| Driving hours | Driving years band, licensed since, daily/weekly frequency | These are weak proxies. Cap driving when commute / city-vs-country evidence is missing. |
| Health confirmations | Agency screening confirmations when shown on the profile | Note as present, missing, or unverified. Do not invent a pass. |

If a signal is missing or unverified, score it `Unknown`. Never treat a missing Cultural Care signal as `0` or as a pass.

**References:** most Cultural Care references are personal/friend recommendations. Real in-home babysitting or nannying references with documented hours outweigh structured daycare or camp employer references. If a candidate's only childcare experience is structured center or camp work, flag it as a caution and probe it in `skills/05-interview-guide-builder/SKILL.md`.

## 7.7 Chat and Archive mechanics (`#/home`, `#/archived-chats`)

- Plain text + attachment messaging; shows `Last seen` and the au pair's local time; video/phone call icons; system match-request events.
- **App-first messaging:** Cultural Care chat is the first channel. Keep early outreach inside the agency app unless the family chooses an off-app handoff.
- Families report **pre-reply messaging limits and friction** in agency chat: early threads can stall before the candidate replies, and a stalled thread is easy to lose.
- Banner encouraging families to move to WhatsApp/iMessage.
- Chats frequently end for: *Unresponsive 48+ hours*, *Arrival date*, *Close to decision with another host family*. If the family wants that recorded, append it to `notes`.
- No native message templates, follow-up reminders, notes, or interview scheduler.
- The Chat `⋮` menu was not inspected in the audit. Do not assume its actions.

Follow-up default: warn at **36 hours** since the last message awaiting reply, before the **48-hour** unresponsive cutoff. Persist a reminder in `notes` when useful.

## Intra-app opener and off-app handoff

Profiles do not expose direct contact. Default the first message to the structured intra-app opener in `skills/04-outreach-followup/SKILL.md`, including the family's WhatsApp and email placeholders unless the family provides them for outreach. Drafts only; a parent or legal guardian sends.

Optional family-profile line:

> If it's easier, we can continue on WhatsApp or email at [family WhatsApp] / [family email]. Here is our family profile: [family profile PDF link].

## Lead times

- **Out-of-country candidates:** typically **6–8 weeks** for J-1 visa and travel logistics. Recommend **8–10+ weeks** of lead time.
- **In-country rematch candidates:** can arrive much sooner. Use the profile's arrival window rather than the out-of-country lead time.

## 7.8 Dual intake modes

### Path A — Browser agent

1. User signs in (agent does not store the password).
2. Navigate via the sidebar, not by guessing hash URLs.
3. Enable accessibility per page. If a view blanks, reload. Dismiss a notifications prompt with **"Not now"**.
4. Read list cards and profiles. Expand full interview and reference text. Score NeuroColor from the on-page summary unless the family asks to download the PDF.
5. Read chat state (`Last seen`, local time, last messages) when tracking follow-ups.
6. Write the 11-column shortlist row, including `agency_candidate_id` from `"Au pair ID: ESP########"`. Leave `interview_guide_link` blank until a guide is created. Do not rely on the profile URL for identity. Keep full details on the original profile.
7. Stay read-only unless a parent or legal guardian approves a specific action (message, favorite, hide, match request, end chat, gating prompt, account settings).

If the family is Matched, do not answer the "what you're looking for" prompt without asking.

### Path B — Manual intake (paste / screenshot)

For free-tier users and any agent without a signed-in browser:

1. Family copies profile text, takes screenshots section by section, or uses print-to-PDF.
2. Collect in this order, a few screenshots or pastes at a time:
   - left-column facts (including `"Au pair ID: ESP########"` and the profile link if they can copy them)
   - About
   - Childcare experience
   - Why do I want to be an au pair?
   - Interview with Cultural Care (`Read full interview` expanded)
   - NeuroColor results (on-page summary; full report PDF only if the family wants to download it)
   - References (`Read more` expanded)
3. Score when the family says **"done"**.
4. Paste chat snippets for follow-up tracking (`Last seen`, local time, last messages).
5. `Search by au pair ID` helps find a candidate again.

Record `agency_candidate_id` when the au pair ID can be grabbed, and `original_profile_link` as the profile URL when known. If neither an ID nor a URL is available, leave those fields blank and dedupe by `(first_name, last_name, country)`. Name-only matching can miss renames.

## Contacting notes

- Drafts only. A parent or legal guardian sends. Never send or change agency chat state automatically.
- App-first: start in Cultural Care chat. Profiles expose no phone, WhatsApp, email, or social handles. Default to the intra-app opener offering the family's WhatsApp and email.
- Watch for pre-reply friction, warn at 36 hours, and treat 48 hours as the unresponsive cutoff.
- After a confirmed send, append a follow-up reminder to `notes`. Preserve family-written notes already in the cell.
- Once mutual interest appears, a draft may propose WhatsApp, iMessage, or a short video call.
- If the family moves to WhatsApp/iMessage, ask them to report replies; the agency chat may no longer be the source of truth.
