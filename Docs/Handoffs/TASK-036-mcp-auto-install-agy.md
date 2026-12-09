# TASK-036 Handoff — Atomic Antigravity MCP Config Installer

## Status: COMPLETE — implemented and tested

A prior session was blocked by its permission mode and left a prepared design
in this handoff (event history: TASK-036 BLOCKED). This session had write and
test permissions, reviewed that design against `installer.py`'s BOM-tolerant
atomic-merge pattern and the task card, applied it, and verified it by
execution. One test-only fix was needed on Windows (see "pytest id fix" below).
No prohibited file was modified; nothing was committed or delegated.

## Public API added to `src/agent_sync/mcp_server.py` (exact task signatures)

- `agy_mcp_config_path() -> Path` — `delegate._home() / ".gemini" / "config" /
  "mcp_config.json"`; honors `USERPROFILE`/`HOME` via `delegate._home()`.
- `install_agy_config(*, long_wait: bool = False) -> tuple[Path, bool]` —
  returns `(path, changed)`.
- `uninstall_agy_config() -> tuple[Path, bool]` — returns `(path, changed)`.

Supporting private helpers: `_agy_entry(*, long_wait=False)` (single source of
truth for the entry, now also used by `config_snippet(client="agy")`, whose
printed output is unchanged), `_read_agy_config(path)` (shared validated
reader), `_atomic_write_json(path, document)` (mkstemp in the target directory
+ `os.replace`, temp cleaned on any failure — same pattern as
`installer._atomic_write`). `import tempfile` added.

## Acceptance criteria — actual results (all MET, verified by tests)

1. **`utf-8-sig` read; missing / 0-byte / whitespace-only → `{}`** — MET.
   `_read_agy_config` decodes `utf-8-sig` (D12) and returns `{}` for a missing
   file or blank text (a BOM-only file decodes to `""` and is blank too).
   Tests: `test_missing_or_blank_file_is_empty` (5 cases: missing, `b""`,
   spaces, CRLF/tab, BOM-only, BOM+whitespace), `test_path_follows_home`.
2. **Invalid non-empty JSON or non-dict `mcpServers` → `DelegationError`,
   file untouched** — MET. Tests: `test_invalid_file_raises_and_stays_untouched`
   (10 cases: broken JSON, invalid UTF-8, top-level array/string/null,
   `mcpServers` as list/string/null, `NaN`, 100k-deep nesting). Each asserts
   the original bytes AND `st_mtime_ns` are unchanged, for both install and
   uninstall. Non-object top-level documents also raise (mirrors
   `installer._read_settings`).
3. **Merge `agent-sync` under `mcpServers`; preserve everything else; no key
   values** — MET. Entry is exactly `{"command": os.path.abspath(sys.executable),
   "args": ["-P", "-m", "agent_sync", "mcp"]}` plus
   `"env": {"AGENT_SYNC_MCP_MAX_WAIT": "3540"}` when `long_wait=True` (D24: the
   only env value written is the numeric wait cap, never a key). Tests:
   `test_install_creates_the_document`, `test_long_wait_pairs_the_env_value`,
   `test_bom_and_other_entries_are_preserved` (other servers incl. unicode,
   other top-level keys, stale `agent-sync` entry replaced),
   `test_no_key_value_is_written` (fake key in env; file + whole-home scan),
   `test_install_matches_the_printed_snippet` (installed doc == parsed
   `config_snippet(client="agy")` for both `long_wait` values).
4. **Idempotent repeat → `(path, False)`, no rewrite, mtime preserved** — MET.
   `changed = merged != data or not path.exists()`; an up-to-date file is not
   rewritten even if it carries a BOM. Tests:
   `test_repeat_install_does_not_rewrite` (both `long_wait` values, mtime pinned
   via `os.utime` and asserted), `test_up_to_date_bom_file_is_not_rewritten`,
   `test_switching_long_wait_rewrites` (toggling the opt-in does rewrite).
