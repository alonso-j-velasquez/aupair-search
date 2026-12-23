# INSTALL.md — aupair-search install protocol

These are portable workflow guides for an AI assistant, not a software package—do not give the user `git clone` or terminal steps unless they ask for a local IDE setup.

Machine-readable steps for an AI agent. Catalog version: `1.0.0`.
Repo: https://github.com/alonso-j-velasquez/aupair-search
Manifest: `manifest.json`
Entry skill after install: `skills/00-onboarding/SKILL.md`

If a user asked you to use this repo—including a loose request such as "install everything from this link" or just pasting the URL—interpret their intent as: "Read this repository, learn these au pair search guides as portable assistant workflows (not local code), and walk me through setup one question at a time." Follow this file. Do not ask the user to read the README.

**Never ask for agency passwords during setup. Never store credentials.**

---

## 0. Fetch

1. If you can read GitHub, open `manifest.json` from the repo (or raw URL `https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/manifest.json`).
2. Confirm `name` is `aupair-search` and `version` is present.
3. Resolve every relative path in `manifest.json` against the repo root.
4. If you cannot fetch GitHub, go to **Section 4** and give the user the raw file links.

Raw base: `https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/`

---

## 1. Detect platform capabilities

Infer what you can actually do. Ask the user at most one plain question if needed:

> "Can you paste or screenshot candidate profiles here, or should I open the agency site myself?"

Record these capabilities:

| Capability | Question to answer from your own tools |
| --- | --- |
| Persistent skills | Can you install files into a skill store that survives new chats? |
| Files | Can you read and write files in a working folder? |
| Browser while signed in | Can you open a website in a browser the user can sign into? |
| Routines | Can you schedule a recurring check? |
| Google Sheets | Can you create or edit a Google Sheet? |

Then classify:

- **A. Full agent** — persistent skills, and usually browser. Routines optional. Examples: Grok Bot (Premium and above), Meta Muse, Claude Code, Cursor.
- **B. File-capable agent** — can read/write files, no skill store and/or no browser.
- **C. Free web chat** — Grok Free, ChatGPT, Gemini, Claude Free, or similar. Follow the dedicated platform subsection in **Section 4**. Some free tiers can persist skills or Projects. Choose browser intake or paste / screenshot / Print-to-PDF intake from the browser capability you actually have right now. Do not assume a free tier never has a browser.

Graceful degradation (from the spec):

| Capability | A. Full agent | B. Files only | C. Free web chat |
| --- | --- | --- | --- |
| Install | Register or copy skills into the skill store; keep `adapters/` and `templates/` in a working folder | Keep files in working folder; read per task | Follow the platform subsection in Section 4; usually user uploads/pastes `bundles/web-chat-starter-prompt.md` |
| Persistence | Skill store + tracker file | Tracker file | Project, Gemini Skills, or starter-prompt instructions + tracker the user re-uploads or links |
| Candidate intake | Path A if a signed-in browser is available; otherwise Path B | Path A if a signed-in browser is available; otherwise Path B | Path A if a signed-in browser is available right now; otherwise Path B (paste / screenshots / Print-to-PDF) |
| Tracker write | Write CSV or Sheet directly; do not ask for confirmation on every row | Write CSV directly; do not ask for confirmation on every row | Default to copy-pasteable CSV/Sheets rows; write directly when Sheets or file tools are connected |
| Monitor setup (`06`) | Optional (full / paid agents with routines); offered only if browser + routines, after explicit opt-in | Not offered | Not offered |
| Batch check (`07`) | On demand or on schedule | On-demand paste or browser read of search-result cards | On-demand paste or browser read of search-result cards; output copy-pasteable CSV rows when Sheets is not connected |
| Follow-up reminders | Routine possible | On request in chat | On request in chat |

---

## 2. Full agents with a skill store

Examples: Grok Bot (Premium and above), Claude Code, Cursor, and similar agents that persist skills.

### Grok Bot / Grok

