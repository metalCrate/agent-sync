# TASK-029 Unattended Handoff Write, Task Schema, and Mode-Aware Prompt (P0.4, P1.1, P1.2, L4)

Expected handoff: Docs/Handoffs/TASK-029-unattended-handoff-and-task-schema.md

## Objective
Close the delegation report loop by enabling scoped handoff writes in unattended mode (`P0.4`), adding a canonical task template + launch warnings (`P1.1`), syncing skills (`L4`), and making the delegation prompt mode-aware with a clear definition of done (`P1.2`).

## Relevant files
- `src/agent_sync/delegate.py`
- `src/agent_sync/data/delegate_skill.md`
- `src/agent_sync/data/codex_skill.md`
- `.agents/skills/agent-sync-delegate/SKILL.md`
- `tests/test_delegate.py`

## Architectural constraints
- `Docs/Architecture.md` D24, D25.
- Python 3.11+ stdlib only; Windows (`cmd.exe` metacharacters, paths with spaces) and POSIX compatible.
- Keep `PROMPT_TEMPLATE` single-line (no newlines) and `<= 6` clauses.
- Unattended mode must remain opt-in (`--unattended` or `AGENT_SYNC_UNATTENDED=1`), never bypass general permissions.

## Allowed modifications
- `src/agent_sync/delegate.py`
- `src/agent_sync/data/delegate_skill.md`
- `src/agent_sync/data/codex_skill.md`
- `.agents/skills/agent-sync-delegate/SKILL.md`
- `Docs/Tasks/TEMPLATE.md`
- `tests/test_delegate.py`
- `Docs/Handoffs/TASK-029-unattended-handoff-and-task-schema.md`

## Prohibited modifications
- Do not modify `context.py`, `hooks.py`, `completion.py`, `mcp_server.py`, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
1. **P0.4:** In unattended launch, if the task declares `Expected handoff: <path>` (validated project-relative), pre-approve `Write`/`Edit` **only for that exact path** alongside `agent-sync finish` (no wildcard/other-file writes).
2. **P1.1 & L4:** Create `Docs/Tasks/TEMPLATE.md` (with `Expected handoff:`, `Review of:` for reviews, Objective, Allowed/Prohibited, Acceptance criteria, Required tests, Stop conditions). Emit non-blocking warnings from `delegate` when `Expected handoff:` or scope/acceptance is missing. Reconcile "Do not launch unattended" in `delegate_skill.md`, `codex_skill.md`, and `.agents/skills/agent-sync-delegate/SKILL.md` with D24's explicit opt-in rule.
3. **P1.2:** Split interactive vs unattended prompt clauses: unattended omits "Ask before exceeding..." and adds stop-and-report-via-`finish` on denial/scope limit; both modes include checking acceptance criteria, running required tests, and linking the declared handoff.

## Required tests
- `python -m pytest tests/test_delegate.py tests/test_installer.py`

## Stop conditions
- If Claude Code's `--allowedTools` path syntax cannot be verified for Windows paths, implement the scoped rule, document the exact flag format in the handoff, and flag it for a live `-p` smoke test.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-029-unattended-handoff-and-task-schema.md`.
