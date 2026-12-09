# TASK-037 Handoff — Cached Startup Auto-Setup for Hooks and Antigravity MCP

## Status: COMPLETE — implemented and tested

All three acceptance criteria are met and verified by execution. TASK-036's
helpers (`agy_mcp_config_path`, `install_agy_config`, `uninstall_agy_config`)
were already merged in `mcp_server.py` and are consumed as specified; the
graceful-degradation path for an unmerged TASK-036 is implemented and tested
anyway. No prohibited file was modified (`mcp_server.py`, `delegate.py`,
`core.py`, `Docs/Architecture.md` untouched); nothing was committed or
delegated. The other dirty files in `git status` were already modified by
earlier tasks and were left as found.

## Acceptance criteria — actual results

### 1. Scanner exclusion — MET

`DEFAULT_EXCLUDE` now contains `"/.agents/hooks.json"` alongside
`"settings.local.json"`. The scanner's pattern contract previously accepted
exactly three forms (TASK-002) and rejected any `'/'`-pattern without a
trailing slash, so `_compile_exclude` gained a **fourth form: a root-anchored
file path** (`/a/b.json`, kind `anchored_file`, exact case-insensitive
full-path match). All previous rejections are preserved: `"a/b"` (not
anchored) still raises `ValueError`, as do empty/`.`/`..` segments in the new
form. A bare `"hooks.json"` file-name pattern was deliberately NOT used: it
would hide every `hooks.json` at any depth, including user-owned ones.

- Tests: `test_default_exclude_contains_anchored_agy_hooks`,
  `test_agy_hooks_excluded_in_both_modes` (git + walk; a nested
  `sub/.agents/hooks.json` stays visible),
  `test_auto_installed_hooks_do_not_surface_as_changes` (creating the hooks
  file after a baseline yields an empty `ChangeSet`, so no
  `external_change_detected`), `test_anchored_file_pattern_is_case_insensitive_and_exact`,
  `test_anchored_file_single_segment_matches_root_only`,
  `test_anchored_file_invalid_forms_raise` (9 forms),
  `test_is_excluded_anchored_agy_hooks` (public API, backslashes, empty path).
- The changed `config_key` rebaselines existing projects silently
  (`detection.py` returns `"rebaselined"`, no event) — verified by reading
  `detection.py`, not modified.

### 2. Cached auto-setup (`installer.ensure_startup_setup(root) -> dict`) — MET

- **Cache file:** `<database_path(root).parent>/setup_cache.json` inside
  `.agent-sync/runtime/` (gitignored, scan-excluded). Verified for a plain
  project, an `AGENT_SYNC_DB` override (cache beside the override) and a
  linked git worktree (cache beside the shared main-worktree database, D2).
- **Cache key:** format version, `agent_sync.__version__`,
  `os.path.abspath(sys.executable)`, and `mtime_ns` (or `None` for absence) of
  `.claude/settings.local.json`, `.agents/hooks.json`, and — only while
  `~/.gemini` is a directory — `~/.gemini/config/mcp_config.json`.
- **Cache hit:** measured **0.63 ms median / 0.80 ms p90** over 50 consecutive
  hits on this Windows machine (one 5.1 ms GC-jitter outlier; the test warms
  the call once and asserts < 5 ms). A hit spawns no `check_importable()`
  (test monkeypatches it to raise), rewrites nothing (all mtimes asserted
  unchanged), and — verified in a fresh subprocess — does not import
  `delegate` or `mcp_server` at all. Two tricks keep it fast:
  - `_setup_cache_path` mirrors `paths.database_path`/D2 without a git
    subprocess in the common case: `AGENT_SYNC_DB` override → beside it; a
    `.git` *directory* at/above root always maps back to the root itself;
    only a `.git` *file* (linked worktree/submodule) falls back to the real
    `database_path()` git query. A worktree test asserts the fast path and
    `database_path()` agree.
  - The home/config paths mirror `delegate._home()` and
    `mcp_server.agy_mcp_config_path()` inline so the hit path stays
    import-free.
- **Cache miss:** `check_importable()` once; if importable, idempotent merge
  of both hook configs via the existing `_merge`/`_merge_agy` + atomic write
  (BOM-tolerant, foreign entries preserved, changed Python path replaces old
  entries). **No detection scan runs at all** — stronger than the required
  "not when a baseline already exists"; a test asserts `baselines` stays
  empty. When `~/.gemini` is a directory, `mcp_server.install_agy_config()`
  is called; `ImportError`/`AttributeError` (TASK-036 unmerged) degrade
  silently and leave the cache unwritten so a later startup retries (both
  simulated in tests). The cache is written atomically **only after
  everything applicable succeeded**, so failures retry instead of being
  cached as done.
