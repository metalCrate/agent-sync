# TASK-041 handoff — hub keeps expanded rows open across live refreshes

Status: complete. The hub frontend now remembers expanded `<details>` rows in
memory by `(project, section, record ID)`, restores that state whenever a
poll rebuilds the overview or the history panel, restores focus on the
focused `<summary>` and the page scroll position, and skips the history-panel
rebuild entirely while its rendered inputs are unchanged. No commit, no
delegation, no other file touched.

- Task: `Docs/Tasks/TASK-041-hub-keep-open-state.md`
- Binding: Architecture **D29** (`Docs/Architecture.md:93`) — read-only hub,
  no external assets/libraries, no browser storage; untrusted text stays in
  `textContent`/`setAttribute`.
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, Node v26.13.0.
- Base: current `main` working tree (`dc3fef6`); the working tree also carries
  concurrent TASK-042/TASK-043 edits to other files, which were left alone.

## 1. What was implemented

### Stable row identity and a bounded in-memory open set

- `rowKey(projectKey, section, recordId)` builds an unambiguous key from the
  project ID, the panel section, and the record ID (`JSON.stringify` of the
  three strings). Sections are `overview/sessions`, `overview/delegations`,
  `overview/activity`, `history/tasks`, and `history/events`. Position is
  never part of the key.
- `openRows` (`Map`) holds only rows the user has expanded. A missing key
  means closed, so a new row starts closed and a user-closed row stays
  closed. `OPEN_ROWS_MAX = 500`, evicting the least-recently-opened key, so a
  long-open page cannot grow without bound; closing a row removes its key.
- `trackRow(details, summary, key)` sets `data-row-key` on both the
  `<details>` and its `<summary>`, restores `details.open` from `openRows`,
  and listens for `toggle` to record subsequent user choices. Rows with no
  record ID (legacy/malformed rows) get no key and simply stay closed.
- The state is a plain in-memory `Map`; there is no `localStorage`,
  `sessionStorage`, cookie or network use.

### Rendering that keeps the user's place

- `renderOverview` captures the focused `<summary>` (only if it is inside the
  overview) and `window.pageXOffset/pageYOffset`, indexes the newly built
  summaries by key, and after `replaceChildren` restores focus via
  `summary.focus({preventScroll: true})` followed by `window.scrollTo`.
  It also stores a signature of `[selectedId, project]` and returns without
  touching the DOM when a poll produced identical data.
- `renderHistory` keeps `lastRendered` (project, hasProject, kind, q, status,
  error, page, cursor, next cursor, the exact `items` array, loaded) and
  returns early when a poll passes the same view. This is the required
  "a poll does not rebuild the history panel when nothing changed". When the
  history does change (tab, search, page, project or token refresh), it
  rebuilds with the same key/open-state/focus/scroll handling as the overview.
- The same event record therefore has independent state in Recent activity
  and in the Activity history tab, and the same session/delegation ID has
  independent state under each project.
- No new DOM sink was introduced; every dynamic string still goes through
  `textContent`/`setAttribute`-style APIs, never `innerHTML`.

## 2. Acceptance criteria — checked

1. **Expanded rows survive a poll, including changed content and moved
   rows.** Session, delegation, activity and both history row builders use
   `trackRow`; the Node behavior test changes a session's model, inserts a
   newer session above it, changes delegation state/task, inserts a newer
   activity event above the open one, and refreshes a history page with a
   newer event first. All previously opened rows remain open; the refreshed
   content is visible.
2. **User-closed rows stay closed; new rows start closed.** Only open keys
   are stored; a `toggle` to false deletes the key. The behavior test closes
   a session row and a history row and confirms they stay closed after a
   rebuild, and confirms new session/delegation/activity/history rows start
   closed.
3. **Overview vs history and project vs project are separate.** Keys include
   section and project ID. The behavior test opens an overview activity row,
   confirms the same event's history row is closed, opens the history row,
   closes the overview row, and confirms the history row stays open. It also
   switches between two projects with the same session ID and confirms each
   keeps its own open/closed state.
4. **A poll does not rebuild unchanged history.** `historyViewUnchanged`
   returns before any DOM call; the behavior test captures
   `historyPanel.firstChild` and the row element, polls, and asserts both
   object identities are unchanged.
5. **Focus and scroll survive a poll.** The behavior test focuses an activity
   row's `<summary>`, sets the scroll offset, changes the row's data to force
   a rebuild, polls, and asserts focus is on the matching new summary and the
   scroll offset is restored. When a poll changes nothing, nothing is
   replaced, so focus/scroll are untouched by construction.
