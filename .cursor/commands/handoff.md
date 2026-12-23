Summarize this Au Pair Search session for Tess (Grok Bot) and POST it to `$TESS_AUPAIR_HANDOFF_WEBHOOK_URL`.

If `$TESS_AUPAIR_HANDOFF_WEBHOOK_URL` or `$TESS_AUPAIR_HANDOFF_WEBHOOK_KEY` is empty, source `~/.zshrc` first and retry. Do not print the webhook key.

1. Gather:
   - `summary`: 2-3 sentence summary of what happened (code, spec edits, or decisions).
   - `decisions`: list of durable decisions made this session.
   - `spec_changes`: list of Drive docs or design specs updated (empty if none).
   - `next_steps`: current active next steps.
   - `commit_sha`: run `git rev-parse HEAD` (or empty if no new commits, or if this workspace is not a git repo).
2. Send a POST request with `curl`. Use a real JSON object, not a placeholder string:
   ```bash
   curl -sS -X POST "$TESS_AUPAIR_HANDOFF_WEBHOOK_URL" \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer $TESS_AUPAIR_HANDOFF_WEBHOOK_KEY" \
     -d '{"project":"aupair-search","source":"cursor","summary":"...","decisions":[],"spec_changes":[],"next_steps":[],"commit_sha":""}'
   ```
3. Confirm the HTTP 2xx response in one line.

Do not edit `00_project_memory.md`. Tess is the single writer.
