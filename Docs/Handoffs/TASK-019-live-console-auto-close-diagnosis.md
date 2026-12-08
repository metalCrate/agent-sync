# TASK-019 — Diagnose live console auto-close

Status: **diagnosis complete. No source, test or configuration change was made.**
Only this handoff was written. Focused tests were run. No console was stopped or
manipulated, no Claude transcript or console text was read, no commit, no
`agent-sync publish`, and no further delegation.

Environment: Windows 11 (10.0.26200), CPython 3.13.2, Claude Code 2.1.339,
AgentSync 0.1.0 installed in
`C:\Users\PC\AppData\Local\Programs\Python\Python313\Lib\site-packages`.
Process creation times are local (+0100); event/session times are UTC.

## Summary

- A completion report and the Claude process exit are separate by design (D25;
  TASK-016). Auto-close is evaluated **only after** the wrapper's claude child
  exits, and only skips the Enter pause when `exit_code == 0` **and** a matching
  `delegation:<id>` report exists (`delegate.may_skip_pause`).
- **LIVE-QWEN-01 and -04**: the interactive Claude process is still alive and
  idle, so the wrapper is blocked in `Popen.wait()`. The post-exit gate has
  never been reached. An interactive Claude returns to its prompt after the
  turn that ran `agent-sync finish`; it does not exit on its own.
- **LIVE-QWEN-02 and -03**: Claude is gone, but the wrapper is still alive.
  The only blocking statement after Claude exits is the Enter prompt. Their
  matching reports exist and the read-only report lookup works now, so the gate
  almost certainly failed on `exit_code == 0` (abnormal termination); the absent
  `SessionEnd` (`ended_at = NULL`) corroborates a non-clean exit. A transient
  report-lookup failure at decision time cannot be fully excluded without the
  console text, which was not inspected.
- **Stale installed code is not the cause.** Every installed module is
  byte-identical to the working tree; the install (12:50:39Z) predates the four
  wrappers (12:54:40Z–12:54:56Z). The long-running MCP server predates the
  install but only launches children; the auto-close decision runs in the
  freshly spawned child, which imported the current package.
- Smallest reliable route to unattended report-to-exit: run the delegated
  Claude in noninteractive `-p/--print` mode with an explicit permission
  policy, keeping the existing exit-0 + report gate. This is a D24/approvals
  change, not a wrapper-only tweak. Wrapper-side termination is not reliable
  and contradicts TASK-016's no-terminate choice.

## 1. Current design, as implemented

- `delegate.launch` opens a new console running
  `python -P -m agent_sync delegate ... --here --delegation ID` with
  `AGENT_SYNC_DELEGATE_WINDOW=1`.
- The child (`delegate.run`) sets `pause=True` for that window and
  `close_on_finish` from `AGENT_SYNC_CLOSE_ON_FINISH`, defaulting to `1`
  (TASK-018).
- `run_here` starts claude **interactively** (no `-p`) and blocks in
  `subprocess.Popen(...).wait()`. In the `finally` block, only after the
  process returns, it consults `may_skip_pause(exit_code, has_report,
  enabled, is_window)`. A false result prints
  `Press Enter to close this window.` and blocks in `sys.stdin.readline()`.
- TASK-016 is explicit: "The report is checked only after `_run_claude`
  returns (real process exit). A `finish` event alone never triggers closure,
  and nothing infers exit from an event." Nothing is ever terminated.
- The provider slot is released when the `with tracked, slot:` block exits,
  i.e. when claude exits, **before** the Enter pause. So a console sitting at
  the pause holds no slot; only a live claude process does.

## 2. Live evidence (read-only)

### 2.1 Process state

Two snapshots, ~3 minutes apart (13:11:51Z and 13:14:14Z), gave the same
picture. All four AgentSync wrappers are children of MCP server PID 25320
(started 10:35:05Z):