6. **Remembered keys are bounded.** `OPEN_ROWS_MAX = 500` with FIFO eviction;
   the Node state test opens `OPEN_ROWS_MAX + 21` rows and asserts the size
   stays at the cap, the oldest keys are evicted, the newest remain, and
   re-opening an open row does not grow the set.

## 3. Changed files (all within the allowed list)

- `src/agent_sync/data/web/app.js` — `OPEN-ROWS-STATE` block (`rowKey`,
  `openRows`, `rememberRow`, `trackRow`, `beginRowIndex`), focus/scroll
  capture and restore, per-row keys on all `<details>` builders, overview
  data signature skip, history `lastRendered` skip, `lastRendered` reset.
- `tests/test_hub_web.py` — `shutil` import, `NODE`/`_run_node_hub_script`
  helper, embedded Node state and DOM-behavior scripts, two Node-gated
  behavior tests, and a small static check that open state stays in memory
  (`no localStorage`/`sessionStorage`, markers present).
- `Docs/Handoffs/TASK-041-hub-keep-open-state.md` — this report.

Not touched: `index.html`, `app.css`, any Python source, other test files,
other handoffs. The concurrent TASK-042/TASK-043 working-tree changes in
`cli.py`, `completion.py`, `delegate.py`, `mcp_server.py`, `metrics.py`,
`tests/test_metrics.py`, `src/agent_sync/usage.py` and `tests/test_usage.py`
were left untouched.

## 4. Tests and checks actually run

- `python -m pytest tests/test_hub_web.py -q`
  → **46 passed** (43 pre-existing + 3 new) in ~6 s.
- New tests:
  - `test_app_js_open_row_state_logic_in_node` — extracts the marked state
    block and checks key stability/independence, open/close bookkeeping,
    boundary handling and the 500-key bound. Skipped when `node` is absent.
  - `test_app_js_keeps_rows_open_across_polls_in_node` — runs the real
    `app.js` in a minimal purpose-built DOM/API fake, drives real polls and
    tab refreshes, and checks criteria 1–5 end to end. Skipped when `node`
    is absent.
  - `test_app_js_keeps_open_state_in_memory_only` — static guard against
    browser storage.
- `node --check src/agent_sync/data/web/app.js` → **passed**.
- Negative control: running the behavior harness against a temporary copy
  with `details.open = isRowOpen(key)` replaced by `false` fails at the
  first "open session row must survive a poll" assertion, so the test is not
  vacuous.
- `python -m pytest -q` (full suite, regression insurance)
  → **1388 passed, 15 skipped, 1 failed**. The failure was
  `tests/test_delegate.py::TestAutoCloseCLI::test_lookup_failure_keeps_pause_and_exit_code`
  (expected "Completion report not checked" in console output). That test
  passed when rerun alone immediately afterwards; it belongs to the
  auto-close/delegation area and its `delegate.py` is being edited
  concurrently by TASK-042, while TASK-041 changes only `app.js` and
  `tests/test_hub_web.py`. No TASK-041 test failed in the full run.

## 5. Limitations and unresolved issues

- The Node behavior test uses a purpose-built minimal DOM, not a real
  browser: it models `details.open`/`toggle`, `replaceChildren`,
  `document.activeElement`, focus/removal and `window.scrollTo`, but not
  layout, CSS or actual scrolling/clamping. Browser-level confirmation of
  expanded/focus/scroll behavior remains for the integrator's browser check.
- The scroll restore covers the window scroll position. An inner scroll of a
  `pre.details-text` block inside a rebuilt row is not preserved (the row body
  is new DOM); this was not requested by the acceptance criteria.
- If the focused row disappears from the new data (for example it aged out of
  the overview's bounded sections), focus is not moved to a replacement;
  the row no longer exists.
- Open state lives per page/tab in memory and is lost on reload by design
  (D29/no browser storage). After more than 500 distinct rows have been
  opened, the oldest still-open key may be evicted; that forgotten row is
  rebuilt closed. This is the documented bound.
- History is still loaded on demand and never polled; its panel is rebuilt on
  explicit actions (tab/search/paging/project/token), where focus is
  normally on the control that caused the action.
- The full-suite failure above was not reproducible in isolation; it is
  reported rather than hidden in case the concurrent TASK-042 work needs to
  address it. No git command that changes files or the index was run.