5. **Uninstall removes only `agent-sync`, preserves others, `(path, changed)`**
   — MET. Tests: `test_uninstall_removes_only_our_entry`,
   `test_uninstall_keeps_an_empty_container` (an emptied `"mcpServers": {}` is
   kept; repeat uninstall is a no-op with mtime preserved),
   `test_uninstall_missing_file_is_a_no_op` (no file or directories created),
   `test_uninstall_without_our_entry_is_a_no_op`,
   `test_uninstall_blank_file_is_a_no_op`, `test_round_trip`.

Additional robustness tests: `test_failed_replace_leaves_the_file_and_no_temp`
(simulated locked file: `os.replace` raises → original bytes intact, no `.tmp`
left behind), `test_install_creates_the_document` also asserts the write is
plain UTF-8 (no BOM), LF-only, newline-terminated.

## Required tests — actual results

- `python -m pytest tests/test_mcp.py` → **165 passed** (133 before this task;
  32 new cases from `TestAgyConfigInstall`, 18 test methods).
- Full suite `python -m pytest` → **1295 passed, 14 skipped** when run with the
  ambient `AGENT_SYNC_ROUTE` unset (`env -u AGENT_SYNC_ROUTE python -m pytest`).
  1263 + 32 = 1295, consistent with TASK-035's reported baseline.
- Full suite with this delegated session's environment as-is → 3 failed,
  1292 passed, 14 skipped. The 3 failures are **pre-existing and unrelated to
  this task** — see the next section.

## Pre-existing issue found (NOT fixed — outside allowed files)

`tests/test_hooks.py` fails 3 tests when the suite runs inside a delegated
session whose environment carries `AGENT_SYNC_ROUTE` (this session:
`AGENT_SYNC_ROUTE=qwen-t2`):

- `TestTwoSessions::test_identity_model_env_and_provider`
- `TestTrackedEdits::test_notebook_edit_and_subagent_input`
- `TestAntigravityAndRouteHooks::test_agy_hook_lifecycle_end_to_end`

Root cause: TASK-035 made `hooks.py::_identity` read `AGENT_SYNC_ROUTE` from
the environment, but the hermetic `hook` fixture in `tests/test_hooks.py`
(which pops `ANTHROPIC_MODEL`, `ANTHROPIC_BASE_URL`, `CLAUDE_ENV_FILE`,
`AGENT_SYNC_TASK`, `AGENT_SYNC_DELEGATION` per TASK-010) does not pop
`AGENT_SYNC_ROUTE`, so the authoring/delegated session's route leaks into the
hook subprocess and `sessions.agent` becomes the route ID instead of the
expected model label. Proof: the same 3 tests pass with
`env -u AGENT_SYNC_ROUTE` (3 passed in 1.19s), and neither `hooks.py` nor
`test_hooks.py` imports or references `mcp_server` at all, so this task's
changes cannot affect them. TASK-035's handoff reports a green suite (1263
passed) — presumably run before its own route-env injection reached the
runner's environment. Suggested follow-up (for TASK-038 or a test-hooks fix
task): pop `AGENT_SYNC_ROUTE` in the `hook` fixture, `launch_hook`, and
wherever `cli_env` inherits the ambient environment. `tests/test_hooks.py` is
outside this task's allowed files, so it was left untouched.

## pytest id fix (Windows)

The prepared test parametrized the deep-nesting case as `b"[" * 100000`
without an explicit id. pytest puts the parametrized id into the
`PYTEST_CURRENT_TEST` environment variable, and Windows limits an environment
variable to 32767 characters → `ValueError` in setup/teardown (2 errors on the
first run). Fixed in `tests/test_mcp.py` with
`pytest.param(b"[" * 100000, id="deep-nesting")` and a comment. This was the
only deviation from the prepared design; the implementation was applied
verbatim.

## Architecture note (D28) — flag for reviewer, not changed

