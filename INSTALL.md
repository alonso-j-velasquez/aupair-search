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

- **A. Full agent** — persistent skills, and usually browser. Routines optional.
- **B. File-capable agent** — can read/write files, no skill store and/or no browser.
- **C. Free web chat** — ChatGPT, Claude, Gemini, or similar; no durable local files unless the user uploads them.

Graceful degradation (from the spec):

| Capability | A. Full agent | B. Files only | C. Free web chat |
| --- | --- | --- | --- |
| Install | Register or copy skills into the skill store; keep `adapters/` and `templates/` in a working folder | Keep files in working folder; read per task | User uploads/pastes `bundles/web-chat-starter-prompt.md` |
| Persistence | Skill store + tracker file | Tracker file | Project/Gem instructions + tracker the user re-uploads or links |
| Candidate intake | Path A: browser, user signs in | Path B: paste / screenshots / print-to-PDF | Path B |
| Tracker write | Write CSV or Sheet directly; do not ask for confirmation on every row | Write CSV directly; do not ask for confirmation on every row | Print new/updated CSV rows for the user to paste; or edit Sheet if connected |
| Monitor setup (`06`) | Offered if browser + routines, after explicit opt-in | Not offered | Not offered |
| Batch check (`07`) | On demand or on schedule | On-demand paste of search-result cards | On-demand paste of search-result cards; output copy-pasteable CSV rows |
| Follow-up reminders | Routine possible | On request in chat | On request in chat |

---

## 2. Full agents with a skill store

Examples: Grok Bot, Claude Code, Cursor, and similar agents that persist skills.

Some agents keep skills as folders. Others keep a **tool-based skill store** and expect skills to be registered through that skill tool. Folder copy alone is not enough on those agents.

1. For each object in `manifest.json` → `skills`:
   - If the agent uses a folder-based skill store, copy `skills/<id>/SKILL.md` into the agent's skill location, keeping the folder name `<id>`.
   - If the agent uses a tool-based skill store, register each skill through that skill tool.
2. Keep `adapters/` and `templates/` in a working folder the skills will read. Copy `bundles/` there as well when useful.
3. Record the installed catalog version (`manifest.json` → `version`) in the skill store or working folder.
4. Keep `templates/aupair_pipeline_template.csv` available for onboarding.
5. Do not create a live `aupair_pipeline.csv` or `family_rubric.md` until onboarding asks for them.
6. Go to **Section 5**.

Install every skill, including optional `06-monitor-setup` and core `07-batch-check`. Whether to *offer* scheduled monitoring is decided later from browser + routines, and only after explicit opt-in.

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

## 4. Free web chats (ChatGPT / Gemini / Claude / other free chats)

Speak in plain language. Do not say "skill", "manifest", or "adapter" unless asked.

Do not tell the user to clone the repo or run terminal commands. If your platform or tier does not support skill installation, do **not** stop or refuse because skills, Projects, or Gems are unavailable. Skip skill installation, read or have the user paste `bundles/web-chat-starter-prompt.md`, and start onboarding in the chat.

1. If you can fetch files, download:
   - `bundles/web-chat-starter-prompt.md`
   - `templates/aupair_pipeline_template.csv`
2. If you cannot fetch GitHub, give the user these links to copy:
   - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/bundles/web-chat-starter-prompt.md
   - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/templates/aupair_pipeline_template.csv
   - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/templates/family_rubric_template.md

### ChatGPT

**ChatGPT Free:** ChatGPT Free does not allow skill installation (and Projects/custom setups may be unavailable). Do **not** try to install skills, and do **not** stop or refuse because skills or Projects are not supported. Read or have the user paste `bundles/web-chat-starter-prompt.md` directly in-chat. Keep the search in one thread, or save the starter prompt in Custom Instructions for reuse. Immediately start onboarding.

**ChatGPT Plus / paid tiers:** Projects are optional for persistence. You can create a ChatGPT Project and attach or paste `bundles/web-chat-starter-prompt.md` so instructions persist across chats. If a Project is unavailable, paste the starter prompt into a regular chat and run onboarding there.

### Gemini

**Gemini cannot fetch external GitHub URLs directly** to auto-load these guides.

- **Fastest option:** have the user open and copy-paste the all-in-one starter prompt from `bundles/web-chat-starter-prompt.md` (raw link above) directly into a new chat or Gem.
- Create a Gem and paste the starter prompt when Gems are available. If Gems are unavailable, paste the starter prompt into this chat and keep it for later chats.
- **Gemini skills:** if the user already has these skills (`00-onboarding` through `07-batch-check`) saved in Gemini, they can invoke them by name or task. To add or update a skill, the user pastes the relevant `.md` file contents into the chat and asks Gemini to save or update it as a **Gemini skill** (not as local files). Individual skill files:
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/00-onboarding/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/01-family-rubric/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/02-candidate-scoring/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/03-pipeline-crm/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/04-outreach-followup/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/05-interview-guide-builder/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/06-monitor-setup/SKILL.md
  - https://raw.githubusercontent.com/alonso-j-velasquez/aupair-search/main/skills/07-batch-check/SKILL.md

### Generic free web chats

Free web chats (Claude web and other free chats) generally do not allow skill installation. Do **not** try to install skills, and do **not** stop or refuse because skills, Projects, or Gems are unavailable. Skip skill installation. Do not require Projects or Gems if they are unavailable on that tier. Read or have the user paste `bundles/web-chat-starter-prompt.md` directly in-chat, run onboarding inside the conversation, and start onboarding immediately. Use a Project or Gem only when available on that tier.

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
6. After the first shortlist and cut decision, offer optional `06-monitor-setup` as the final step of one-time setup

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
