# TASK-016 handoff — opt-in Windows delegated console auto-close

Status: **complete (implementation + focused tests).** First phase of TASK-013
(§4, §8 phase 1), scoped to the TASK-016 assignment: a user-controlled
environment opt-in that lets an AgentSync-spawned Windows console skip its
final Enter pause **only** when claude exited 0 and the same delegation has a
real completion report. Default pause semantics, error/missing-report behavior
and manual-terminal behavior are unchanged. Nothing is ever terminated; the
window closes naturally when the wrapper process exits.

- Task: `Docs/Tasks/TASK-016-delegated-console-auto-close.md`
- Design source: `Docs/Handoffs/TASK-013-agent-lifecycle-and-scheduling.md` §4/§8.
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, pytest 7.4.3.
- Runtime stays standard-library only; no network or LLM call was made by the
  tool; no other agent or provider session was launched; no commit, no
  `agent-sync publish`, no delegation (per the task). `agent-sync finish` is
  run as the final step because the task explicitly requires it.

## 1. Opt-in syntax

```
AGENT_SYNC_CLOSE_ON_FINISH=1
```

Set it in the user environment before delegating (exactly `1`; any other value
— `0`, `true`, empty, unset — keeps the default pause). It is read by the
new-console child (`delegate.run`, the `--here` path) and applies only when
that child is the AgentSync-spawned window (`AGENT_SYNC_DELEGATE_WINDOW=1`,
set by `launch`) on Windows.

Propagation through both entry points, verified in code and tests:

- **CLI** (`agent-sync delegate --task ...`): `delegate.launch` copies
  `os.environ` into the window child's environment, so the variable reaches
  the child, which re-reads it in `run`.
- **MCP** (`mcp_server._delegate`): calls the same `delegate.prepare` +
  `delegate.launch`; the variable propagates identically. For a Codex-hosted
  MCP server the variable must be present in the server's environment (e.g.
  added to the `env` table of `~/.codex/config.toml`); `mcp --config` output
  was **not** changed (out of scope).
- The variable never reaches claude itself: `build_claude_env` strips
  `AGENT_SYNC_*` (except the web-search opt-out), so the delegated session's
  behavior is unaffected.

No CLI flag was added (`cli.py` is outside the allowed files); the environment
opt-in is the single control surface, per the task.

## 2. Behavior (decision table)

Pure decision: `delegate.may_skip_pause(exit_code, has_report, opted_in,
is_window)` — true only when all of: opt-in enabled, spawned window child,
Windows, `exit_code == 0`, and a matching report exists.

| Situation | Result |
| --- | --- |
| default (opt-in absent/other value) | pause for Enter, exactly as before |
| opt-in + window + exit 0 + matching `delegation:<id>` report | pause skipped; wrapper returns claude's exit code; console closes naturally |
| opt-in + exit code ≠ 0 (even with a report) | pause kept; exit code preserved |
| opt-in + exit 0 + no report / report for another delegation | pause kept |
| opt-in + report lookup fails (missing/locked/mismatched DB) | one-line note `Completion report not checked: ...`, pause kept, original exit code preserved |
| exception while running claude (no exit code) | pause kept, exception propagates unchanged |
| manual terminal (`--here` without the window marker, piped, POSIX) | never auto-closes; no report lookup at all |
| no delegation id (project without AgentSync) | pause kept; no lookup |

Safety properties, per the task:

- The report is checked **only after** `_run_claude` returns (real process
  exit). A `finish` event alone never triggers closure, and nothing infers
  exit from an event.
- No process is ever terminated. Closure is the natural console exit when the
  wrapper (the last attached process on the success path) returns. If claude
  leaves an orphan attached to the console, the window persists — preferable
  to killing a possibly-active process tree (TASK-013 §4.2).
- The lookup is strictly read-only: `completion.find_report` opens via
  `AgentSync.open_readonly` (never creates, migrates or writes), refuses a
  schema version that does not match the code (D3), and reuses the exact
  `wait` reference rule through the shared `completion._is_report` predicate.
  `wait` semantics are unchanged (the predicate is the same condition it
  already used).
