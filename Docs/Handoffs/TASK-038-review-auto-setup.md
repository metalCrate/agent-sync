# TASK-038 Handoff — Independent Review of Automatic MCP & Hooks Startup Setup

## Status: COMPLETE — no Critical or High findings; 4 Medium, 7 Low

Scope reviewed: the `TASK-036` and `TASK-037` implementations and handoffs.
Only this file was written. No source, test, config or
`Docs/Architecture.md` was modified; nothing was committed or delegated.

Severity order: **Critical** (none), **High** (none), **Medium** (M1–M4),
**Low** (L1–L7). The parts named clean at the end were checked by running
them, not only by reading.

## Medium

### M1. Startup auto-setup silently removes the `--long-wait` opt-in

- `src/agent_sync/installer.py:480` calls `install_agy_config()` with the
  default `long_wait=False`; `src/agent_sync/mcp_server.py:351` replaces the
  whole `agent-sync` entry.
- Reproduced: `install_agy_config(long_wait=True)` wrote
  `"env": {"AGENT_SYNC_MCP_MAX_WAIT": "3540"}`; the next
  `ensure_startup_setup(root)` returned `setup` and rewrote the entry with no
  `env`.
- The miss is not rare. `mcp --install --long-wait` itself changes the mtime
  of `mcp_config.json`, so the very next startup command reverts it. Any later
  edit to `.claude/settings.local.json` (Claude Code saves permissions there)
  does the same.
- TASK-037 implements the criterion literally and flagged this in its
  handoff. It still needs a decision. Suggested fix: on a startup miss, keep
  the existing wait cap (pass `long_wait=True` when the current entry carries
  `AGENT_SYNC_MCP_MAX_WAIT`), so only an explicit `mcp --install` without
  `--long-wait` removes it.

### M2. Linked git worktrees share one cache file, so they never get cache hits

- `src/agent_sync/installer.py:325-354` places the cache beside
  `database_path(root)`, which is shared by all worktrees of a repository
  (D2). The cache stores one set of absolute paths (`installer.py:390-394`),
  so each worktree overwrites the other's entry.
- Reproduced with a repository and one linked worktree, calling
  `ensure_startup_setup` in the order main, worktree, main, worktree,
  worktree. The results were `setup` (80 ms), `setup` (60 ms), `setup`
  (34 ms), `setup` (55 ms), `cache_hit` (22 ms).
- A hit inside a worktree also costs about 22 ms, not the required `< 5 ms`,
  because `installer.py:346-347` runs the `git rev-parse` query on every call.
  A plain project hits in 0.64 ms median here.
- Suggested fix: store one entry per resolved project root in the shared
  cache. The location is correct as specified; only the keying is wrong.
- `tests/test_installer.py:791-822` covers a single worktree only.

### M3. `start` and `delegate` install hooks into directories that are not projects

- `src/agent_sync/cli.py:1077` and `cli.py:1083` pass
  `delegate.resolve_project()`, which falls back to the current directory
  (`src/agent_sync/delegate.py:757-758`). `hub` requires a real project root
  (`cli.py:937-942`); these two commands do not.
- Setup also runs before the command's own checks. Reproduced in an empty
  directory: `start --model no-such-model-xyz` and `delegate --task
  missing-task-file.md` both exited 1 and both left `.claude/settings.local.json`,
  `.agents/hooks.json` and `.agent-sync/runtime/setup_cache.json` behind.
- After that, every Claude Code session opened in that folder starts the
  agent-sync hook process for each hook event, and the hooks do nothing there
  (D20). With `~/.gemini` present, the global Antigravity entry is written
  too, even though the command failed.
- Suggested fix: use `find_root()` for these two commands as `hub` does, or
  run setup only after validation succeeds.

### M4. `hooks uninstall` and `mcp --uninstall` are undone by the next startup command

- `src/agent_sync/cli.py:1051` (hooks) and `cli.py:1131` (MCP) remove the
  entries. That changes the file's mtime, the cache misses, and
  `installer.py:443-504` installs them again.
