# TASK-037 Cached Startup Auto-Setup for Hooks and Antigravity MCP

Expected handoff: Docs/Handoffs/TASK-037-cached-startup-auto-setup.md

## Objective
Automatically check and ensure project hooks (`.claude/settings.local.json` and `.agents/hooks.json`) and global Antigravity MCP registration (`~/.gemini/config/mcp_config.json` when `~/.gemini` exists) on project CLI startup, backed by a fast `.agent-sync/runtime/setup_cache.json` cache so repeated runs do zero redundant work, plus explicit `agent-sync mcp --install`.

## Relevant files
- `src/agent_sync/installer.py`
- `src/agent_sync/scanner.py`
- `src/agent_sync/cli.py`
- `src/agent_sync/mcp_server.py` (read-only; consumes `agy_mcp_config_path`, `install_agy_config`, `uninstall_agy_config` from `TASK-036`)
- `tests/test_installer.py`
- `tests/test_scanner.py`

## Architectural constraints
- `Docs/Architecture.md` D11, D12, D15, D20, D28.
- Python 3.11+ stdlib only; Windows and POSIX compatible.
- Startup auto-setup must **never** break a CLI command: any failure (unwritable dir, malformed user JSON, non-importable Python) logs a concise warning to `stderr` only if actionable or silently skips without raising, and never corrupts `--json` stdout!
- Test isolation: `ensure_startup_setup` must be a no-op when `AGENT_SYNC_NO_AUTO_SETUP == "1"` or when `PYTEST_CURRENT_TEST` is set in `os.environ` (unless `AGENT_SYNC_AUTO_SETUP == "1"` is explicitly set), so existing `pytest` suites never touch the developer's real `~/.gemini/` or inject unexpected files into scanner/CLI fixtures.

## Allowed modifications
- `src/agent_sync/installer.py`
- `src/agent_sync/scanner.py`
- `src/agent_sync/cli.py`
- `tests/test_installer.py`
- `tests/test_scanner.py`
- `Docs/Handoffs/TASK-037-cached-startup-auto-setup.md`

## Prohibited modifications
- Do not modify `mcp_server.py`, `delegate.py`, `core.py`, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
1. **Scanner exclusion (`scanner.py`):** Exclude `/.agents/hooks.json` in `DEFAULT_EXCLUDE` (alongside `settings.local.json`) so auto-installed Antigravity hooks never trigger `external_change_detected`.
2. **Cached auto-setup (`installer.ensure_startup_setup(root: Path) -> dict`):**
   - Cache file: `<database_path(root).parent>/setup_cache.json` (inside `.agent-sync/runtime/`, already gitignored and excluded from scanning).
   - Cache key tracks `agent_sync.__version__`, `os.path.abspath(sys.executable)`, mtime_ns (or absence) of `.claude/settings.local.json`, `.agents/hooks.json`, and (when `~/.gemini` directory exists) `~/.gemini/config/mcp_config.json`.
   - On cache hit (all tracked files still exist with matching `mtime_ns`, Python path, and package version): returns immediately in `< 5 ms` **without** spawning `check_importable()` or rewriting any file.
   - On cache miss: checks `check_importable()` once; if importable, idempotently merges `.claude/settings.local.json` and `.agents/hooks.json` (without running an expensive full file-detection scan during routine startup if baseline already exists!), and if `(delegate._home() / ".gemini").is_dir()`, calls `mcp_server.install_agy_config()` (gracefully handling `ImportError`/`AttributeError` if `TASK-036` has not merged yet); writes `setup_cache.json` atomically.
3. **CLI wiring (`cli.py`):**
   - Call `installer.ensure_startup_setup(root)` on project-scoped startup commands (`init`, `status`, `start`, `delegate` when not `--list`, `hub` when a project root exists) without printing to `stdout` (preserving `--json` output purity).
   - Add `--install` and `--uninstall` flags to `agent-sync mcp` (for `--client agy`, default `"agy"` when `--install`/`--uninstall` is passed) calling `mcp_server.install_agy_config(long_wait=args.long_wait)` / `uninstall_agy_config()`.

## Required tests
- `python -m pytest tests/test_installer.py tests/test_scanner.py tests/test_cli.py`

## Stop conditions
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-037-cached-startup-auto-setup.md`.