- Slot and delegation lock are still released before the pause/skip decision
  (`with tracked, slot:` exits first), so capacity behavior is unchanged.

## 3. Changed files (only the allowed ones)

- `src/agent_sync/completion.py`
  - `_is_report(event, reference)`: the D25 report rule, shared by `wait` and
    the new lookup (single definition of "finished").
  - `report_event(sync, delegation, *, since=0)`: first matching
    `task_completed` event or None; pure read, safe on a read-only instance.
  - `find_report(root, delegation)`: read-only open + schema check +
    `report_event`; raises on any failure so the caller can keep the pause.
  - `wait` now calls `_is_report`; no semantic change.
- `src/agent_sync/delegate.py`
  - `CLOSE_ENV = "AGENT_SYNC_CLOSE_ON_FINISH"` constant.
  - `may_skip_pause(...)`: the pure decision above.
  - `_report_received(project, delegation)`: read-only lookup wrapper; any
    `Exception` becomes a one-line note and False (pause kept, exit code or
    propagating exception preserved).
  - `run_here(..., close_on_finish=False)`: captures claude's exit code;
    in the `finally`, looks up the report only when paused + opted in +
    exit 0 + delegation id + Windows, then skips the Enter pause only if
    `may_skip_pause` agrees. Exception path keeps the pause and re-raises.
  - `run`: passes `close_on_finish=os.environ.get(CLOSE_ENV) == "1"` on the
    `--here` path. `launch`, `here_command`, `prepare` unchanged (the env is
    inherited, so no signature churn was needed).
- `tests/test_completion.py`: 9 new tests — `report_event` matches the `wait`
  rule (including `since` and post-exit reads), ignores other delegations,
  rejects invalid ids, is safe on an `open_readonly` instance; `find_report`
  reads the project DB, raises on a missing DB, and never migrates an older
  schema nor touches a newer one (user_version verified unchanged).
- `tests/test_delegate.py`: 26 new tests —
  - `TestAutoCloseDecision`: the parametrized decision table + POSIX refusal.
  - `TestRunHereAutoClose`: skip on report+exit 0; pause kept on error exit,
    missing report, other delegation's report, disabled opt-in, lookup
    failure (exit code preserved, note printed), exception (pause kept,
    propagates), POSIX, manual terminal (no lookup), no delegation (no
    lookup). The fake Popen is selective: only claude is faked, real
    subprocesses (git for the database path) keep working.
  - `TestAutoCloseEnvWiring`: the `--here` child reads the opt-in (`1` only);
    `launch` forwards it into the window env for both the CLI path and
    `mcp_server._delegate`; POSIX launch starts nothing even when opted in.
  - `TestAutoCloseCLI` (subprocess, fake claude/home/key): window child with a
    pre-published report skips the pause; opt-in off keeps it; missing report
    keeps it; manual terminal ignores the opt-in; a failing claude (exit 1)
    keeps the pause and the exit code; a deleted database produces the note,
    keeps the pause and exits 0.

No other file was touched. The working tree also contains concurrent,
unstaged TASK-011C/011D/015/017 changes (`README.md`, `cli.py`, `locks.py`,
`mcp_server.py`, `hub.py`, `hub_web.py`, `app.js`, `codex_skill.md`,
`test_mcp.py`, `test_hub_web.py`, `test_provider_queue.py`, other handoffs).
Those are not mine and were not modified.

## 4. Tests run (actual)

```text
$ python -m pytest tests/test_completion.py tests/test_delegate.py -q
203 passed, 5 skipped in 27.84s

$ python -m pytest tests/test_sessions.py tests/test_mcp.py tests/test_hub.py -q
186 passed in 27.16s

$ python -m pytest -q            (full suite, with the concurrent edits present)
1053 passed, 12 skipped in 213.35s (0:03:33)
```

