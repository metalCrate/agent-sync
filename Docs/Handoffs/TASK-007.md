# TASK-007 handoff: Delegation for other local agents over MCP

Task: `Docs/Tasks/TASK-007-codex-mcp.md`
Date: 2026-12-06
Status: **Complete against fakes. Not run against a real Codex.** No real
`claude` or Codex was started, no model called, no real API key read or printed,
nothing under `~/.codex`, `~/.agents` or `~/.claude*` modified, no git commits.

## Files changed

Created:
- `src/agent_sync/mcp_server.py`: stdio server (`list_models`, `delegate`,
  `wait`), stdout isolation, `config_snippet()`.
- `src/agent_sync/data/codex_skill.md`: the Codex skill.
- `tests/test_mcp.py`: 88 tests, reusing the fixtures and secret guards of
  `test_delegate.py`.
- `Docs/Handoffs/TASK-007.md`: this file.

Extended:
- `src/agent_sync/delegate.py`: `run` split into `prepare` (all checks) and
  `launch`, used by CLI and server; `list_models` split from `model_list`; skill
  functions take an agent (default `claude`). CLI output is unchanged.
- `src/agent_sync/cli.py`: `mcp [--config]`, `skill ... --agent claude|codex`,
  `GUIDE_TEXT`.
- `README.md`: section "Codex and other local agents".

`Docs/Architecture.md` shows as modified in git; that change predates this task.

## Tests

```
python -m pytest -q
803 passed, 10 skipped in 117.15s (0:01:57)
```

Baseline was 715 passed, 10 skipped; the difference is the 88 new tests.

The first run of `tests/test_mcp.py` gave 86 passed, 2 errors: pytest could not
put a 100,000-byte test parameter into `PYTEST_CURRENT_TEST`. Fixed with short
test ids (a fault of the test, not of the server).

The Windows launch test opens a real but hidden console with the fake claude and
checks that it has console handles and does not hold the server's pipes. A manual
check also started the server with `CREATE_NO_WINDOW`, a small environment and a
git project: console handles `[True, True, True]`, `wait` answered, server exit
0, no extra stdout. It did not use a kill-on-close job. The POSIX result of
`delegate` was tested only by patching the platform flag on Windows; nothing was
run on POSIX.

## Deviations and interpretations

- Older protocol version echoed: only `2024-11-05`. `2025-03-26` is answered
  with `2025-06-18`, because it requires JSON-RPC batches, which are not
  implemented (a batch gets -32600).
- Schema violations (missing, unknown, wrong type, out of range, empty string)
  are error -32602, including an absent `project`. A relative or nonexistent
  `project` is an `isError` result.
- Unexpected exceptions in a tool are also `isError` results.
- A cancelled `wait` gets no response, as MCP specifies. Cancellation takes up
  to 0.5 s. `completion.py` was not in the allowed files, so the server wraps
  the object passed to `completion.wait` and polls every 0.5 s instead of 2 s.
- Results add `note`; `delegate` adds `verified: false` also when not launched,
  and `command_line` (`shlex.join`) beside the `command` list.
- `--config` output starts with a comment naming `~/.codex/config.toml`.
- `skill install --agent codex` rewrites an otherwise identical file that has a
  BOM (reported as installed), because Codex rejects a BOM. The Claude skill
  behaves as before.
- The Codex skill suggests an `opus` review unconditionally.

## Limitations

- Nothing here was verified with a real Codex: environment forwarding, approval
  prompts from the annotations, skill discovery and the job behaviour rest on
  the task's description.
- On Windows the delegated window may end when Codex exits (D28). On POSIX the
  user runs the command by hand.
- The delegated window gets only the environment of the server, which Codex
  reduces to a whitelist plus `env_vars`. Its shell commands may miss variables
  that a window opened from a terminal would have.
- `--config` names `sys.executable`; AgentSync must be installed in that Python
  (a `PYTHONPATH` source tree is not forwarded by Codex). An existing
  non-editable install must be reinstalled to get `mcp`.
- `not_started` needs a single `wait` longer than 60 s. With a shorter
  `timeout_seconds`, a window that never started gives `timeout` every time.
- Only `wait` runs in its own thread. `delegate` and `list_models` are quick,
  local calls, but `ping` waits while one of them runs.

## Open questions

1. `AGENT_SYNC_DB` is not forwarded. A user who relies on it would have the
   server use the default database.

## Changes after this handoff was written (integrator)

- Nested delegation through Codex: `AGENT_SYNC_DELEGATED` added to `env_vars`.
- Independent review: the server moves to the home directory (a planted
  `git.exe` in its starting directory could run); network and device paths are
  refused on Windows; lone surrogates are escaped, keeping request ids; a test
  that did not detect its regression was removed.
- Left as is: `wait` may create `.agent-sync/runtime/state.db` in a project that
  has a config. `paths.py` still finds `git` the same way for CLI callers.