- Reproduced for both: `hooks uninstall` for both clients, then
  `ensure_startup_setup` returned `setup` with both files back.
  `uninstall_agy_config()` returned `changed=True`, and the next startup
  returned `setup` with the entry present again.
- The only opt-out is the user-level variable `AGENT_SYNC_NO_AUTO_SETUP=1`,
  documented at `src/agent_sync/cli.py:113-114`. There is no per-project way
  to keep hooks off.
- This follows the task's wording ("ensure ... installed"), so it is a
  product decision rather than a coding defect. If `uninstall` is meant to
  stick, startup needs a remembered opt-out.

## Low

### L1. The authoritative documents do not describe the feature

- `Docs/Architecture.md` (line 91, D28) still says "The server never edits
  the client's configuration; `mcp --config` prints ...". It has no mention of
  `mcp --install/--uninstall`, startup auto-setup, `setup_cache.json` or
  `AGENT_SYNC_NO_AUTO_SETUP`.
- I agree with TASK-036's reading: the helpers are called by the CLI, and the
  running stdio server (`mcp_server.main`) never calls them, so D28 is not
  violated in behaviour. The text still needs updating, because startup now
  writes to a user-level client config automatically.
- The scanner contract grew from three exclude forms to four
  (`src/agent_sync/scanner.py:169-178`). TASK-002's "exactly three forms" and
  `Docs/Architecture.md` D11 were not updated.
- `README.md:20` and `README.md:163` still describe manual install only.

### L2. The cache checks mtimes only and has no fingerprint of what it installed

- A file replaced with its mtime preserved is a false hit. Reproduced:
  `settings.local.json` rewritten with empty `hooks` and the old `mtime_ns`
  restored gave `cache_hit`, and the hooks were not repaired. The task
  specifies "mtime_ns (or absence)", so this is as designed; a size or hash
  check would close it.
- The key holds `agent_sync.__version__` (`src/agent_sync/installer.py:391`),
  which is the fixed string `"0.1.0"` (`src/agent_sync/__init__.py:3`). A
  change to `EVENTS`, `MATCHERS`, `_agy_hook_spec` or `_agy_entry` without a
  version bump does not refresh existing projects. Hashing the spec into the
  key would fix this.

### L3. A failure that persists is retried with its warning on every command

- Reproduced with a directory where `mcp_config.json` should be: three
  `status` runs each ran `check_importable()` once (about 33 ms each), printed
  the same stderr warning and wrote no cache. A malformed `mcpServers`, a
  locked file or a non-importable Python behave the same way.
- This meets "never break a command" and the warning is actionable. A 0-byte
  `.claude/settings.local.json` also lands here, because
  `installer._read_settings` (`installer.py:127-141`) rejects it while the MCP
  reader accepts an empty file. That is older behaviour, now visible on every
  startup.

### L4. The merge replaces the whole `agent-sync` MCP entry

- `src/agent_sync/mcp_server.py:351` overwrites any other keys a user added to
  that entry, such as extra variables in `env`, or a `disabled` flag. Merging
  `command`, `args` and `env` and keeping unknown keys would preserve them.

### L5. Anchored-file exclude patterns accept glob characters that never match

- `src/agent_sync/scanner.py:169-178` compiles `/a/*.json` without error and
  matches it literally, so it silently excludes nothing. Before TASK-037 such
  a pattern raised `ValueError`. Rejecting `*?[` in this form would restore
  the old strictness for user-configured patterns.

### L6. Narrow race when recording mtimes

- `src/agent_sync/installer.py:496` records mtimes after the merge. An edit
  landing between the write and that call is cached as already handled.
- Two startup commands running at the same time both miss and both rewrite
  the cache. On Windows the second `os.replace` can fail if the first process
  still has the file open, giving one spurious stderr warning. Not reproduced;
  derived from reading the code.

### L7. Reported test count differs by two

- The TASK-037 handoff reports 1334 passed for the full suite. I measured
  1336 passed and 14 skipped with `AGENT_SYNC_ROUTE` unset. I did not
  investigate the difference.
