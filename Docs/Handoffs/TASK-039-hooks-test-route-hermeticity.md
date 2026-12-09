# TASK-039 handoff — blocked by permissions

Status: **blocked; `tests/test_hooks.py` is unchanged**

## What happened

This delegated session runs in Claude Code "don't ask" permission mode. The
harness denies Bash entirely and also denies Edit/Write on
`tests/test_hooks.py`; only the handoff file is writable. Every relevant
operation was denied before it ran:

| Attempt | Result |
| --- | --- |
| `python -c ...` (inspect ambient `AGENT_SYNC_ROUTE`) | denied |
| `python -m pytest tests/test_hooks.py -q` (before count) | denied |
| `agent-sync status` | denied |
| `Edit tests/test_hooks.py` (add `AGENT_SYNC_ROUTE` to fixture pop list) | denied |
| `Write tests/test_hooks.py` (same three changes, full-file write) | denied |
| `Write Docs/Handoffs/TASK-039-hooks-test-route-hermeticity.md` | allowed |
| `Edit Docs/Handoffs/TASK-039-hooks-test-route-hermeticity.md` | allowed |

Because no approval prompt is possible in this mode and no user is available, I
stopped rather than working around the denial. Consequently no test was run and
no test file was changed.

## Acceptance criteria

1. **Not met.** The `hook` fixture and `launch_hook` still lack
   `AGENT_SYNC_ROUTE`; the in-process Antigravity test is not made hermetic.
   All edits to `tests/test_hooks.py` were denied.
2. **Not run.** `python -m pytest tests/test_hooks.py` could not be executed
   (Bash denied), so there is no before/after result from this session. For
   reference, TASK-038 reported 3 failed / 64 passed for this file with
   `AGENT_SYNC_ROUTE` set.
3. **Reported here.** Before/after counts are unavailable because the suite
   could not run.

## Prepared change (not applied)

The full replacement content for `tests/test_hooks.py` was prepared and
submitted as a Write, which the harness denied. It made exactly these three
test-only changes:

1. `hook` fixture hermetic pop list: add `"AGENT_SYNC_ROUTE"` alongside
   `AGENT_SYNC_TASK` / `AGENT_SYNC_DELEGATION`. The `if env:` update happens
   after the pops, so tests that pass `env={"AGENT_SYNC_ROUTE": ...}` still
   receive it.
2. `launch_hook`: add `env.pop("AGENT_SYNC_ROUTE", None)` next to the two
   existing pops, so race tests do not inherit the delegating session's route.
3. `TestAntigravityAndRouteHooks::test_agy_hook_lifecycle_end_to_end` calls
   `hooks.handle` in-process, where the fixture/`launch_hook` pops do not
   apply. Add `monkeypatch` to its signature and call
   `monkeypatch.delenv("AGENT_SYNC_ROUTE", raising=False)` before the first
   `hooks.handle`. `test_route_env_tags_session_agent_preserving_model` already
   sets the variable explicitly with `monkeypatch.setenv` and needs no change.

No assertion or test was removed, skipped or weakened; the source tree was not
touched.

## Unresolved / recommendation

- `agent-sync finish` was accepted and reported the blocked result as event
  100; the delegating agent should re-run TASK-039 in a session that allows
  Bash and edits to `tests/test_hooks.py` (or apply the three changes above and
  run `python -m pytest tests/test_hooks.py`).
- Root cause is environmental (permission mode), not a defect in AgentSync or
  in the test file.

## Applied and verified (2026-12-08, main session)

The user chose to have the prepared change applied directly. All three edits
were made in `tests/test_hooks.py`; no assertion was changed.

- `AGENT_SYNC_ROUTE=qwen-t2 python -m pytest tests/test_hooks.py`: 67 passed
  (before, as measured by TASK-038: 3 failed, 64 passed).
- Full suite with `AGENT_SYNC_ROUTE` unset, TASK-039 and TASK-040 applied:
  1343 passed, 14 skipped.
