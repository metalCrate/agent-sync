# TASK-044 Handoff: agent prompts in the web hub

## What changed
- New `prompts.py`: request/answer files, hub heartbeat, hook decision, hub-side list/answer with validation.
- `hooks.py`: `PermissionRequest` handler (delegated sessions only). `installer.py`: new event, 600 s timeout.
- `hub_web.py`: `GET /api/prompts`, `POST /api/prompts/answer`, heartbeat while serving, `prompts.js/.css` assets.
- Web: "Needs you" panel (expandable card per prompt, Allow/Deny/reason/Ask in console, all question options, typed other answer, title count).
- Architecture D32 added; tests in `tests/test_prompts.py`.

## Architecture note
D29 said the hub is read-only; D32 allows exactly one write (an answer file). Please confirm this is acceptable.

## Unverified / limits
- The `PermissionRequest` output shape and the `AskUserQuestion` answer (`updatedInput.questions` + `answers`) come from Claude Code docs summaries (the SDK page was read verbatim, the hooks page only in part). Not tested against a live Claude process. Check once with `--interactive`.
- While the hook waits (up to `AGENT_SYNC_PROMPT_WAIT`, default 120 s) the console dialog is not yet shown; "Ask in console" in the hub releases it at once. Answering in the console does not cancel the hub card until the hook ends.
- Existing projects get the new hook through startup auto-setup or `hooks install`.
- Codex and agy are unchanged.
