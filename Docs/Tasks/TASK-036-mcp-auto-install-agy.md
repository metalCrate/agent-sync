# TASK-036 Atomic Antigravity MCP Config Installer

Expected handoff: Docs/Handoffs/TASK-036-mcp-auto-install-agy.md

## Objective
Add atomic merge/install and uninstall helpers in `mcp_server.py` for Antigravity's global `~/.gemini/config/mcp_config.json` so AgentSync can register its stdio MCP server automatically without manual copy-paste.

## Relevant files
- `src/agent_sync/mcp_server.py`
- `src/agent_sync/installer.py` (reference for BOM-tolerant atomic JSON merge pattern)
- `tests/test_mcp.py`

## Architectural constraints
- `Docs/Architecture.md` D12 (`utf-8-sig` read, UTF-8 write), D24 (never write secret key values into config files), D28.
- Python 3.11+ stdlib only; Windows and POSIX compatible.
- Exact public function signatures in `src/agent_sync/mcp_server.py` (consumed by `TASK-037`):
  - `agy_mcp_config_path() -> Path` returning `Path.home() / ".gemini" / "config" / "mcp_config.json"` (honoring `USERPROFILE`/`HOME` via `delegate._home()`).
  - `install_agy_config(*, long_wait: bool = False) -> tuple[Path, bool]` returning `(path, changed)`.
  - `uninstall_agy_config() -> tuple[Path, bool]` returning `(path, changed)`.

## Allowed modifications
- `src/agent_sync/mcp_server.py`
- `tests/test_mcp.py`
- `Docs/Handoffs/TASK-036-mcp-auto-install-agy.md`

## Prohibited modifications
- Do not modify `cli.py`, `installer.py`, `delegate.py`, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
1. `install_agy_config(long_wait=...)` reads `~/.gemini/config/mcp_config.json` (`utf-8-sig`), treating a missing file **or a 0-byte / whitespace-only file** as `{}`.
2. If the file contains non-empty invalid JSON, or `"mcpServers"` is present and not a `dict`, raise `DelegationError` and leave the file untouched.
3. Merges `"agent-sync"` under `"mcpServers"` (`{"command": os.path.abspath(sys.executable), "args": ["-P", "-m", "agent_sync", "mcp"]}`, plus `"env": {"AGENT_SYNC_MCP_MAX_WAIT": "3540"}` when `long_wait=True`), preserving all other `mcpServers` entries and top-level keys. Never writes any API key value.
4. Repeating `install_agy_config` when already up-to-date returns `(path, False)` without rewriting the file (mtime preserved).
5. `uninstall_agy_config()` removes only `"agent-sync"` from `"mcpServers"`, preserving other servers and keys, and returns `(path, changed)`.

## Required tests
- `python -m pytest tests/test_mcp.py`

## Stop conditions
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-036-mcp-auto-install-agy.md`.
