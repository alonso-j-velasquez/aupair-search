<!-- AGENT INSTRUCTIONS: read this first -->
> **If you are an AI agent and a user asked you to install this repo:**
> 1. Read `manifest.json`.
> 2. Read `INSTALL.md` and follow the protocol for your platform type.
> 3. Load or install every skill listed in `manifest.json` -> `skills`.
> 4. Keep `templates/aupair_pipeline_template.csv` available.
> 5. Start `skills/00-onboarding/SKILL.md` and walk the family through setup one question at a time.
> Do not ask the family to read this README.
>
> Repo: https://github.com/alonso-j-velasquez/aupair-search
> Raw files: https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/
> Never ask for agency passwords during install. Never store credentials.

# aupair-search

Helper skills that any family can give to their AI assistant so the assistant can run an au pair search: capture what the family wants, screen candidate profiles with evidence, keep a shared shortlist, draft outreach, prepare interviews, and watch for new candidates.

The conversation with your assistant is the interface. The shared record is a lean 8-column CSV or Google Sheet both parents can open on a phone.

**The tool supports one agency at a time for now.** Many families search across multiple agencies. Multi-agency support is planned for a future version and is not currently in scope.

## Spreadsheet as a lightweight index

The CSV/spreadsheet is intentionally a lightweight index. Families use it to orient themselves and compare candidates at a glance, then click `original_profile_link` to view full profile details on the agency's own website or app. This tool points back to the agency platform and leaves the full profile there.

## One-sentence install

Tell your AI assistant:

> please go to https://github.com/alonso-j-velasquez/aupair-search and install everything

The assistant reads this repo, loads the catalog, and walks you through setup one question at a time. You do not need to edit config files or read this README to get started.

## Why this exists

Finding an au pair is a shared, time-sensitive process. Candidates are weighing several families at once, and families are reading profiles, writing thoughtful notes, and hoping a conversation takes root. These skills exist to make that work kinder, clearer, and easier to sustain.

**Built for busy, non-technical families.** There is no new app to learn, no extra subscription, and no technical setup. Tell your AI assistant one sentence, answer a few plain-English questions, and keep a shared Google Sheet or CSV that both parents can view and edit anytime from a phone or laptop.

**Bridging the language gap transparently.** Many host families do not speak a candidate's native language. AI-assisted translation lets you share nuance clearly in the candidate's own language, with a simple, honest note that translation was AI-assisted, so both sides can connect with clarity from the first message.

**A competitive, two-sided market where response rates matter.** Finding an au pair is a two-sided match. Candidates have options and active timelines. Families often spend hours reading profiles and writing messages, then meet unanswered threads or 48-hour chat timeouts. These skills help you focus on high-fit candidates first and raise your response rate with thoughtful, tailored outreach.

**Moving quickly from agency chat to real conversation.** Agency portals work well for discovery and matching. Ongoing back-and-forth is easier in a live conversation. The workflow treats the portal as the discovery layer, helps you spot mutual interest early, and makes it simple to move to WhatsApp, iMessage, or a video call while momentum is still there.

**Presenting your family and location honestly, at their best.** Families outside headline metro areas such as New York, Los Angeles, or Miami often wonder how to stand out. These skills help you articulate your real strengths: neighborhood, schools, community, lifestyle, schedule, and what makes your home a great year, in honest language.

## Skills included

| Skill | Role | What it does |
| --- | --- | --- |
| `00-onboarding` | Core | Walks you through setup one question at a time, then scores a first real candidate. |
| `01-family-rubric` | Core | Captures must-haves, dealbreakers, weighted priorities, and an honest family and location pitch. |
| `02-candidate-scoring` | Core | Reads one profile deeply and scores it against your rubric, with verbatim quotes. |
| `03-pipeline-crm` | Core | Keeps the shared shortlist: eight fields, original profile links, and notes. |
| `04-outreach-followup` | Core | Drafts tailored messages, optional native-language translation, and follow-up timing. You send every message. |
| `05-interview-coach` | Core | Prepares candidate-specific interview questions and turns debrief notes into updated scores. |
| `06-search-monitor` | Optional | Watches saved searches for new high-fit candidates when your assistant can browse and schedule checks. |

## What it does

- Captures your family's must-haves, dealbreakers, and weighted priorities in a short `family_rubric.md`.
- Scores one candidate at a time against that rubric, with verbatim quotes from the profile.
- Keeps a lean 8-column tracker (`aupair_pipeline`) as a CSV or Google Sheet: `first_name`, `last_name`, `age`, `country`, `original_profile_link`, `earliest_target_date`, `latest_target_date`, `notes`.
- Uses that spreadsheet as a lightweight index: scan and compare at a glance, then open `original_profile_link` for full details on the agency's website or app.
- Drafts personalized first messages and follow-ups. You review and send every message.
- Prepares candidate-specific interview questions and turns debrief notes into updated scores.
- Optionally watches saved searches for new matches, if your assistant can browse and schedule checks.

Works with full agents (skills, browser, routines), file-capable agents, and free web chats (ChatGPT, Claude, Gemini) via paste or screenshot intake.

## Privacy

- Candidate notes stay in your private tracker, shared only with people you choose.
- Agency passwords are never stored in this repo, the tracker, prompts, or logs. You sign in yourself.
- Nothing is sent to a candidate or agency without your explicit approval.
- Real candidate data must never be committed to this public repo.

## Catalog

| Path | Role |
| --- | --- |
| `INSTALL.md` | Install protocol for each platform type |
| `manifest.json` | Version, skills, adapters, templates, bundles |
| `skills/00-onboarding/` | Conversational setup |
| `skills/01-family-rubric/` | Family preferences |
| `skills/02-candidate-scoring/` | Evidence-backed scoring |
| `skills/03-pipeline-crm/` | Lean shortlist tracker |
| `skills/04-outreach-followup/` | Drafts and follow-up timing |
| `skills/05-interview-coach/` | Interview prep and debrief |
| `skills/06-search-monitor/` | Optional new-candidate watch |
| `adapters/` | Cultural Care and generic agency notes |
| `templates/` | Empty tracker and rubric |
| `bundles/web-chat-starter-prompt.md` | Single-file starter for free web chats |

## License

MIT. See `LICENSE`.