The skipped tests are platform-conditional (POSIX-only suites on Windows and
vice versa). The existing real-console test
`test_new_window_gives_claude_a_real_console` still passes: with the opt-in
absent the spawned window still waits for Enter, i.e. default behavior is
unchanged. The `wait`-related suites (`test_completion`, `test_mcp`,
`test_sessions`, `test_hub`) confirm the shared-predicate refactor did not
change wait/slot/lock semantics.

Note: the first focused run hit a transient `NameError: TOOLS` while importing
`mcp_server.py` — a concurrent TASK-015 edit was mid-save at that moment
(traceback line numbers did not match the file on disk). It was not caused by
this change; the import and all MCP tests passed on every subsequent run.

## 5. Live verification limitations

- **No real Windows console auto-close was observed.** No real Claude or
  provider session, model or key was used (the suites run against a fake
  claude/home/key). The subprocess CLI tests exercise the real wrapper logic
  with piped stdio, not a live console; the natural-close semantics (console
  closes when the last attached process exits) rest on documented Windows
  behavior and the existing real-console test, not on a new measurement.
  A manual pass is still recommended: set `AGENT_SYNC_CLOSE_ON_FINISH=1`,
  delegate a small task, and confirm the window closes after a reported
  success and stays open on error/missing report.
- Windows Terminal tab lifetime (a tab may persist after its process exits,
  depending on settings) was not verified.
- The MCP path was verified through `mcp_server._delegate` with a fake Popen
  (env forwarding), not through a live Codex client; a Codex user must add the
  variable to the server's `env` table themselves.

## 6. Design deviations and tradeoffs (scoped decisions)

- **No dwell / Enter-to-keep.** TASK-013 §4.2 proposed a 30 s review dwell with
  "press Enter to keep open". TASK-016 specifies "skip the final pause", so
  this implementation skips it directly. Consequence: on a reported success
  the final transcript is not lingered on; the opt-in is the user's acceptance
  of that. A dwell can be added later without changing the gate.
- **A report is a claim (D25).** A failed-task report ("also if you could not
  complete the task") with exit 0 still closes the window. The report gate
  proves a report exists, not that the work succeeded; the handoff and changes
  still need review. This is the residual risk TASK-013 §4.4 already named.
- **Exit 0 is necessary, not sufficient.** A model failure can still exit 0;
  the report gate is the second condition, and neither verifies the work.
- **Lookup cost.** `find_report` scans events from 0 (no reference index);
  O(history) on long projects. Passing the launch revision as `since` would
  bound it (TASK-012 R3 / TASK-013 §10) — not done here, since the launch
  revision is not currently threaded to the child.
- **Older/newer schema both refuse.** Unlike the hub (which labels an older DB
  "needs_migration"), the gate treats any mismatch as "not checked" and keeps
  the pause — the conservative choice for a closure decision.

## 7. Unresolved issues / follow-ups (not done, out of scope)

- README window paragraph and `cli.py` guide text do not mention the opt-in
  (both files are outside the allowed set). A documentation follow-up should
  describe `AGENT_SYNC_CLOSE_ON_FINISH=1`, its Windows-only, report-gated,
  opt-in nature, and the Codex `env`-table step for MCP launches.
- `mcp --config` snippet does not list the new variable (mcp_server.py out of
  scope); users must add it manually for MCP-spawned windows.
- TASK-013 phases 2–4 (FIFO ticket queue, same-provider fail-fast, D26
  amendment) are untouched.
- No architecture change was needed or made; D24/D25 semantics are preserved.

## 8. Files changed

- `src/agent_sync/delegate.py`
- `src/agent_sync/completion.py`
- `tests/test_delegate.py`
- `tests/test_completion.py`
- `Docs/Handoffs/TASK-016-delegated-console-auto-close.md` (this file)
## Integration follow-up

Generated MCP configs now forward the opt-in from Codex to AgentSync. Report lookup reads the append-only event stream in pages to bound memory while retaining the same matching rule.

