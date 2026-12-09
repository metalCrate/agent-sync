# TASK-041 Hub: keep expanded rows open across live refreshes

Expected handoff: Docs/Handoffs/TASK-041-hub-keep-open-state.md

## Objective

The web hub polls every 5 seconds. Each poll rebuilds the overview and the
history panel with `replaceChildren`, so every `<details>` row the user opened
closes again. Keep the user's UI state across refreshes.

## Relevant files

- `src/agent_sync/data/web/app.js` (`sessionRow`, `delegationRow`, `eventRow`,
  `historyTaskRow`, `renderOverview`, `renderHistory`, `pollOverview`)
- `tests/test_hub_web.py` (`test_app_js_refreshes_on_hash_token_change` shows
  how app.js is tested today)

## Architectural constraints

- `Docs/Architecture.md` D29. Read-only hub; no external assets or libraries.
- Untrusted text only through textContent / setAttribute, never innerHTML.
- No browser storage: the state lives in memory.

## Allowed modifications

- `src/agent_sync/data/web/app.js`
- `tests/test_hub_web.py`
- `Docs/Handoffs/TASK-041-hub-keep-open-state.md`

## Prohibited modifications

- Every other file. TASK-042 and TASK-043 may be running in this checkout at
  the same time; leave their changes alone.
- Do not run git commands that change files or the index.
- Do not commit or delegate further.

## Acceptance criteria

1. An expanded session, delegation, activity or history row stays expanded
   after a poll, also when its content changed or rows moved. Rows are matched
   by a stable key (project, section, record ID), never by position.
2. A row the user closed stays closed. A new row starts closed.
3. The same record in the overview and in the history keeps separate state, and
   so do two projects.
4. A poll does not rebuild the history panel when nothing in it changed.
5. Keyboard focus on a row's `<summary>` and the scroll position survive a poll.
6. Remembered keys are bounded or pruned, so a long-open page does not grow.

## Required tests

- `python -m pytest tests/test_hub_web.py`
- A behavior test of the state logic if feasible without new dependencies
  (Node is installed on this machine; such a test must skip without it).

## Stop conditions

- If a criterion needs a change outside the allowed files, stop and report it.
- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-041-hub-keep-open-state.md`.