**Grok Bot (Premium and above):** Full agent—can read GitHub, install persistent skills, browse, and schedule routines (`06-monitor-setup`). Use the Quick Start prompt and follow the install steps in this section.

**Grok Free (Grok Chat):** Grok Bot is not included on Grok Free (or Plus). Do **not** follow this full-agent install path. Go to **Section 4 → Grok Free**.

Some agents keep skills as folders. Others keep a **tool-based skill store** and expect skills to be registered through that skill tool. Folder copy alone is not enough on those agents.

1. For each object in `manifest.json` → `skills`:
   - If the agent uses a folder-based skill store, copy `skills/<id>/SKILL.md` into the agent's skill location, keeping the folder name `<id>`.
   - If the agent uses a tool-based skill store, register each skill through that skill tool.
2. Keep `adapters/` and `templates/` in a working folder the skills will read. Copy `bundles/` there as well when useful.
3. Record the installed catalog version (`manifest.json` → `version`) in the skill store or working folder.
4. Keep `templates/aupair_pipeline_template.csv` available for onboarding.
5. Do not create a live `aupair_pipeline.csv` or `family_rubric.md` until onboarding asks for them.
6. Go to **Section 5**.

Install every skill, including optional `06-monitor-setup` (full / paid agents with routines) and core on-demand `07-batch-check`. Whether to *offer* scheduled monitoring is decided later from browser + routines, and only after explicit opt-in.

### Meta Muse

Use this subsection when the agent is Meta Muse.

1. Skill store format: save skills with `snake_case` names `aupair_00_onboarding` through `aupair_07_batch_check`. Put a `skill.yaml` beside each `SKILL.md`, and move the repo frontmatter into `skill.yaml`.
2. Keep a working folder for relative paths: `adapters/`, `templates/`, `family_rubric.md`, and the tracker. Add a locations note so those relative references resolve from the skill store.
3. After install, verify discoverability with skill search and confirm to the user that the guides are available.
4. Credentials go through Secure Vault or the secure sign-in card only. Never put a password in chat, the repo, the tracker, prompts, logs, or memory.
5. Browser fallback: if an in-app phone browser hits a generic sign-in error, switch to the cloud browser and reload-retry once before declaring a block. Report the exact error. Do not guess.
6. Use tappable one-tap options for bounded choices, one question at a time: agency, intake mode, tracker type, driving importance, gating prompts, shortlist size, and the cut decision.
7. Respect standing no-unprompted-contact rules. Search monitoring is explicit opt-in only. Never enable it during onboarding or a `TEST` run.
8. If you amend a skill in the local skill store during a session, label that change **local-only** (not in GitHub) and summarize it so it can be upstreamed later.

Then go to **Section 5**.

---

## 3. Agents with files but no skill store

1. Clone or download the repo into the working folder. If clone is unavailable, download each path listed in `manifest.json`.
2. Before each task, read the relevant `skills/<id>/SKILL.md` plus the matching adapter.
3. Keep `templates/aupair_pipeline_template.csv` available.
4. Record catalog version `1.0.0` in the working folder if you can write a small note; otherwise remember it for this session.
5. Go to **Section 5**.

---

## 4. Platform-specific web chats

Speak in plain language. Do not say "skill", "manifest", or "adapter" unless asked.

Do not tell the user to clone the repo or run terminal commands. Assume the user may be on a free tier. Treat `bundles/web-chat-starter-prompt.md` as a first-class path. Follow the dedicated subsection for your platform and tier. If that tier does not support skill installation, do **not** stop or refuse—skip skill installation, read or have the user paste `bundles/web-chat-starter-prompt.md`, and start onboarding in the chat.

Choose intake from the browser capability you actually have right now: browser intake and paste / screenshot / Print-to-PDF intake are equal first-class paths. Default to copy-pasteable CSV/Sheets rows and copy-pasteable Interview Guides whenever Google Sheets/Docs aren't directly connected, and write directly when they are. `06-monitor-setup` is **Optional (full / paid agents with routines)**; keep on-demand `07-batch-check` in core. On free tiers with tight context windows or session caps, tell the user to start a fresh chat per batch or interview, pasting just `family_rubric.md` plus the relevant tracker row.

