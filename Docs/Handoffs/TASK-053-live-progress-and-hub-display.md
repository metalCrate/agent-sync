# TASK-053 Handoff — Live deterministic transcript progress and hub display

Task: Docs/Tasks/TASK-053-live-progress-and-hub-display.md
Branch: feat/knowledge-and-prompts (no commits made, per task prohibition)
Session: bf059ce6-3960-4e08-b63b-8fc142d19b7a (agent:qwen-t2)

## Result

Implemented all three objective parts inside the allowed files:

1. `live.read_live_progress(transcript_path)` — deterministic, read-only
   progress stats from the bounded 256 KiB transcript tail.
2. `hub.py` web delegation rows now carry `title`, `milestone` and
   `live_progress` (read-only; the legacy terminal snapshot keeps its exact
   shape).
3. Web hub UI renders `<Title> · <id>` heads and compact live-progress /
   milestone lines, all via `textContent` (XSS-safe).

Required suite: `python -m pytest -n 0 tests/test_live.py tests/test_hub.py
tests/test_hub_web.py` → **132 passed, 3 skipped, 0 failed**. The 3 skips are
the Node.js behavior tests (2 pre-existing + 1 new): Node is not installed in
this environment, so they skip exactly like the pre-existing ones.

## Changed files (all within the allowed list)

- `src/agent_sync/live.py`
  - Refactored the bounded tail read out of `read_tail` into `_tail_lines`
    (same 256 KiB window, cut-first-line drop, `LINE_CAP`, mtime); `read_tail`
    behavior is unchanged (its 6 pre-existing tests still pass).
  - Added `read_live_progress(transcript_path: Path) -> dict | None`:
    - Returns `None` for a missing/unreadable path (also `None` input or a
      directory); a readable file with no usable entries returns zeroed
      stats, never fabricated progress.
    - `turns`: assistant/user message entries in the tail; consecutive
      assistant lines sharing a message id count once (the `read_tail` merge
      rule).
    - `edited_files_count`: distinct paths passed to
      `Edit`/`Write`/`MultiEdit`/`NotebookEdit` (`file_path`, `notebook_path`
      or `path`), deduped with `os.path.normcase` (Windows case variants).
    - `last_tool` / `last_detail`: most recent tool call; detail is a
      sanitized single line clipped to ~60 chars (`PROGRESS_DETAIL_LIMIT`):
      target basename for file tools, command prefix for Bash, else the
      first useful input field. Control characters removed, whitespace
      collapsed.
    - `phase`: deterministic precedence — `reporting` (Bash command contains
      `agent-sync finish`, or an edit tool writes under `Docs/Handoffs/`,
      separator/case-normalized) > `testing` (command contains
      `pytest`/`unittest`/`evals`) > `editing` (last tool is an edit tool, or
      one of the last 3 tool calls is) > `exploring` (last tool is
      `Read`/`Grep`/`Glob`/`WebSearch`/`WebFetch`, or a conservative read-only
      Bash prefix: ls/dir/cat/head/tail/grep/rg/find/pwd/wc/which/echo/type/
      stat/file/tree, or git status/log/diff/show/branch) > `working`.
    - `clipped_tail`: True when the byte window cut the file (stats cover
      only the tail).
    - Only the fields needed are retained per tool call (name, command,
      path, clipped detail) — never a Write's full content.
- `src/agent_sync/hub.py`
  - `_task_starts` extracts `title:<text>` from `task_started.references`
    (sanitized single line ≤ 80 chars, blank → None) and adds `"title"`.
  - `_delegation_milestone(sync, did)`: newest `message_sent` event
    referencing `delegation:<id>` with `kind:progress` in references →
    `{"summary", "phase", "timestamp", "event_id"}` (phase from `phase:<p>`,
    else None); non-progress `message_sent` events are ignored. One bounded
    `events_referencing` read (limit `WEB_SECTION_LIMIT`).
  - `_attach_milestones`: one read-only open per overview refresh, one
    page-sized lookup per displayed row (≤ 24), best-effort like
    `_backfill_reports`; runs only when `db_status == "ok"`.
  - `_delegation_live_progress(row, start)`: only for an **unreported**
    delegation whose **lock is held** (`started_lock_held`); resolves the
    launch-time `claude-session` (D33) through the shared read-only
    `UsageReader.locate`, then `live.read_live_progress`. None when not
    live, unlinked or no transcript — never fabricated.
  - `_web_project_snapshot` attaches `title`, `milestone`, `live_progress`
    to each **web** delegation row. The terminal `snapshot()`/`render_text`
    are untouched (legacy JSON contract preserved; guarded by tests).
- `src/agent_sync/data/web/app.js`
  - `delegationHead`: `<Title> · <id>` when `title` is present (id stays
    visible for `wait`/`review`), plain `<id>` otherwise.
  - `liveProgressLines`: for lock-held rows, a compact
    `phase · N turns · M edits · last: Tool detail [· tail only]` line from
    `live_progress`, plus `milestone (self-reported): <summary> [<phase>]`
    from `milestone`. Singular/plural counts handled. All strings go through
    `h(..., {text})` → `textContent`; no `innerHTML` anywhere.
- `src/agent_sync/data/web/app.css`
  - `.row-id--titled` (readable title weight, wraps so the id is never
    ellipsized away) and `.row-live` / `.row-live--milestone` (own summary
    line via `flex-basis: 100%`, muted / accent colors).
- `tests/test_live.py` — 11 new tests: turn/edit counting and merge rule,
  all five phases, reporting via finish command and handoff writes
  (Windows separators/case), recent-edit window, testing markers, distinct
  edits across all four edit tools, missing/unreadable/None → None,
  malformed/empty handling, clipped-tail window counting, single-line
  clipped detail with control chars, read-only (size/mtime/no sidecars).