D28 says "The server never edits the client's configuration." These helpers
live in `mcp_server.py` but are **install-time helpers invoked by the CLI**
(TASK-037's `mcp --install` / `--uninstall` and cached startup setup), never
called from the running stdio server (`serve` / `_Server` / tool handlers).
This mirrors `installer.py`, which writes hook configs at install time while
the hook binary never edits config during a session, and matches the task
card's explicit placement and TASK-037's stated consumption. D28 is read as
constraining the *running server*. `Docs/Architecture.md` was NOT modified
(prohibited). If the reviewer (TASK-038) disagrees, the helpers would move to
`installer.py` with re-exports — that touches files outside this task's
allowed set, so it is left as an open question, not acted on.

## Design decisions (for the reviewer)

- `_read_agy_config` reuses the module's `_reject_constant`, so `NaN`/
  `Infinity` in an existing file are invalid (fail-closed), and catches
  `RecursionError` from pathologically nested JSON — stricter than
  `installer._read_settings`, consistent with the server's own `handle_line`.
- The shared reader validates for **both** install and uninstall: a non-dict
  `mcpServers` (including `null`) raises `DelegationError` either way, and a
  config the code does not understand is never touched.
- Uninstall keeps an emptied `"mcpServers": {}` and never deletes the file or
  directories (criterion 5 says "preserving other servers and keys"), unlike
  `installer.uninstall`, which drops empty containers / unlinks an empty agy
  hooks file.
- `os.path.abspath(sys.executable)` (not `.resolve()`) so a venv python path is
  not resolved out of the venv — matches `installer.py` / `config_snippet`.
- Writes are UTF-8 without BOM, LF newlines, indent 2, trailing newline,
  `ensure_ascii=False`; atomic via same-directory `mkstemp` + `os.replace`.
- `config_snippet(client="agy")` output is unchanged (existing exact-output
  tests `test_agy_client_config_json` and the codex table tests still pass);
  the entry builder is now shared so the printed snippet and the installed
  entry cannot drift.

## Changed files

- `src/agent_sync/mcp_server.py` — `import tempfile`; `_agy_entry`;
  `config_snippet` agy branch refactored to use it (output identical); new
  "Antigravity global MCP config (TASK-036)" section with
  `agy_mcp_config_path`, `_read_agy_config`, `_atomic_write_json`,
  `install_agy_config`, `uninstall_agy_config`.
- `tests/test_mcp.py` — `from agent_sync.errors import DelegationError`;
  new `TestAgyConfigInstall` (18 methods / 32 cases) between `TestConfig` and
  `TestSkill`.
- `Docs/Handoffs/TASK-036-mcp-auto-install-agy.md` — this report (replaces the
  prior BLOCKED handoff).

No other file was modified. The other dirty files in `git status` (cli.py,
hooks.py, providers.json, Architecture.md, etc.) were already modified by
TASK-035 before this session started and were left as found.

## Limitations and unresolved issues

- **Not wired to any CLI yet**: `agent-sync mcp --install/--uninstall` and the
  cached startup setup are TASK-037's job; this task only provides the
  helpers with the exact agreed signatures.
- **No live Antigravity verification**: tests use a fake home with spaces
  (Windows) and in-process calls; no real Antigravity client was started
  against the installed config. The entry matches the already-reviewed
  `config_snippet(client="agy")` output byte-for-byte in structure.
- **Windows locked files**: `os.replace` raises `PermissionError` if the
  target is locked by another process; it propagates as `OSError` (same as
  `installer.py`), the original file stays intact and the temp is cleaned
  (tested). No retry was added, matching the reference pattern; TASK-037's
  startup wrapper should degrade gracefully on such failures.
- **Pre-existing `test_hooks.py` hermeticity gap** (above) is unresolved here
  because the file is outside this task's scope; it needs a follow-up so the
  full suite is green inside delegated sessions too.
- **D28 reading** (above) awaits reviewer confirmation in TASK-038.