| Task | Delegation | Session | Wrapper PID | Claude PID | Report event | `ended_at` | State |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LIVE-QWEN-01 | `1f175d2545a4` | `bb10bcf4…` | 19888 | **4748 alive** | 40 @ 12:57:10Z | NULL | claude idle, no descendants; wrapper in `Popen.wait()` |
| LIVE-QWEN-02 | `8343badb100a` | `f76cb145…` | 7192 | absent | 41 @ 12:57:14Z | NULL | wrapper alive after exit; at the Enter pause |
| LIVE-QWEN-03 | `d6270a1dedf3` | `9ab61a40…` | 21076 | absent | 42 @ 12:57:15Z | NULL | same as 02 |
| LIVE-QWEN-04 | `746e63b8de7f` | `c5fac7a4…` | 3204 | **18416 alive** | 44 @ 13:00:33Z | NULL | same as 01 |

The two live claude processes had **no child processes** at either snapshot:
they were idle at an interactive prompt, not running a tool. The reports were
made 14–17 minutes earlier.

### 2.2 Delegation locks (held only while claude runs)

`completion.running` holds a mandatory Windows byte-range lock on
`runtime/delegations/<id>.lock` for the whole `_run_claude` call and releases
it on normal return. Reading the lock files read-only split them exactly along
the process state:

```
1f175d2545a4 (01): size=7  read -> Permission denied  (lock held)
8343badb100a (02): size=7  read -> b'started'         (lock released)
d6270a1dedf3 (03): size=7  read -> b'started'         (lock released)
746e63b8de7f (04): size=7  read -> Permission denied  (lock held)
```

So 01/04 are still inside the `running()` block (claude has not exited);
02/03 left it when claude exited. Every other blocking point before the pause
is closed for 02/03, leaving only `sys.stdin.readline()` in the pause.

### 2.3 Reports and the read-only gate

`completion.find_report` (the exact function the gate calls) was invoked
read-only against the live database:

- `user_version = 4`, code `SCHEMA_VERSION = 4` (matches, so no refusal).
- It returned the correct report for **all four** delegation IDs
  (`hello world 392827`, `928208`, `303870`, `786190`).

The database and lookup path are therefore functional, and report existence
is not the blocking condition.

### 2.4 Installed code / staleness

- `diff` of every `src/agent_sync/*.py` against site-packages: **no
  differences** (`delegate.py`, `completion.py`, `locks.py`, `cli.py`,
  `mcp_server.py`, and the rest).
- Site-packages mtime: 12:50:39Z. `delegate.py` source mtime: 12:48:20Z. The
  four wrappers started 12:54:40Z–12:54:56Z, **after** the install, so they
  imported the auto-close code.
- The MCP server (PID 25320, 10:35:05Z) predates the install and keeps its
  older modules in memory. It only calls `prepare`/`launch`, which are
  unchanged in the relevant respect; `close_on_finish` and the report decision
  are read in the child process. The observed command lines and the wrappers'
  pause behaviour are consistent with the current code.

Conclusion: **stale installed code is ruled out as the cause.**

### 2.5 Configuration

- `~/.codex/config.toml` `[mcp_servers.agent-sync]` does **not** list
  `AGENT_SYNC_CLOSE_ON_FINISH` in `env_vars`; the variable is not in the
  User/Machine environment or shell profiles. The child therefore uses the
  default `1` (auto-close enabled). Auto-close was not configured off.
  (Side observation: because the generated config does not forward the
  variable, an explicit opt-out set in the user's shell would not reach an
  MCP-launched delegation until the config is regenerated.)
- The project installs both SessionStart and SessionEnd hooks
  (`.claude/settings.local.json`). A clean Claude exit would have run
  SessionEnd and set `ended_at`; all four live sessions still have NULL, which
  is itself evidence that 02/03 did not exit cleanly.
- Shipped provider limit: `qwencloud` `max_sessions = 3`. The release marker
  records "two queued QwenCloud tickets while three Claude sessions held
  slots", matching interactive sessions that never exit.

## 3. Diagnosis by task

**LIVE-QWEN-01 and -04 — interactive Claude waiting for another turn.**
`agent-sync finish` published the report, but it does not end the REPL. Claude
returned to its prompt and stayed alive; the wrapper is inside
`Popen.wait()`. The auto-close gate is downstream of that wait and is never
evaluated. This is the dominant case: with no human input, an interactive
Claude will stay open indefinitely after any turn.

