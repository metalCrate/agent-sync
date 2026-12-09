# TASK-039 Make hook tests hermetic against AGENT_SYNC_ROUTE

Expected handoff: Docs/Handoffs/TASK-039-hooks-test-route-hermeticity.md

## Objective

Three tests in `tests/test_hooks.py` fail when the suite runs inside a
delegated session, because the ambient `AGENT_SYNC_ROUTE` (set by
`delegate.run_here`) leaks into the hook subprocess and `hooks._identity`
then stores the route ID in `sessions.agent`. Failing tests (reported by the
TASK-036/037/038 handoffs): `TestTwoSessions::test_identity_model_env_and_provider`,
`TestTrackedEdits::test_notebook_edit_and_subagent_input`,
`TestAntigravityAndRouteHooks::test_agy_hook_lifecycle_end_to_end`.
Make the tests hermetic. Test-only change; no source change.

## Relevant files

- `tests/test_hooks.py` (the `hook` fixture's hermetic pop list near line 126,
  and `launch_hook` near line 154)
- `src/agent_sync/hooks.py` (`_identity`, read-only reference)

## Architectural constraints

- `Docs/Architecture.md` D20.
- Python 3.11+ stdlib only at runtime; Windows and POSIX compatible.

## Allowed modifications

- `tests/test_hooks.py`
- `Docs/Handoffs/TASK-039-hooks-test-route-hermeticity.md`

## Prohibited modifications

- Any file under `src/`, any other test file, `Docs/Architecture.md`.
- Do not weaken, skip or delete any assertion or test.
- Do not commit or delegate further.

## Acceptance criteria

1. `AGENT_SYNC_ROUTE` is removed from the environment in the `hook` fixture's
   hermetic list and in `launch_hook`, alongside `AGENT_SYNC_TASK` /
   `AGENT_SYNC_DELEGATION`. Tests that intentionally set the route (e.g.
   `monkeypatch.setenv("AGENT_SYNC_ROUTE", ...)` or `env={...}` passed to the
   fixture) still receive it.
2. `python -m pytest tests/test_hooks.py` passes when run inside this
   delegated session (where `AGENT_SYNC_ROUTE` is set), with 0 failures.
3. The handoff reports the before/after counts.

## Required tests

- `python -m pytest tests/test_hooks.py`

## Stop conditions

- If a failure remains that is not caused by the route variable, stop and
  record it in the handoff instead of changing source.
- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-039-hooks-test-route-hermeticity.md`.
