# TASK-042 Record a delegation's source and start time

Expected handoff: Docs/Handoffs/TASK-042-delegation-source-and-start.md

## Objective

Let the delegating agent say who it is, and record when a delegated agent
started, so that the hub (a later task) can show both. Use the existing but
unused `task_started` event type. No schema migration.

## Relevant files

- `src/agent_sync/delegate.py` (`here_command`, `run_here`, `Plan`, `prepare`,
  `launch`, `run`), `src/agent_sync/completion.py` (`running`, `finish`)
- `src/agent_sync/cli.py` (delegate parser and dispatch, `GUIDE_TEXT`)
- `src/agent_sync/mcp_server.py` (delegate tool schema and `_delegate`)
- `src/agent_sync/context.py`, `src/agent_sync/hooks.py` (injected updates)
- `src/agent_sync/metrics.py` (read-only: it already consumes `task_started`
  events that carry a `delegation:<id>` reference)

## Architectural constraints

- `Docs/Architecture.md` D8, D19, D20, D23, D24, D25, D28.
- Python 3.11+ stdlib only at runtime; Windows and POSIX compatible.

## Allowed modifications

- `src/agent_sync/delegate.py`, `src/agent_sync/completion.py`,
  `src/agent_sync/cli.py`, `src/agent_sync/mcp_server.py`,
  `src/agent_sync/context.py`, `src/agent_sync/hooks.py`
- The existing test files for those modules
- `Docs/Handoffs/TASK-042-delegation-source-and-start.md`

## Prohibited modifications

- Every other file. TASK-041 and TASK-043 may be running in this checkout at
  the same time; leave their changes alone.
- Permission modes, `--allowedTools` rules and folder-trust checks.
- Do not run git commands that change files or the index.
- Do not commit or delegate further.

## Acceptance criteria

1. `delegate --source LABEL` and an optional MCP `source` string. The label is
   cleaned to one line without control or bidirectional-format characters, and
   limited to 80 characters. A label that contains a configured provider key
   value is refused without printing it. Without a label none is recorded.
2. The label reaches the new window with the other launch arguments. It is not
   put in the delegated agent's prompt, arguments or environment.
3. When Claude is about to start (after the provider slot is acquired), the
   launcher publishes one `task_started` event with low priority. References:
   the task path, `delegation:<id>` and, if given, `source:<label>`. The event
   is authored without a session. Only tracked delegations get one.
4. A failure to publish never stops or noticeably delays the launch; it prints
   one warning to stderr.
5. `task_started` events are not injected into agents' context as updates (they
   would be noise in every session), and they do not block acknowledging or
   hide other updates. `agent-sync changes` still lists them.
6. `wait`, `finish` and review lookups behave as before.
7. The launch JSON (CLI and MCP) includes `source`. The help and guide text call
   it self-reported.

## Required tests

- `python -m pytest` on the test files for the changed modules, with new tests
  for criteria 1 to 5.

## Stop conditions

- If criterion 5 cannot be met safely within the cursor rules, leave injection
  unchanged and explain it in the handoff.
- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-042-delegation-source-and-start.md`.
