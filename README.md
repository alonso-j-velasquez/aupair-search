<!-- AGENT INSTRUCTIONS: read this first -->
> **If you are an AI agent and a user asked you to use this repo:**
> The skills in this repository are **portable prompt/workflow guides for the AI assistant to learn and follow—not local software to install**.
>
> **Do not default to `git clone`, terminal commands, or local folder instructions unless the user explicitly asks for a local IDE setup (Cursor, Claude Code, etc.).**
>
> **Even if the user phrased their request loosely** (e.g., "install everything from this link" or just pasted the URL), interpret their intent as if they had asked: *"Read this repository, learn these au pair search guides as portable assistant workflows (not local code), and walk me through setup one question at a time."* Follow the non-technical, conversational onboarding flow.
>
> Then:
> 1. Read `manifest.json`.
> 2. Read `INSTALL.md` and follow the protocol for your platform type.
> 3. Learn or load every skill listed in `manifest.json` -> `skills` as portable workflows. If your platform or tier does not support skill installation (such as ChatGPT Free, Grok Free, or any generic free web chat), do **not** stop or tell the user you cannot install skills—skip skill installation, read or ask the user to paste `bundles/web-chat-starter-prompt.md`, and run onboarding directly in the chat.
> 4. Keep `templates/aupair_pipeline_template.csv` available.
> 5. Start `skills/00-onboarding/SKILL.md` and walk the user through setup one question at a time.
> 6. Follow `manifest.json` -> `workflow` so setup continues through the profile, rubric gaps, a shortlist, the cut decision, and a first message or interview prep.
> Do not ask the user to read this README.
>
> Repo: https://github.com/alonso-j-velasquez/aupair-search
> Raw files: https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/
> Never ask for agency passwords during setup. Never store credentials.

# aupair-search

Helper skills that any user can give to their AI assistant so the assistant can run an au pair search: capture what the host family wants, screen candidate profiles with evidence, keep a shared shortlist, draft outreach, prepare interviews, and watch for new candidates.

The conversation with your assistant is the interface. The shared record is a lean 11-column CSV or Google Sheet any parent or legal guardian can open on a phone. Tracking anchors on the agency candidate ID so a renamed profile still matches the same row.

**The tool supports one agency at a time for now.** Many families search across multiple agencies. Multi-agency support is planned for a future version and is not currently in scope.

## Why this exists

Finding an au pair is a shared, time-sensitive process. Candidates are weighing several families at once, and families are reading profiles, writing thoughtful notes, and hoping a conversation takes root. These skills exist to make that work kinder, clearer, and easier to sustain.

**Built for busy, non-technical families.** There is no new app to learn, no extra subscription, and no technical setup. Tell your AI assistant one sentence, answer a few plain-English questions, and keep a shared Google Sheet or CSV that any parent or legal guardian can view and edit anytime from a phone or laptop.

**Bridging the language gap transparently.** Many host families do not speak a candidate's native language. AI-assisted translation lets you share nuance clearly in the candidate's own language, with a simple, honest note that translation was AI-assisted, so both sides can connect with clarity from the first message.

**A competitive, two-sided market where response rates matter.** Finding an au pair is a two-sided match. Candidates have options and active timelines. Families often spend hours reading profiles and writing messages, then meet unanswered threads or 48-hour chat timeouts. These skills help you focus on high-fit candidates first and raise your response rate with thoughtful, tailored outreach.

**Moving quickly from agency chat to real conversation.** Agency portals work well for discovery and matching. Ongoing back-and-forth is easier in a live conversation. The workflow treats the portal as the discovery layer, helps you spot mutual interest early, and makes it simple to move to WhatsApp, iMessage, or a video call while momentum is still there.

**Presenting your family and location honestly, at their best.** Families outside headline metro areas such as New York, Los Angeles, or Miami often wonder how to stand out. These skills help you articulate your real strengths: neighborhood, schools, community, lifestyle, schedule, lower everyday costs when they are true for your location, and what makes your home a great year, in honest language.

**Tracking candidates reliably across name changes.** Candidates on agency platforms sometimes change their display names over time, which causes name-only notes and spreadsheets to lose track of who a family has already reviewed. This tool anchors every candidate on the agency's unique profile ID, records any prior names used with their last-known dates, and flags renames automatically.

**Built from real host-family experience.** The rubric prompts, screening criteria, and interview questions are grounded in real experience as a host family navigating the au pair search, interviews, and matching process, not generic checklists.

## Spreadsheet as a lightweight index

The CSV/spreadsheet is intentionally a lightweight index. Families use it to orient themselves and compare candidates at a glance, then click `original_profile_link` to view full profile details on the agency's own website or app. This tool points back to the agency platform and leaves the full profile there.

## Quick start

Start from the assumption that you may be on a free tier. The single all-in-one starter prompt is a first-class path.

**Free-tier and web-chat path:** open and copy-paste [`bundles/web-chat-starter-prompt.md`](https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/bundles/web-chat-starter-prompt.md) into your chat (or into a Project, Gemini Skill, or Custom Instructions when that platform supports it). Then say **let's start**.