**LIVE-QWEN-02 and -03 — the wrapper's Enter prompt after an unsuccessful
exit gate.** Claude exited but the wrapper did not, and the lock was released,
so the wrapper is at `Press Enter to close this window.` The gate's other
preconditions are satisfied now (matching report readable, schema matching,
auto-close enabled), which leaves `exit_code == 0` as the failing condition:
Claude terminated abnormally (nonzero). The missing SessionEnd/`ended_at`
corroborates this. The exact exit code of an exited child is not recoverable
after the fact, and the console text was not inspected, so a transient
read-only lookup failure at decision time cannot be formally excluded; it is
unlikely given the healthy database.

**Not the cause:** a missing or mismatched report (all four exist and resolve),
stale installed code (all modules match; install precedes launch), the slot
queue (02/03 released their slot; 01/04 are inside claude, not queued), or the
Stop hook (it can add at most one reminder turn — `stop_reminded = 1` — but it
cannot keep a process alive or close one).

## 4. Why a report does not, and cannot, close the console

D25 makes a report a claim, not proof: it says nothing about whether Claude
has exited. `wait` treats report, session end, and timeout as separate
outcomes. TASK-013 separated report, process exit, and slot release, and
TASK-016 deliberately gated closure on real process exit, never terminating a
process. An interactive session therefore has no path from "report" to
"close": the model reports, then waits at its prompt forever.

## 5. Options for unattended report-to-exit

### A. Preserve interactive supervision (status quo)

Reliable and safe, but **not unattended**. A human must type `/exit` or
Ctrl-D (or close the window). Auto-close still applies if Claude happens to
exit 0 with a report. Provider slots are held until exit, which is the
capacity pressure the release marker reported.

### B. Claude Code noninteractive mode (`-p` / `--print`)

Claude Code 2.1.339 supports `-p, --print` — "Print response and exit" — plus
print-only `--output-format`, `--input-format`, `--max-turns`/`--max-budget`,
`--no-session-persistence`, and `--permission-prompts`. Adding `-p` to the
delegated invocation lets the turn run to completion and the process exit on
its own; the existing exit-0 + matching-report gate then closes the console,
and any nonzero exit / missing report keeps it open. Steps and costs:

- **Approvals.** `--print` cannot ask a human. By default anything that would
  prompt is effectively denied (`--permission-prompts none`), and the help
  warns that the workspace trust dialog is skipped in noninteractive mode. The
  current `--allowedTools` pre-approves only `agent-sync finish`; a real task
  also needs file writes and arbitrary `Bash`/`python`. So this requires an
  explicit permission policy: an enumerated `--allowedTools` list per task,
  or `--permission-mode` (`acceptEdits`, `dontAsk`, …), or
  `--dangerously-skip-permissions` (a blanket bypass — not recommended).
  This is the main security/approval decision and it is broader than today's
  interactive approval.
- **Partially completed reports.** The gate is unchanged: exit 0 plus a
  matching report closes even if the task failed (the prompt says to finish
  "also if you could not complete"). That residual risk (TASK-016) grows
  because nobody watches; mitigate with the handoff, `--verification`, and
  post-hoc review. A nonzero exit or no report keeps the console open, which
  is the correct conservative behaviour and is exactly what 02/03 show.
- **Exit codes.** A clean one-shot run should return 0 and satisfy the gate.
  Provider/API errors, denied tools, or an abrupt end should return nonzero
  and keep the console for inspection. The gate already demands 0, so the
  design stays conservative.
- **Provider capacity.** The slot is freed when the process exits, so queued
  tickets are admitted. This directly fixes the observed overflow
  (`max_sessions = 3`, two tickets waiting). The 6-minute marker poll still
  occupies a slot for its duration.
- **Compatibility.** This changes the D24 "interactive session" contract and
  the user-visible session: no live REPL, different output, and print-mode
  behaviour for hooks, the in-session Agent tool (LIVE-QWEN-04), and
  long-running foreground commands (the 6-minute poll may need an explicit
  tool timeout) is **not verified here**. SessionEnd would fire and record
  `ended_at`; the Stop hook can still add one reminder turn.

### C. Wrapper closes the process after a report

