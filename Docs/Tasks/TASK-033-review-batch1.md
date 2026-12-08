# TASK-033 Review Batch 1 Additions (TASK-027, TASK-028, TASK-029)

Expected handoff: Docs/Handoffs/TASK-033-review-batch1.md

## Objective
Perform an independent code and architecture review of the Batch 1 additions and handoffs (`TASK-027`, `TASK-028`, `TASK-029`) against their task specifications and `Docs/Architecture.md`.

## Relevant files
- `Docs/Tasks/TASK-027-hub-audit-fixes.md` and `Docs/Handoffs/TASK-027-hub-audit-fixes.md`
- `Docs/Tasks/TASK-028-completion-mcp-install-fixes.md` and `Docs/Handoffs/TASK-028-completion-mcp-install-fixes.md`
- `Docs/Tasks/TASK-029-unattended-handoff-and-task-schema.md` and `Docs/Handoffs/TASK-029-unattended-handoff-and-task-schema.md`
- `src/agent_sync/hub_web.py`, `src/agent_sync/data/web/app.js`, `src/agent_sync/hub.py`
- `src/agent_sync/completion.py`, `src/agent_sync/mcp_server.py`, `src/agent_sync/cli.py`, `README.md`
- `src/agent_sync/delegate.py`, `src/agent_sync/data/delegate_skill.md`, `src/agent_sync/data/codex_skill.md`, `Docs/Tasks/TEMPLATE.md`
- `tests/test_hub_web.py`, `tests/test_hub.py`, `tests/test_completion.py`, `tests/test_mcp.py`, `tests/test_cli.py`, `tests/test_delegate.py`

## Architectural constraints
- `Docs/Architecture.md` is authoritative (D24–D29).
- Python 3.11+ stdlib only; Windows and POSIX compatible; read-only web hub.

## Allowed modifications
- Only `Docs/Handoffs/TASK-033-review-batch1.md`.

## Prohibited modifications
- Do not modify source, tests, config, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
- Verify each task's acceptance criteria and check for correctness bugs, security/path-traversal gaps, Windows `.cmd` quoting risks, edge-case regressions, and test gaps.
- Report findings ordered by severity (`Critical`, `High`, `Medium`, `Low`, or `Clean`) with exact file paths, symbol names, and line numbers in `Docs/Handoffs/TASK-033-review-batch1.md`.

## Required tests
- Static inspection (plus `python -m pytest tests/test_hub_web.py tests/test_completion.py tests/test_delegate.py` if permitted; record if denied).

## Stop conditions
- If `Write`/`Edit` to the handoff is denied, stop and report the full review in your final response.
- End by running `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-033-review-batch1.md`.
