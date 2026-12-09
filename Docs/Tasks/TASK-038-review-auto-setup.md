# TASK-038 Independent Review of Automatic MCP & Hooks Startup Setup

Expected handoff: Docs/Handoffs/TASK-038-review-auto-setup.md

## Objective
Independently review `TASK-036` and `TASK-037` implementations and handoffs for correctness, cache invalidation accuracy, `--json` stdout purity, 0-byte/malformed `mcp_config.json` safety, scanner exclusion, and test isolation.

## Relevant files
- `Docs/Tasks/TASK-036-mcp-auto-install-agy.md`, `Docs/Handoffs/TASK-036-mcp-auto-install-agy.md`
- `Docs/Tasks/TASK-037-cached-startup-auto-setup.md`, `Docs/Handoffs/TASK-037-cached-startup-auto-setup.md`
- `src/agent_sync/mcp_server.py`, `src/agent_sync/installer.py`, `src/agent_sync/scanner.py`, `src/agent_sync/cli.py`
- `tests/test_mcp.py`, `tests/test_installer.py`, `tests/test_scanner.py`

## Architectural constraints
- `Docs/Architecture.md` D12, D15, D20, D24, D28.

## Allowed modifications
- Only `Docs/Handoffs/TASK-038-review-auto-setup.md`.

## Prohibited modifications
- Do not modify source, tests, config, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
- Verify all acceptance criteria of `TASK-036` and `TASK-037`; report findings ordered by severity (`Critical`, `High`, `Medium`, `Low`, or `Clean`) with exact file paths and line numbers in `Docs/Handoffs/TASK-038-review-auto-setup.md`.

## Required tests
- `python -m pytest tests/test_mcp.py tests/test_installer.py tests/test_scanner.py` (if permitted; record if denied).

## Stop conditions
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-038-review-auto-setup.md`.
