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

The conversation with your assistant is the interface. The shared record is a CSV or Google Sheet both parents can open on a phone.

## One-sentence install

Tell your AI assistant:

> please go to https://github.com/alonso-j-velasquez/aupair-search and install everything

The assistant reads this repo, loads the catalog, and walks you through setup one question at a time. You do not need to edit config files or read this README to get started.

## What it does

- Captures your family's must-haves, dealbreakers, and weighted priorities in a short `family_rubric.md`.
- Scores one candidate at a time against that rubric, with verbatim quotes from the profile.
- Keeps a 34-column tracker (`aupair_pipeline`) as a CSV or Google Sheet.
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
| `skills/03-pipeline-crm/` | Tracker, stages, comparisons |
| `skills/04-outreach-followup/` | Drafts and follow-up timing |
| `skills/05-interview-coach/` | Interview prep and debrief |
| `skills/06-search-monitor/` | Optional new-candidate watch |
| `adapters/` | Cultural Care and generic agency notes |
| `templates/` | Empty tracker and rubric |
| `bundles/web-chat-starter-prompt.md` | Single-file starter for free web chats |

## License

MIT. See `LICENSE`.