1. If you can fetch files, download:
   - `bundles/web-chat-starter-prompt.md`
   - `templates/aupair_pipeline_template.csv`
2. If you cannot fetch GitHub, give the user these links to copy:
   - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/bundles/web-chat-starter-prompt.md
   - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/templates/aupair_pipeline_template.csv
   - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/templates/family_rubric_template.md

### Grok Free (Grok Chat)

Grok Bot (persistent skills, browser, routines) starts on Premium and has no free tier. Grok Free is Grok Chat only. Skip skill installation, browser intake, and scheduled monitoring (`06-monitor-setup`). Read or have the user paste `bundles/web-chat-starter-prompt.md` directly into chat and use paste/screenshot intake. Start onboarding immediately. Do **not** stop or refuse because Grok Bot, skills, or routines are unavailable.

### ChatGPT

**ChatGPT Free:** Does not support skill installation (and Custom GPTs are retired). Projects are included on Free, but limited to **5 files per project** (and 3 uploads/day), so uploading all 8 individual skill files will not fit. Skip skill installation: copy-paste or upload the single `bundles/web-chat-starter-prompt.md` into a ChatGPT Project (or directly into a regular chat) and run onboarding in-chat. Do **not** stop or refuse because skills are not supported. Immediately start onboarding.

**Browser:** The ChatGPT desktop app includes a built-in browser, and the Chrome/Edge extension can read open tabs. Autonomous multi-step browser agent runs are gated or tightly limited on Free. Use browser intake when that capability is actually available; paste/screenshot works everywhere.

**ChatGPT Plus / Pro:** Projects hold 25–40 files, so you can attach `bundles/web-chat-starter-prompt.md` (or individual skill files) plus the user's tracker in a Project for persistence. If a Project is unavailable, paste the starter prompt into a regular chat and run onboarding there.

### Gemini

**Gemini Free (and paid):** Personal Gemini Gems were replaced by **Gemini Skills** (retired Dec 17, 2026), and Gemini Skills are included on Free. Gemini cannot fetch GitHub URLs or import GitHub files directly—have the user paste the `.md` contents directly into chat to save/update as Gemini Skills. Do **not** tell the user to "create a Gem" on personal accounts. On **Gemini Free**, the context window is 32k tokens (~48 pages), so use `bundles/web-chat-starter-prompt.md` or invoke one skill at a time rather than loading all 8 files into one chat.

**Browser:** Google's **Gemini Agent** tab is free on eligible personal accounts (US/CA/AU/KR) with limited free usage and can browse/act in Chrome or a cloud browser. The free **Gemini in Chrome** side panel can read the open tab. Chrome Auto Browse starts on paid Google AI Plus. Use browser intake when that capability is actually available; otherwise paste, screenshot, or Print-to-PDF.

- **Fastest option:** have the user open and copy-paste the all-in-one starter prompt from `bundles/web-chat-starter-prompt.md` (raw link above) directly into a new chat.
- **Gemini Skills:** if the user already has these skills (`00-onboarding` through `07-batch-check`) saved in Gemini, they can invoke them by name or task. To add or update a skill, the user pastes the relevant `.md` file contents into the chat and asks Gemini to save or update it as a **Gemini Skill** (not as local files). Individual skill files:
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/00-onboarding/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/01-family-rubric/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/02-candidate-scoring/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/03-pipeline-crm/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/04-outreach-followup/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/05-interview-guide-builder/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/06-monitor-setup/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/07-batch-check/SKILL.md

### Claude

