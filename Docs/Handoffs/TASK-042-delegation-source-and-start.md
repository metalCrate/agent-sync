# TASK-042 — Record a delegation's source and start time

Status: complete. All seven acceptance criteria met; full suite green.

## What changed

Only the task's allowed files were touched. `metrics.py` was read-only and was
not modified by me (the working copy also contains unrelated `metrics.py`,
`data/web/app.js`, `tests/test_metrics.py` and `tests/test_hub_web.py` edits from
the concurrent TASK-041/043; I left those alone).

- `src/agent_sync/delegate.py`
  - `SOURCE_LIMIT = 80`, `clean_source()`, `_provider_key_values()`,
    `validate_source()`. The label is cleaned to one line: C0/C1 control
    characters and DEL become spaces, bidirectional-format characters
    (LRM/RLM/ALM, LRE..RLO, LRI..PDI) are removed, whitespace is collapsed, and
    the result is cut to 80 characters. Both the raw and the cleaned label are
    checked against every configured non-native provider key value
    (`find_key`, environment then Windows registry); a match raises
    `ValidationError("source", "must not contain a provider key value")` — the
    message never contains the label or the key. `None`/blank records nothing.
  - `Plan.source`, `prepare(..., source=...)` (validates right after
    `load_providers`), `here_command(..., source=...)` appends `--source`,
    `launch()` puts `source` in the result meta and the window command,
    `run()` forwards `args.source`, `run_here(..., source=...)`.
  - `_publish_started()` wraps `completion.publish_started` in try/except and
    prints exactly one collapsed warning line to stderr on any failure.
  - In `run_here`, inside `with tracked, slot or nullcontext():`, after the
    trust check and immediately before `_run_claude`, a tracked delegation
    publishes one `task_started`. The label is never added to claude's prompt,
    arguments or environment.
- `src/agent_sync/completion.py`
  - `publish_started(root, delegation, task_rel, source=None)`: one
    `task_started` event, `priority="low"`, references
    `[task_rel, delegation:<id>, source:<label>?]`, published with
    `session_id=None` (author kind `unknown`, D8). It refuses to create a
    missing database (`DatabaseError`) so a best-effort start record has no
    side effect; the launcher degrades any failure to a warning.
- `src/agent_sync/cli.py`
  - `delegate --source LABEL` (help calls it self-reported), added to the
    `--list` conflict guard, and a guide paragraph + example calling it
    self-reported and never verified.
- `src/agent_sync/mcp_server.py`
  - Optional `source` string in the `delegate` tool schema (description says
    self-reported, never verified); `_delegate` forwards it to `prepare`.
- `src/agent_sync/context.py`
  - `NON_UPDATE_TYPES = frozenset({"task_started"})`;
    `build_snapshot_detailed` filters these out of the update selection.
- `src/agent_sync/hooks.py`
  - `_user_prompt_submit` filters `NON_UPDATE_TYPES` out of
    `get_unnotified_updates` before the budget loop.

## Acceptance criteria

1. PASS — `delegate --source` and MCP `source`; one line, no control/bidi
   characters, <=80; key value refused without printing it; no label records
   nothing. (`TestSourceCleaning`, `TestSourceMcp`, `TestSourceCLI`)
2. PASS — the label travels in `here_command --source` to the launcher window;
   it is absent from claude's prompt, argv and environment.
   (`test_source_absent_from_claude_prompt_args_env`,
   `test_here_source_recorded_and_absent_from_claude`,
   `test_source_reaches_window_and_result`)
3. PASS — one low-priority `task_started` after the slot is acquired, references
   task path + `delegation:<id>` + `source:<label>`, authored without a session,
   only for tracked delegations. (`test_task_started_published_after_slot`
   asserts publication while the slot is held; `test_untracked_delegation_
   publishes_nothing`; `test_publish_started_event_shape`)
4. PASS — a publish failure prints one stderr warning and the agent still
   starts. (`test_publish_failure_warns_once_and_launches`)
5. PASS — `task_started` is not injected on SessionStart or UserPromptSubmit,
   does not consume the update cap or hide real updates, does not block
   acknowledging, and `agent-sync changes` still lists it.
   (`TestTaskStartedNotInjected` in `test_context.py` and `test_hooks.py`)
6. PASS — `wait`, `finish` and the review/report lookups only match
   `task_completed`, so they are unchanged.
   (`test_publish_started_does_not_affect_wait_or_report`; full review/metrics
   suite green)
7. PASS — CLI and MCP launch JSON include `source`; help and guide call it
   self-reported. (`test_launch_json_and_argv_include_source`,
   `test_cli_json_includes_source`, `TestDelegateSourceHelp`,
   `test_source_in_schema_and_self_reported`)

## Cursor-rule safety (criterion 5)

Filtering happens only at the two hook injection points, never in `core.py`
(not an allowed file) and never in the stored log. `notified` still advances
only over events actually shown; because `task_started` is permanently excluded
from injection, skipping its ids is correct and the shown prefix stays
contiguous over the injectable events. `acknowledge` (the cursor) is untouched,
and `changes`/`sync` still read the full log. The stop condition was not needed.

## Tests

- New tests: 43 (delegate 23, completion 5, mcp 4, context 4, hooks 5, cli 2).
- Required run — `python -m pytest` on the changed modules' test files
  (`test_delegate`, `test_completion`, `test_cli`, `test_mcp`, `test_context`,
  `test_hooks`): all pass.
- Full suite `python -m pytest`: **1432 passed, 15 skipped** (skips are
  platform-specific: POSIX-only / Windows-only / symlink-privilege cases).
- One regression found and fixed during development: `publish_started` initially
  used `AgentSync.open`, which *creates* a missing database; that defeated
  `TestAutoCloseCLI::test_lookup_failure_keeps_pause_and_exit_code` (it deletes
  the DB to simulate a lookup failure). `publish_started` now refuses a missing
  database, matching the read-only report lookup's behavior.

## Limitations / notes

- The start publish is a single local SQLite write bounded by the standard 5 s
  busy timeout; under normal conditions it is sub-millisecond. A failure (locked
  or missing DB, schema mismatch) is one stderr warning and never blocks launch.
  No separate shorter timeout was introduced, to stay consistent with every
  other AgentSync write path.
- `source` is self-reported and never verified; it is recorded even for an
  untracked delegation (in the launch JSON) but no `task_started` is published
  without a tracked delegation.
- The label is not cmd-checked because it never reaches claude's command line
  (only the python launcher's argv, which `subprocess` quotes); control and bidi
  characters are already removed.
- No schema migration; the existing `task_started` type is used. `metrics.py`
  already consumes it unchanged.

## Unresolved issues

None for this task. The hub display of `source`/`task_started` is a later task.