- **Never breaks a command:** the whole function is wrapped; failures
  (`AgentSyncError`, `OSError`, malformed user JSON, unwritable dirs, bad
  roots) produce one concise `stderr` line via `_setup_warn` when actionable,
  or a silent skip; nothing is ever printed to stdout and nothing raises.
  Return shape: `{"status": disabled|cache_hit|setup|skipped|failed, "cache",
  "changed", "warnings"}`.
- **Test isolation:** no-op when `AGENT_SYNC_NO_AUTO_SETUP == "1"` or
  `PYTEST_CURRENT_TEST` is present, unless `AGENT_SYNC_AUTO_SETUP == "1"`
  overrides both. All new tests use a fake home with spaces; the real
  `~/.gemini` is never touched (verified: existing CLI-subprocess suites
  inherit `PYTEST_CURRENT_TEST` and stay inert).

### 3. CLI wiring — MET

- `_startup_setup(root)` (lazy import, stdout-silent) is called on:
  `init` (after a successful init, with `sync.root`), `status`
  (`sync.root`), `start` and non-`--list` `delegate`
  (`delegate.resolve_project(args.project)` — the same project resolution
  the commands themselves use), and `hub` only when `find_root()` succeeds
  around cwd (never for `hub projects …`, which is user-level). `delegate
  --list` never triggers setup (tested).
- `--json` purity: `status --json` and `hub --json` subprocess tests parse
  stdout as one JSON document with auto-setup enabled and assert empty
  stderr on the success path; warning tests assert `capsys` stdout is empty.
- `agent-sync mcp --install / --uninstall`: default `--client agy` when
  either flag is passed; `--install` calls
  `install_agy_config(long_wait=args.long_wait)`, `--uninstall` calls
  `uninstall_agy_config()`. Works outside any project (like `mcp --config`).
  Usage guards: `--install`+`--uninstall`, `--config`+either, `--client
  codex`+either, `--long-wait` without `--config`/`--install` all exit 2.
  Existing guards preserved: bare `--long-wait` still exits 2 with
  `--config` in the message and bare `--client agy` still exits 2
  (`test_mcp.py` unchanged and green). Invalid user config → exit 1, clean
  message, file untouched.
- `GUIDE_TEXT` documents the new flags and the startup auto-setup (the guide
  parse test stays green); the hub sentence now says "writes no hub data"
  instead of the absolute "never … writes", since startup auto-setup may
  write hook configs (see open questions).

## Required tests — actual results

- `python -m pytest tests/test_installer.py tests/test_scanner.py tests/test_cli.py`
  → **128 passed, 4 skipped** (87 passed before this task; **41 new test
  cases**: 24 in `TestStartupSetup`, 6 in `TestStartupCliWiring`, 6 in
  `TestMcpInstallCli`, 8 scanner cases incl. parametrization).
- Full suite `env -u AGENT_SYNC_ROUTE python -m pytest` →
  **1334 passed, 14 skipped** (TASK-036 baseline 1295 + 39 net new collected
  cases; consistent).
- Full suite with this delegated session's ambient environment
  (`AGENT_SYNC_ROUTE=qwen-t2`) → 3 failed, 1331 passed, 14 skipped. The 3
  failures are the **pre-existing, documented `test_hooks.py` hermeticity
  gap** from TASK-036's handoff (route env leaks into the hermetic hook
  fixture); they fail identically without this task's changes and are
  outside the allowed files. Not fixed here.

## Changed files

- `src/agent_sync/scanner.py` — `"/.agents/hooks.json"` in `DEFAULT_EXCLUDE`;
  `anchored_file` form in `_compile_exclude`/`_is_excluded`; docstrings.
- `src/agent_sync/installer.py` — imports (`__version__`, `database_path`);
  new TASK-037 section: `SETUP_CACHE_NAME`, `_auto_setup_enabled`,
  `_setup_cache_path`, `_setup_tracked_files`, `_setup_cache_hit`,
  `_setup_warn`, `ensure_startup_setup`, `_run_startup_setup`.