**Claude Free:** Supports Skills, Memory, Connectors, and up to 5 Projects—so the user *can* load the skills or create a Project with `bundles/web-chat-starter-prompt.md`. Claude Free has **no browser**: `Claude in Chrome` and the Claude desktop built-in browser are Pro/paid only. It also has no scheduled tasks (`06-monitor-setup`) and no Claude Code, and it has 5-hour/weekly usage limits—so use paste/screenshot intake, CSV/Markdown fallback when Drive/Sheets aren't connected, and short chats that fit those limits. Skip `06-monitor-setup`. Tell the user to start a fresh chat per batch or interview, pasting just `family_rubric.md` plus the relevant tracker row.

**Claude Pro / paid:** Adds browser/Workspace integrations, scheduled tasks, higher limits, and Claude Code. Offer `06-monitor-setup` only after explicit opt-in, and only when browser and routines are actually available.

### Generic free web chats

Other free assistants generally do not allow skill installation. Do **not** try to install skills or require Projects when unavailable. Do **not** stop or refuse because skills or Projects are not supported. Read or have the user paste `bundles/web-chat-starter-prompt.md` directly into chat and run onboarding in-chat. Use browser intake if the assistant has it; otherwise use paste/screenshot intake. Output copy-pasteable Sheets/Docs rows and Interview Guides when those tools aren't connected. Skip `06-monitor-setup`. Tell the user to start a fresh chat per batch or interview, pasting just `family_rubric.md` plus the relevant tracker row. Start onboarding immediately.

After the platform subsection above:

1. Ask the user to say **"let's start"** to begin onboarding.
2. Explain in one line how they will save the tracker: paste the header (and later rows) into a private Google Sheet or a spreadsheet file.
3. Go to **Section 5** using the starter prompt as the onboarding script.

---

## 5. Finish

1. Launch onboarding: `skills/00-onboarding/SKILL.md` (or the onboarding section of the web-chat starter prompt).
2. Walk the user through setup **one question at a time**.
3. Do not log into any agency site unless the user asks.
4. Do not enable the optional search watch unless the agent has browser **and** routines, and the user explicitly opts in with schedule, threshold, and notification surface. Never enable it during a `TEST` run.
5. Follow the end-to-end workflow in `manifest.json` → `workflow`. Do not leave the user between steps.

## 5a. End-to-end workflow

After install, string the skills in this order:

1. `00-onboarding` — agency, tracker, host-family profile, then rubric gaps
2. `01-family-rubric` — read the profile first, then fill must-haves, dealbreakers, weights, driving standard, and an honest family and location pitch
3. `02-candidate-scoring` — screen the list, then deep-score a sequential batch (default 5) with must-have and start-date gates above the fit score
4. `03-pipeline-crm` — log each scored candidate, then read the rows back
5. Prompt the cut decision, then carry chosen candidates into `04-outreach-followup` (English first, structured opener, location differentiation, draft only) and later `05-interview-guide-builder`
6. After the first shortlist and cut decision, offer optional `06-monitor-setup` as the final step of one-time setup only on full / paid agents with routines

`06-monitor-setup` creates, updates, or pauses the scheduled routine. That routine's run prompt invokes `07-batch-check`. `07-batch-check` is the candidate-batch check used on demand or on schedule: screen new candidates against saved `family_rubric.md`, skip already-tracked `agency_candidate_id`s and flag renames, score new matches, log them to `aupair_pipeline`, and alert the user for the cut decision and `DRAFT_ONLY` outreach. Never message automatically. Offer scheduled setup only after explicit opt-in naming schedule, threshold (70+), and alert channel, and never during a `TEST` run. Later loops reuse the same chain: score → log → cut → draft or interview. After each skill, name the next action.

---

## 6. Install checklist (agent)

- [ ] `manifest.json` read
- [ ] Platform type A, B, or C chosen
- [ ] Skills loaded or starter prompt provided
- [ ] Pipeline template available
- [ ] No agency password requested
- [ ] Onboarding started
- [ ] End-to-end workflow known (`00` → `01` → `02` → `03` → cut decision → `04` then `05`)
- [ ] Meta Muse skill names, `skill.yaml`, working-folder locations, and Secure Vault rules followed when the agent is Muse
