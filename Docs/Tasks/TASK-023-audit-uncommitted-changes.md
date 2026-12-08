# TASK-023 Audit uncommitted changes

Expected handoff: Docs/Handoffs/TASK-023-audit-uncommitted-changes.md

## Objective
Run a full, independent code and architecture audit of all uncommitted changes in the repository (`git diff` across modified tracked files, plus newly added untracked files in `src/`, `tests/`, `Docs/`).

## Relevant files
All uncommitted modified and untracked files reported by `git status`, including:
- `Docs/Architecture.md`, `README.md`
- `src/agent_sync/cli.py`, `completion.py`, `delegate.py`, `hub.py`, `hub_web.py`, `locks.py`, `mcp_server.py`, `data/codex_skill.md`, `data/web/app.js`
- `tests/test_completion.py`, `tests/test_delegate.py`, `tests/test_hub_web.py`, `tests/test_mcp.py`, `tests/test_provider_queue.py`
- Relevant `Docs/Tasks/` and `Docs/Handoffs/` for context.

## Architectural constraints
- `Docs/Architecture.md` is authoritative.
- Python 3.11+, standard library only at runtime.
- Must work on both Windows (paths with spaces, PowerShell 5.1 BOMs, locked files, `cmd.exe` metacharacters) and POSIX.
- No outbound network or LLM calls in AgentSync; web hub is loopback-only and read-only.

## Allowed modifications
- Only `Docs/Handoffs/TASK-023-audit-uncommitted-changes.md`.

## Prohibited modifications
- No modifications to source code, tests, config, or `Docs/Architecture.md`.
- No git commits, no further delegation, no `publish` other than `agent-sync finish`.

## Acceptance criteria
- Inspect `git diff` and new files thoroughly for correctness bugs, security issues, Windows/POSIX portability issues, race conditions/locking bugs, architectural drift, and test gaps.
- Write findings to `Docs/Handoffs/TASK-023-audit-uncommitted-changes.md` ordered by severity (`Critical`, `High`, `Medium`, `Low`, or `Clean` if none) with exact file paths, line numbers/symbols, and concrete impact.
- Keep the summary concise and actionable.
- End by running `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-023-audit-uncommitted-changes.md`.