- `src/agent_sync/cli.py` — `_startup_setup` helper; wiring in
  `init`/`status`/`start`/`delegate`/`_dispatch_hub`; `mcp --install`/
  `--uninstall` flags + dispatch; guide text updates.
- `tests/test_installer.py` — `shutil`/`time` imports; `cache_of`,
  `fake_home`, `setup_proj` fixtures; `TestStartupSetup`,
  `TestStartupCliWiring`, `TestMcpInstallCli`.
- `tests/test_scanner.py` — `ChangeSet`/`is_excluded` imports; 8 new
  anchored-file-exclusion tests.
- `Docs/Handoffs/TASK-037-cached-startup-auto-setup.md` — this report.

## Design decisions (for the reviewer, TASK-038)

1. **Fourth exclude form.** TASK-002's binding spec says "exactly three
   forms"; the acceptance criterion's `/.agents/hooks.json` literal is not
   expressible in them. The anchored-file form is the minimal extension
   (all old valid/invalid behavior preserved). `Docs/Architecture.md` and
   TASK-002 were NOT modified (prohibited / out of scope); the doc drift is
   flagged here instead.
2. **No detection scan on miss.** The criterion forbids the expensive scan
   "if baseline already exists"; this implementation never runs detection
   during startup (the first hook session detects anyway), which also keeps
   `init`-time setup cheap and avoids opening the database.
3. **Cache written only on full success.** A malformed/locked file or a
   missing TASK-036 helper leaves the cache unwritten, so the next startup
   retries; persistent failures warn once per run (actionable), the
   unmerged-helper case is silent (not actionable).
4. **Fast cache path mirrors D2** instead of calling `database_path()` on
   every hit (a git subprocess would blow the 5 ms budget). The mirror is
   exact for the override / no-git / `.git`-directory cases and defers to
   `database_path()` for `.git` files; a worktree test pins the agreement.
   Exotic `GIT_DIR`-style env redirection is not mirrored (out of scope).
5. **`delegate`/`start` use `resolve_project`** (which falls back to cwd when
   no root exists), so auto-setup can install hooks into a bare cwd those
   commands already treat as their project; `hub` requires a real root, per
   the criterion. `init` runs setup only after a successful init.

## Limitations and unresolved issues

- **Long-wait downgrade interaction (flag for TASK-038):** the criterion
  says auto-setup calls `install_agy_config()` with defaults. If the user
  explicitly ran `mcp --install --long-wait`, the next cache-miss startup
  (e.g. after any tracked-file edit) re-merges the entry WITHOUT the
  `AGENT_SYNC_MCP_MAX_WAIT` env, silently reverting the opt-in. Implemented
  literally as specified; a follow-up could preserve an existing wait-cap
  env (read the current entry and pass `long_wait=True` when present).
- **Hub wording tension:** the guide previously claimed hub "never …
  writes"; startup auto-setup may write hook configs/cache on a miss. The
  guide now says "writes no hub data". D29's database guarantees are
  untouched (auto-setup never opens or writes the database). Architecture.md
  was not modified.
- **< 5 ms is machine-dependent:** measured 0.63 ms median here; the test
  asserts a warmed hit < 5 ms and could be sensitive on a very slow/loaded
  filesystem. The hit path does ~10 syscalls and one small JSON parse.
- **No live Antigravity verification:** tests use fake homes and in-process
  or venv-subprocess calls; no real Antigravity client was started against
  the installed config (same limitation as TASK-036).
- **Pre-existing `test_hooks.py` route-env leak** (3 failures with ambient
  `AGENT_SYNC_ROUTE`) remains unresolved — outside allowed files; see
  TASK-036's handoff for the suggested fixture fix.
- **Scanner doc drift:** TASK-002's "three forms" wording and the scanner
  module docstring's reference to it now understate the contract (four
  forms); flagged, not changed outside scope.

## Verification summary

| Check | Result |
| --- | --- |
| Required: `pytest tests/test_installer.py tests/test_scanner.py tests/test_cli.py` | 128 passed, 4 skipped |
| Full suite (`env -u AGENT_SYNC_ROUTE`) | 1334 passed, 14 skipped |
| Full suite (ambient delegated env) | 3 pre-existing failures (test_hooks route leak), 1331 passed, 14 skipped |
| Cache-hit latency (50 runs) | 0.63 ms median, 0.80 ms p90 |
| Hit path import-free in fresh process | verified (`delegate`/`mcp_server` absent from `sys.modules`) |
| Prohibited files untouched | verified via `git status` |