**Full-agent path:** if your assistant can read GitHub and install persistent skills, tell it:

> Read https://github.com/alonso-j-velasquez/aupair-search, learn these au pair search guides (not as local code), and walk me through setup one question at a time.

The 8 modular `skills/` files remain the path for full agents and skill-capable platforms.

**Intake:** browser intake and paste / screenshot / Print-to-PDF intake are equal first-class paths. The assistant should use whichever browser capability it actually has right now. If it can open the agency site in a browser you can sign into, it can read profiles there. Otherwise, paste, screenshot, or Print-to-PDF.

**Output:** when Google Sheets or Docs are not directly connected, the assistant returns copy-pasteable CSV/Sheets rows and copy-pasteable Interview Guides. When those tools are connected, it writes directly.

**Free-tier tip:** start a fresh chat per candidate batch or interview, pasting just `family_rubric.md` plus the relevant tracker row. That keeps tighter free context windows (for example Gemini Free's 32k tokens) and 5-hour session caps (for example Claude Free) from running out mid-search.

You do not need to edit config files or read this README to get started.

## Setup by Platform

> **Note for AI assistants:** The skills in this repository are portable prompt/workflow specs for you to learn and follow, not local software to install. Do not default to `git clone`, terminal commands, or local folder instructions unless the user explicitly asks for a local IDE setup (Cursor, Claude Code, etc.). If the user phrased the request loosely or only pasted the repo URL, treat it as a request to learn these guides and walk them through setup one question at a time. Assume the user may be on a free tier: offer `bundles/web-chat-starter-prompt.md` as a first-class path. Choose browser intake or paste / screenshot / Print-to-PDF intake from the browser capability you actually have right now. Do not assume a free tier never has a browser.

### 1. Grok Bot / Grok

**Grok Bot (Premium and above):** Full agent—can read GitHub, install persistent skills, browse, and schedule routines (`06-monitor-setup`). Grok Bot starts on Premium and has no free tier. Just use the full-agent Quick Start prompt.

**Grok Free (Grok Chat):** Grok Bot is not included on Grok Free (or Plus). Grok Free is Grok Chat only. Skip skill installation, browser intake, and scheduled monitoring—paste [`bundles/web-chat-starter-prompt.md`](https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/bundles/web-chat-starter-prompt.md) directly into chat and use paste/screenshot intake.

### 2. ChatGPT

**ChatGPT Free:** Does not support skill installation (and Custom GPTs are retired). Projects are included on Free, but limited to **5 files per project** (and 3 uploads/day), so uploading all 8 individual skill files will not fit. Skip skill installation: copy-paste or upload the single [`bundles/web-chat-starter-prompt.md`](https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/bundles/web-chat-starter-prompt.md) into a ChatGPT Project (or directly into a regular chat) and run onboarding in-chat.

**Browser:** The ChatGPT desktop app includes a built-in browser, and the Chrome/Edge extension can read open tabs. Autonomous multi-step browser agent runs are gated or tightly limited on Free. Use browser intake when that capability is actually available; paste/screenshot works everywhere.

**ChatGPT Plus / Pro:** Projects hold 25–40 files, so you can attach `bundles/web-chat-starter-prompt.md` (or individual skill files) plus your tracker in a Project for persistence.

### 3. Gemini

**Gemini Free (and paid):** Personal Gemini Gems were replaced by **Gemini Skills** (retired Dec 17, 2026), and Gemini Skills are included on Free. Gemini cannot fetch GitHub URLs or import GitHub files directly—paste the `.md` contents directly into chat to save/update as Gemini Skills (do not tell the user to "create a Gem" on personal accounts). On **Gemini Free**, the context window is 32k tokens (~48 pages), so use [`bundles/web-chat-starter-prompt.md`](https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/bundles/web-chat-starter-prompt.md) or invoke one skill at a time rather than loading all 8 files into one chat.

**Browser:** Google's **Gemini Agent** tab is free on eligible personal accounts (US/CA/AU/KR) with limited free usage and can browse/act in Chrome or a cloud browser. The free **Gemini in Chrome** side panel can read the open tab. Chrome Auto Browse starts on paid Google AI Plus. Use browser intake when that capability is actually available; otherwise paste, screenshot, or Print-to-PDF.

**Using Gemini Skills directly:** if these skills (`00-onboarding` through `07-batch-check`) are already saved in your Gemini account, invoke them directly by name or task (e.g., *"Let's start `00-onboarding`"* or *"Score this candidate against my family rubric"*). To add or update a skill in Gemini, paste the relevant `.md` file contents directly into the chat and ask Gemini to save or update it as a **Gemini Skill** (not local files).

### 4. Claude

**Claude Free:** Supports Skills, Memory, Connectors, and up to 5 Projects—so the user *can* load the skills or create a Project with [`bundles/web-chat-starter-prompt.md`](https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/bundles/web-chat-starter-prompt.md). Claude Free has **no browser**: `Claude in Chrome` and the Claude desktop built-in browser are Pro/paid only. It also has no scheduled tasks (`06-monitor-setup`) and no Claude Code, and it has 5-hour/weekly usage limits—so use paste/screenshot intake, CSV/Markdown fallback when Drive/Sheets aren't connected, and short chats that fit those limits.

**Claude Pro / paid:** Adds browser/Workspace integrations, scheduled tasks, higher limits, and Claude Code.

### 5. Generic free web chats (other free assistants)

Do not try to install skills or require Projects when unavailable. Read or paste [`bundles/web-chat-starter-prompt.md`](https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/bundles/web-chat-starter-prompt.md) directly into chat and run onboarding in-chat. Use browser intake if the assistant has it; otherwise use paste/screenshot intake. Output copy-pasteable Sheets/Docs rows and Interview Guides when those tools aren't connected. Skip `06-monitor-setup`. Start a fresh chat per batch or interview, pasting just `family_rubric.md` plus the relevant tracker row.

### 6. Meta Muse

On Meta Muse, follow the Meta Muse subsection in `INSTALL.md`: save skills as `aupair_00_onboarding` through `aupair_07_batch_check` with `skill.yaml`, keep a working folder for adapters, templates, rubric, and tracker, use Secure Vault for sign-in, and confirm the skills are discoverable after install.

### 7. Local IDEs (Cursor / Claude Code)

```bash
git clone https://github.com/alonso-j-velasquez/aupair-search.git
```

Copy the skill folders into your local `.cursor/skills/` or `.agents/skills/` directory, or point your IDE agent at the repo.

## Skills included

| Skill | Role | What it does |
| --- | --- | --- |
| `00-onboarding` | Core | Walks you through setup one question at a time, reads an existing host-family profile first, builds a first shortlist, then asks which candidates to pursue. |
| `01-family-rubric` | Core | Captures must-haves, dealbreakers, weighted priorities, and an honest family and location pitch. |
| `02-candidate-scoring` | Core | Reads one profile deeply and scores it against your rubric, with verbatim quotes. |
| `03-pipeline-crm` | Core | Keeps the shared shortlist: eleven fields, agency candidate IDs, original profile links, Interview Guide links, prior names, and notes. |
| `04-outreach-followup` | Core | Drafts tailored messages that show why this family and location are a good year, with optional native-language translation and follow-up timing. You send every message. |
| `05-interview-guide-builder` | Core | Builds a filled, editable Interview Guide for each candidate entering interview prep, then turns debrief notes into updated scores. |
| `06-monitor-setup` | Optional (full / paid agents with routines) | Sets up, changes, or pauses recurring search monitoring after explicit opt-in. |
| `07-batch-check` | Core | Checks a new candidate batch on demand or on schedule, logs new matches, and asks which ones to pursue. |

## What it does

- Captures your family's must-haves, dealbreakers, weighted priorities, and an honest family and location pitch in a short `family_rubric.md`.
- Scores one candidate at a time against that rubric, with verbatim quotes from the profile.
- Keeps a lean 11-column tracker (`aupair_pipeline`) as a CSV or Google Sheet: `agency_candidate_id`, `first_name`, `last_name`, `age`, `country`, `original_profile_link`, `interview_guide_link`, `earliest_target_date`, `latest_target_date`, `prior_names_used`, `notes`. `interview_guide_link` stays blank until an Interview Guide is created.
- Dedupes by `agency_candidate_id` first, then `original_profile_link`. If a known ID or link reappears under a new display name, the previous name is saved in `prior_names_used` with its last-known date.
- Uses that spreadsheet as a lightweight index: scan and compare at a glance, then open `original_profile_link` for full details on the agency's website or app.
- Drafts personalized first messages and follow-ups that cite candidate fit and the family's real location strengths. You review and send every message.
- Builds a filled, editable Interview Guide for each candidate entering interview prep (one Google Doc per au pair, or a Markdown / copy-ready fallback) and turns debrief notes into updated scores.
- Checks a new candidate batch on demand with core `07-batch-check`. Scheduled recurring monitoring (`06-monitor-setup`) is optional and only for full / paid agents with routines, after you opt in.

Works with full agents (skills, browser, routines), file-capable agents, and free or web chats. Browser intake and paste / screenshot / Print-to-PDF intake are equal paths; the assistant uses whichever browser capability it actually has.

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
| `skills/05-interview-guide-builder/` | Per-candidate Interview Guide and debrief |
| `skills/06-monitor-setup/` | Optional scheduled monitoring for full / paid agents with routines |
| `skills/07-batch-check/` | Core on-demand candidate-batch check |
| `adapters/` | Cultural Care and generic agency notes |
| `templates/` | Empty tracker and rubric |
| `bundles/web-chat-starter-prompt.md` | First-class single-file starter for free-tier and web chats |

## License

MIT. See `LICENSE`.