- `tests/test_hub.py` — 1 new test: terminal snapshot delegation rows keep
  the exact legacy key set and text view gains no title/milestone lines
  even when `title:`/`kind:progress` events exist.
- `tests/test_hub_web.py` — updated `test_task_starts_keeps_newest_start_and_source`
  for the new internal `title` key; 5 new backend tests (title extraction
  incl. sanitization; overview title+milestone+live_progress end-to-end with
  a real transcript and held lock, session id never leaks into the row;
  live_progress None when unlinked/transcript-less/ended/reported;
  milestone ignores non-progress messages and other delegations; control
  chars sanitized) and 2 frontend tests (a Node behavior harness asserting
  `<Title> · <id>`, exact progress/milestone line text, ended rows show no
  live lines, hostile `<img>/<script>/<b>` strings render as literal text
  with no such elements created; plus a static text-safety/CSS check that
  runs without Node).

## Acceptance check

1. **PASS** — `read_live_progress` is bounded/read-only, infers the five
   deterministic phases, counts turns and distinct edited files, skips
   malformed/over-long lines, returns None when absent (17 tests in
   test_live.py pass).
2. **PASS** — web rows expose `title`, `milestone`, `live_progress`;
   terminal snapshot and existing hub JSON contracts unchanged (legacy
   shape tests pass, including `test_report_handoff_in_text_json_shape_unchanged`
   and the overview CONTRACT_KEYS tests). All new reads go through
   `connect_readonly`/`UsageReader.locate`/bounded tail reads; no writes.
3. **PASS (with environment caveat)** — `app.js` renders `<Title> · <id>`
   and compact progress/milestone lines via `textContent`; static checks
   pass here. The Node behavior test is written and skips locally because
   Node.js is not installed (same as the 2 pre-existing Node tests); it
   should be run by the integrator in a Node-equipped environment.
4. **PASS** — required command: 132 passed, 3 skipped (Node absent), 0 failed.

## Tests run (actual results)

- `python -m pytest -n 0 tests/test_live.py tests/test_hub.py tests/test_hub_web.py`
  → 132 passed, 3 skipped, 0 failed (~69 s).
- Full suite `python -m pytest -q` (parallel default): see "Full suite" below.

## Full suite

`python -m pytest -q` (parallel default, while the TASK-052 agent was also
running its own full suite): **1783 passed, 18 skipped, 2 failed** (361 s).
Both failures are timing benchmarks in files outside this task's allowed
list, and both are load-related, not regressions from this change:

- `tests/test_installer.py::TestStartupSetup::test_cache_hit_is_fast_and_inert`
  (13.8 ms vs 5 ms budget under parallel load) — **passes serially**
  (`-n 0`, verified).
- `tests/test_knowledge_graph.py::TestBenchmark::test_10k_records_build_under_100ms`
  (572 ms vs 100 ms budget under load) — failed once serially while the
  machine was still busy, then **all 3 TestBenchmark tests pass** on an idle
  re-run (0.56 s). `knowledge_graph.py` imports neither `live` nor `hub`;
  this change cannot affect it. Same environmental pattern documented in
  the TASK-049/050 handoffs.

Per the task's stop condition these are documented here rather than fixed
(their files are prohibited). No test outside the allowed files was edited.

## Design notes / architectural observations

- **D33 wording tension (for the architect, not changed here):** D33 says
  transcript text is "returned for one delegation at a time and never put in
  the overview". TASK-053 explicitly requires `live_progress` (including a
  ~60-char clipped, sanitized tool detail) on overview rows. I implemented
  the task as specified; the detail is bounded and control-char-sanitized
  like all hub text, but D33's sentence may deserve an amendment noting the
  bounded progress exception. `Docs/Architecture.md` is outside this task's
  allowed files, so it was not touched.
- Phase inference is deliberately conservative and deterministic (substring
  markers for testing, prefix list for read-only commands). A Bash command
  mentioning "pytest" anywhere reads as testing; `agent-sync publish` is not
  "reporting" (only `finish` / handoff writes are, per spec).
- `live_progress` is attached only to unreported, lock-held delegations.
  A queued delegation (lock held, no transcript yet) honestly gets None.
- Milestone lookups run per displayed row per poll (≤ 24 bounded reference
  reads), mirroring the existing `_backfill_reports` pattern rather than the
  revision-keyed event cache; exact per-delegation results were preferred
  over a global newest-N window that could miss older delegations'
  milestones. Cost is bounded and small (indexed LIKE on references).
- The browser contract gains keys only on web delegation rows; `hub_web.py`
  needed no changes (it serves `web_overview` rows verbatim).

## Limitations / unresolved issues

- Node.js is not installed in this environment: the new frontend behavior
  test (and the 2 pre-existing ones) skip. The JS was verified by inspection
  and static source checks; integrator should run the Node tests.
- `turns` counts tail entries only (merged assistant blocks); with
  `clipped_tail: true` the numbers describe the window, not the whole run —
  the UI labels this "tail only".
- Parallel TASK-052 agent edits `delegate.py`/`completion.py`/`cli.py` and
  their tests concurrently. My tests publish `task_started`/`message_sent`
  events directly (no dependency on TASK-052's new APIs), and TASK-052
  landed during this run (event 126: 507 required tests pass), so the
  consumed contract (`title:` reference, `kind:progress` + `phase:`
  references) is stable.
- No commits made (task prohibits committing); changes are in the working
  tree on `feat/knowledge-and-prompts`.

## Knowledge to record

(none proposed — the D33 observation above is flagged for the architect
rather than recorded as a decision.)
