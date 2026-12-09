# TASK-040 Startup auto-setup: keep --long-wait and require a project root

Expected handoff: Docs/Handoffs/TASK-040-auto-setup-longwait-and-root.md

## Objective

Fix two Medium findings from `Docs/Handoffs/TASK-038-review-auto-setup.md`:

- M1: a startup cache miss calls `mcp_server.install_agy_config()` with the
  default `long_wait=False` (`src/agent_sync/installer.py`, the Antigravity
  branch of `_run_startup_setup`), which silently removes an
  `"env": {"AGENT_SYNC_MCP_MAX_WAIT": ...}` that the user opted into with
  `agent-sync mcp --install --long-wait`.
- M3: `start` and non-`--list` `delegate` call `_startup_setup` with
  `delegate.resolve_project(args.project)` (`src/agent_sync/cli.py` near lines
  1077 and 1083), which falls back to the current directory, so hooks and the
  setup cache get written into folders that are not AgentSync projects, even
  when the command then fails.

## Relevant files

- `src/agent_sync/installer.py` (`ensure_startup_setup`, `_run_startup_setup`)
- `src/agent_sync/cli.py` (`_startup_setup` call sites for `start`/`delegate`;
  the `hub` call site near line 937 shows the `find_root()` pattern to copy)
- `src/agent_sync/mcp_server.py` (read-only: `agy_mcp_config_path`,
  `_read_agy_config`, `install_agy_config`)
- `tests/test_installer.py` (`TestStartupSetup`, `TestStartupCliWiring`)
- `Docs/Handoffs/TASK-037-cached-startup-auto-setup.md`,
  `Docs/Handoffs/TASK-038-review-auto-setup.md`

## Architectural constraints

- `Docs/Architecture.md` D1, D12, D20, D24, D28.
- Startup auto-setup must never break a command and never print to stdout.
- The cache-hit path must stay import-free and fast (no new imports on a hit).
- Python 3.11+ stdlib only at runtime; Windows and POSIX compatible.

## Allowed modifications

- `src/agent_sync/installer.py`
- `src/agent_sync/cli.py`
- `tests/test_installer.py`
- `Docs/Handoffs/TASK-040-auto-setup-longwait-and-root.md`

## Prohibited modifications

- `src/agent_sync/mcp_server.py`, `src/agent_sync/delegate.py`,
  `src/agent_sync/core.py`, `Docs/Architecture.md`, any other test file.
- Do not commit or delegate further.

## Acceptance criteria

1. M1: on a startup miss, if the existing `agent-sync` entry in the
   Antigravity MCP config carries `AGENT_SYNC_MCP_MAX_WAIT` in `env`, startup
   calls `install_agy_config(long_wait=True)`; otherwise `long_wait=False`.
   A malformed/unreadable config still falls through to the existing warning
   path. An explicit `agent-sync mcp --install` without `--long-wait` still
   removes the wait cap (unchanged).
2. M3: `start` and non-`--list` `delegate` run startup setup only when
   `find_root()` (the same helper `hub` uses) finds an AgentSync project for
   the resolved directory; in a plain folder no `.claude/settings.local.json`,
   `.agents/hooks.json` or `setup_cache.json` is created.
3. New tests: long-wait survives a startup miss (install with long_wait=True,
   touch a tracked file, run `ensure_startup_setup`, assert env still present);
   `start`/`delegate` in an empty non-project folder leave no files behind.
4. All existing tests in the required files still pass.

## Required tests

- `python -m pytest tests/test_installer.py tests/test_cli.py tests/test_mcp.py`

## Stop conditions

- If keeping the cache-hit path import-free conflicts with criterion 1, keep
  the hit path unchanged and read the config only on a miss.
- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-040-auto-setup-longwait-and-root.md`.
