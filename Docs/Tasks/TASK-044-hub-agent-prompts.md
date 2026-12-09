# TASK-044 Answer delegated agents' prompts from the web hub

Expected handoff: Docs/Handoffs/TASK-044-hub-agent-prompts.md

## Objective

With several `--interactive` delegated Claude agents running, the user has to
visit each console window to see a permission prompt or a question. Surface
them in the web hub instead: a "Needs you" panel with a card per pending
prompt (full tool input, expandable), Allow / Deny (with an optional reason)
and "Ask in console", and for `AskUserQuestion` every question with all its
options (single or multi select, plus a typed "other" answer). Claude CLI
routes only; codex and agy are out of scope.

## Design (D32)

A `PermissionRequest` hook (installed with the other hooks, timeout 600 s)
of a delegated session (AGENT_SYNC_DELEGATION set) writes a request file
under `<project>/.agent-sync/runtime/prompts/`, polls for an answer file
and prints the `hookSpecificOutput.decision` (allow / deny / allow with
`updatedInput.answers` for questions). With no hub serving (heartbeat file
`~/.agent-sync/hub-alive`), a timeout (`AGENT_SYNC_PROMPT_WAIT`, default
120 s), an error or a "console" answer it prints nothing and Claude Code's
normal console prompt appears. The hub gains `GET /api/prompts` and
`POST /api/prompts/answer` (token, same-origin Origin, JSON content type);
it writes one small answer file and never touches the project database.

## Allowed modifications

- `src/agent_sync/prompts.py` (new), `hooks.py` (handler only),
  `installer.py` (event and timeout only), `hub_web.py`
- `src/agent_sync/data/web/prompts.js`, `prompts.css`, `index.html`
- `tests/test_prompts.py`, `Docs/Architecture.md` (D32 only)
- `Docs/Handoffs/TASK-044-hub-agent-prompts.md`

## Acceptance criteria

1. Delegated agents' prompts appear in the hub and can be allowed, denied or
   deferred to the console; questions show all options and return answers.
2. Without a hub, outside delegations, or on any failure the behaviour is
   unchanged (D20).
3. POST requires token, same-origin Origin and JSON; only pending requests
   of served projects can be answered; other methods stay 405.
4. Tests pass: `python -m pytest tests/ -q`.