Rejected. A report is a claim and can arrive mid-turn; terminating Claude then
truncates the final message or a running tool, produces a nonzero exit, and
contradicts TASK-016's explicit "nothing is ever terminated". Claude Code has
no supported "exit after this turn" signal for a parent; the practical options
are `kill`/`terminate`/closing the console (abrupt, platform-specific, risks
the process tree) or synthesizing `/exit`/Ctrl-D into a console the wrapper
shares with Claude (racy and fragile). It would also auto-close exactly the
consoles a human should review.

### Comparison

| | Interactive (A) | Noninteractive `-p` (B) | Wrapper kill (C) |
| --- | --- | --- | --- |
| Unattended exit | No | **Yes** | Yes, by force |
| Reliable / supported | Yes | Yes (documented mode) | No |
| Approvals | Human in the loop | Must be pre-granted (new policy) | Removed |
| Partial/failed report | Visible | Closes if exit 0 + report | May truncate |
| Exit code honoured | Yes | Yes | Usually nonzero |
| Frees provider slot | Only on human exit | At turn end | At kill |
| Architecture impact | None | Changes D24 | Contradicts TASK-016 |

## 6. Recommendation

If unattended report-to-exit is required, implement **B** behind an explicit
opt-in (a new flag or environment variable) so the default stays the current
interactive, human-supervised behaviour. Concretely: add `-p` (with a
permission policy that pre-approves only what the task needs) to the delegated
command, and keep the TASK-016/018 post-exit gate unchanged. This is the
smallest *reliable* change because the gate already does the right thing once
the process exits; the missing piece is that an interactive Claude never
exits. The opt-in avoids silently removing supervision and lets the permission
model be reviewed separately.

If supervision is required, **A** is correct as-is; the console should stay
open after a report, and the user exits Claude when done. Do **not** adopt C.

## 7. Tests run (actual)

```
$ python -m pytest tests/test_delegate.py::TestAutoCloseDecision \
    tests/test_delegate.py::TestRunHereAutoClose \
    tests/test_delegate.py::TestAutoCloseEnvWiring \
    tests/test_delegate.py::TestAutoCloseCLI \
    tests/test_completion.py -q
67 passed, 2 skipped in 12.08s
```

The skips are platform-conditional. Coverage gap: these tests fake a claude
that returns promptly, so they model "process exits" but not a live
interactive REPL that stays alive — the dominant live case. The real-console
test also only asserts the Enter pause after a fake claude exits. A test that
keeps a fake claude alive would capture the 01/04 behaviour.

## 8. Limitations and unresolved issues

- No live console was stopped, attached to, or manipulated; no console screen
  text or Claude transcript was read. The PIDs and times above are from
  read-only `Get-CimInstance` listings and lock/db reads.
- The exact exit codes of the exited LIVE-QWEN-02/03 Claude processes are not
  recoverable after the fact. The nonzero-exit inference rests on: wrapper
  alive + claude gone + lock released + healthy matching report lookup +
  auto-close enabled + NULL `ended_at`. Checking Codex's own logs (out of
  scope here) could confirm why those two sessions ended.
- Noninteractive `-p` behaviour was **not tested live**: permission denial
  semantics, hook execution, the in-session Agent tool, and long-running
  Bash/poll tool timeouts in print mode are unverified. No code was changed.
- The long-running MCP server predates the 12:50Z install and was not
  restarted. It did not cause this behaviour, but a restart is advisable after
  upgrades. The Codex `env_vars` list also lacks
  `AGENT_SYNC_CLOSE_ON_FINISH`, so a user opt-out would not reach an
  MCP-launched delegation until the config is regenerated (documentation /
  configuration gap, not the cause here).
- This is a diagnosis only; choosing between interactive supervision and
  noninteractive unattended execution is an architecture/product decision for
  the user (D24 currently mandates interactive).

## 9. Files changed

- `Docs/Handoffs/TASK-019-live-console-auto-close-diagnosis.md` (this file
  only).

No source, test, or configuration file was modified. No commit, no
`agent-sync publish`, and no further delegation was performed.
## Integrator verification

Codex stopped the Claude child processes for LIVE-QWEN-02 and LIVE-QWEN-03 after verifying their reports, to release provider slots for queued work. Their remaining wrapper prompts therefore provide no evidence that a clean exit failed to close a console. LIVE-QWEN-01 and LIVE-QWEN-04 demonstrate the gap between a completion report and process exit. The independent auto-close test run passed all 29 focused tests.

