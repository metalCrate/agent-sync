# TASK-028 Handoff — Completion, MCP Docstring, and Install Hygiene (L3, L7, P0.3)

## Result

All three assigned fixes are implemented within the allowed files. The required
test command passed when run before a concurrent, out-of-scope edit landed in the
working tree (details under Tests below). No prohibited file was edited; in
particular `core.py`, `delegate.py`, `hub.py`, `hub_web.py`, `context.py`,
`hooks.py`, and `Docs/Architecture.md` were not touched by this task.

## Changes

### L3 — accurate `_parse_wait_limit` docstring (`mcp_server.py`)

Replaced the overclaiming wording with a precise description: it accepts ASCII
digits only and requires the resulting value to fall inside
`MIN_WAIT_LIMIT..MAX_WAIT_LIMIT`; absent or malformed input (signs, decimals,
underscores, non-ASCII digits, out of range) keeps `SAFE_MAX_WAIT`. It now states
explicitly that the function validates the server's own cap only and cannot know
or enforce the client's `tool_timeout_sec`; pairing the two values is the config
table's job (`config_snippet`). Behaviour unchanged.

### L7 — bounded `report_event` and accurate `find_report` docstring (`completion.py`)

- `report_event` no longer walks the entire event history page by page with
  `get_events(limit=100)`. It performs one targeted, result-bounded query through
  the existing public `AgentSync.events_referencing(reference,
  event_type="task_completed", limit=1)`, then re-applies the shared `_is_report`
  rule. `since` is validated exactly as before (`is_int`, non-negative) and a
  report at or below `since` is not returned. A delegation that never reported no
  longer materialises the whole history as `Event` objects.
- Because `events_referencing` returns newest first, the lookup now yields the
  **newest** matching report above `since` rather than the oldest. This is the
  only behavioural difference; the current callers (`find_report`, and through it
  the auto-close gate) only test presence, so it does not change their outcome.
  No new `core.py` method was needed or added, so the task's stop condition was
  not triggered.
- `find_report`'s docstring now states how `root` is resolved: `database_path`
  asks git for the main worktree, so a linked git worktree reads the main
  worktree's shared database (D2); `AGENT_SYNC_DB` still overrides the location,
  and a root outside git uses its own `.agent-sync/runtime/state.db`.

### P0.3 — editable-install / stale-package drift guard (`cli.py`, `README.md`)

- Added top-level `agent-sync --version` (works without a subcommand). It prints:

  ```
  agent-sync 0.1.0
  package: <absolute directory of the imported agent_sync>
  ```

  A stale copy in `site-packages` that shadows a checkout is now visible at a
  glance. The top-level parser uses `RawDescriptionHelpFormatter` so the package
  path keeps its own unwrapped line (`argparse`'s default version action
  reflows through the help formatter). `--help`/`guide` exit codes are unchanged.
- `README.md` installation section now recommends `pip install -e .`, documents
  the no-install path `PYTHONPATH=src python -m agent_sync ...` (and the
  PowerShell form), and explains that a non-editable `pip install .` snapshot is
  what causes the drift and how `--version` reveals it.

## Tests

New tests:

- `tests/test_completion.py`
  - `test_report_event_rejects_invalid_since`
  - `test_report_event_does_not_walk_the_history` — monkeypatches
    `AgentSync.get_events` to fail, proving the lookup never pages history.
  - `test_report_event_in_a_large_history` — 300 unrelated events, then a report;
    checks it is found, `since` at the report returns None, and another
    delegation returns None.
- `tests/test_cli.py`
  - `TestVersion.test_version_prints_version_and_package_path` — exit 0, version
    present, and the final line is `package: <imported path>`.

Results (actual):

- Required command
  `python -m pytest tests/test_completion.py tests/test_mcp.py tests/test_cli.py -q`
  passed before the concurrent edit: **205 passed, 2 skipped**.
- After another agent modified `src/agent_sync/data/codex_skill.md` and
  `src/agent_sync/data/delegate_skill.md` in the live working tree (timestamps
  17:04; unrelated to this task, apparently in-progress TASK-029 work), the same
  command reports: **1 failed, 204 passed, 2 skipped**. The failure is
  `tests/test_mcp.py::TestSkill::test_codex_skill_content`: `delegate_skill.md`
  now contains sections no longer present in `codex_skill.md`. Both files are
  outside this task's allowed modifications, so they were not changed or
  "fixed".
- Full suite: **2 failed, 1119 passed, 13 skipped**. The failures were the
  concurrent skill-content mismatch above and
  `tests/test_provider_queue.py::test_capacity_under_contention`, which is
  timing-sensitive (`max(peak) == 2` instead of 3 under full-suite contention)
  and passes when run alone. That test and `locks.py` are unrelated to this task
  and were not modified.
- Focused re-runs after the concurrent edit:
  `tests/test_completion.py -k "report_event or find_report"` → 11 passed;
  `tests/test_cli.py::TestVersion` → 1 passed;
  `tests/test_provider_queue.py::test_capacity_under_contention` → 1 passed.
- Smoke: `python -m agent_sync --version` prints the version and
  `...\src\agent_sync`; `--help` and `guide` exit 0.

## Limitations / unresolved

- The required command is currently red only because of concurrent edits to the
  two shipped skill data files by another agent. Re-running after that work lands
  (and its matching codex/delegate copies are reconciled) should restore green.
  No test owned by TASK-028 fails.
- `report_event` now returns the newest report above `since` (see above). If
  "oldest first" semantics is ever needed again, it would require an ascending
  targeted query on `AgentSync`, which would be a `core.py` change and was
  deliberately avoided per the task's stop condition.
- Although the lookup is a single `LIMIT 1` SQL query rather than a Python
  page-walk, SQLite still scans the `events` table internally for a delegation
  with no report because there is no index on `type`/`references`. Making the
  scan physically bounded would need a schema/index change in `db.py`, which is
  outside the allowed files.
- No real `site-packages` stale-install scenario was reproduced end-to-end; the
  drift guard is verified by output shape/path, not by installing a stale wheel.