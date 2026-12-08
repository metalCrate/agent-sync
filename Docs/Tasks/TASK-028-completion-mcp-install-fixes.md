# TASK-028 Fix Completion, MCP Docstring, and Install Hygiene (L3, L7, P0.3)

Expected handoff: Docs/Handoffs/TASK-028-completion-mcp-install-fixes.md

## Objective
Fix audit Lows `L3` and `L7` and add an editable-install / stale-package drift guard (`P0.3`).

## Relevant files
- `src/agent_sync/completion.py`
- `src/agent_sync/mcp_server.py`
- `src/agent_sync/cli.py`
- `README.md`
- `tests/test_completion.py`
- `tests/test_mcp.py`
- `tests/test_cli.py`

## Architectural constraints
- `Docs/Architecture.md` D25, D28.
- Python 3.11+ stdlib only; Windows and POSIX compatible.
- Preserve existing CLI JSON contracts and exit codes.

## Allowed modifications
- `src/agent_sync/completion.py`
- `src/agent_sync/mcp_server.py`
- `src/agent_sync/cli.py`
- `README.md`
- `tests/test_completion.py`
- `tests/test_mcp.py`
- `tests/test_cli.py`
- `Docs/Handoffs/TASK-028-completion-mcp-install-fixes.md`

## Prohibited modifications
- Do not modify `delegate.py`, `hub.py`, `hub_web.py`, `context.py`, `hooks.py`, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
1. **L3 (`mcp_server.py:47-52`):** Update `_parse_wait_limit` docstring to accurately state it validates digits and `MIN_WAIT_LIMIT..MAX_WAIT_LIMIT` (without overclaiming client-timeout pairing).
2. **L7 (`completion.py:223-238`):** Bound `report_event` (e.g., targeted SQLite query or bounded scan) so a delegation with no report does not scan unbounded history, and make `find_report` docstring accurate regarding git resolution.
3. **P0.3 (`cli.py`, `README.md`):** Add `--version` (or include version + package install path in `guide`/version output) so a stale `site-packages` install shadowing `src/` is immediately visible; document `pip install -e .` / `PYTHONPATH=src` clearly in `README.md`.

## Required tests
- `python -m pytest tests/test_completion.py tests/test_mcp.py tests/test_cli.py`

## Stop conditions
- If `completion.py` needs a new method on `AgentSync` in `core.py`, stop and note it in the handoff instead of editing `core.py`.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-028-completion-mcp-install-fixes.md`.