- No test covers the long-wait interaction (M1) or two worktrees (M2).

## Checked and clean

**`--json` stdout purity.** Run as real subprocesses with auto-setup enabled:

| Command | Config state | Exit | stdout | stderr |
| --- | --- | --- | --- | --- |
| `status --json` | `{"mcpServers": [1, 2]}` | 0 | valid JSON | one warning |
| `init --json` | same | 0 | valid JSON | one warning |
| `hub --json` | 0-byte file | 0 | valid JSON | empty |

In each case the command completed and no warning reached stdout. Warnings go
through `_setup_warn` (`installer.py:397-403`), which writes to stderr only.

**0-byte and malformed `mcp_config.json`.**

- A 0-byte file is treated as `{}` and filled with the entry.
- Malformed JSON and a non-object `mcpServers` raise `DelegationError` and
  leave the file byte-for-byte unchanged.
- `mcp --install` on a malformed file exits 1 with an empty stdout.
- `mcp --install --long-wait` on a 0-byte file exits 0 and writes the env pair.
- `mcp --uninstall` leaves `"mcpServers": {}` and the other keys.
- `--install --client codex` and `--uninstall --long-wait` exit 2.

**Scanner exclusion.** `/.agents/hooks.json` is in `DEFAULT_EXCLUDE`
(`scanner.py:37`) and is matched as one root-anchored file
(`scanner.py:210-215`). The scanner tests cover git and walk modes, a nested
`sub/.agents/hooks.json` staying visible, and the invalid pattern forms.

**Test isolation.**

- This machine has a real `~/.gemini`. I recorded the mtimes of the real
  `mcp_config.json`, `.claude/settings.local.json`, `.agents/hooks.json` and
  `setup_cache.json`, ran the three required test files and then the full
  suite, and all four mtimes were unchanged.
- `tests/conftest.py:35-42` copies the environment for CLI subprocesses, so
  `PYTEST_CURRENT_TEST` is inherited and those runs stay inert.
- `fake_home` (`tests/test_installer.py:517-528`) sets both `USERPROFILE` and
  `HOME` to a temporary directory.

**Cache behaviour.**

- Hit latency in a plain project: 0.64 ms median and 0.82 ms p90 over 50
  runs. A hit ran no `check_importable()` and changed no mtime. This does not
  hold inside a linked worktree (M2).
- A deleted hook file is reinstalled; a changed Python path or version
  invalidates the cache; an up-to-date file is not rewritten.

**TASK-036 acceptance criteria:** all five met.

**TASK-037 acceptance criteria:** 1 met; 2 met for plain projects, with the
  worktree exception in M2; 3 met, with the non-project side effect in M3.

**D28 placement question raised by TASK-036:** see L1. The helpers can stay
in `mcp_server.py`.

## Tests — actual results

| Command | Result |
| --- | --- |
| `python -m pytest tests/test_mcp.py tests/test_installer.py tests/test_scanner.py` (required) | 259 passed, 4 skipped |
| `env -u AGENT_SYNC_ROUTE python -m pytest` (full suite) | 1336 passed, 14 skipped |
| `python -m pytest tests/test_hooks.py` with this session's `AGENT_SYNC_ROUTE` | 3 failed, 64 passed |

The three `test_hooks.py` failures are the ones both handoffs describe: the
route variable leaks into the hook fixture. They are outside this review's
files and I did not touch them.

## Limitations

- All experiments used temporary directories and a temporary home directory.
  No real Antigravity client was started against an installed config.
- Latency figures are from this Windows machine. The `< 5 ms` test is a timed
  assertion and could fail on a slow or loaded filesystem.
- L6 was not reproduced.
- Scratch scripts and temporary projects were written under the system temp
  directory, outside the repository. Most were removed; deleting the last few
  (`t038 u *`, `e13proj *`, `e1proj *` in `%TEMP%`) was refused by the session's
  permission check, so they may remain. They contain only fake homes and test
  projects and can be deleted by hand.
