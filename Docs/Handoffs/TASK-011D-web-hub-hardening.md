# TASK-011D handoff — web hub hardening

Status: complete. The three findings assigned from TASK-011C (F1 cursor
overflow, F2 loopback trust boundary, F3 per-poll resolution/lock cost) are
fixed defensively, with regression tests. No architecture change, no commit,
no publish, no delegation.

- Task: `Docs/Tasks/TASK-011D-web-hub-hardening.md`
- Binding: Architecture **D29** (`Docs/Architecture.md:91`) and TASK-011
  (loopback-only, read-only, stdlib-only, legacy CLI/JSON contract kept).
- Base commit: `5adca7b3a95efbb4e36efcb56f2256dc47f08414`; changes are in the
  working tree only.
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, Node v26.13.0.

## 1. What was implemented

### F1 — event-cursor integer bounds (source-confirmed defect)

- `hub_web._decode_cursor` now rejects an event/task `before` integer
  outside `0 <= before <= 2**63 - 1` (`SQLITE_INT_MAX`, the largest integer
  SQLite can bind) with the existing `ValidationError` → structured
  `{"error": ...}` 400. Session cursors (two strings, whole token already
  capped at 512 chars) are unchanged.
- Defense in depth: `OverflowError` was added to `_api_history`'s 400
  mapping, so any future oversized bind is a clean 400, never a dropped
  connection with a stderr traceback.
- Tests: `test_cursor_integer_bounds` (unit, both event kinds, boundary
  value accepted) and `test_server_oversized_cursor_is_400_and_server_survives`
  (HTTP 400, then the same server still serves the overview).

### F2 — fresh per-server secret for the JSON APIs (trust boundary)

- Every `HubServer` run generates `secrets.token_urlsafe(32)` (43 URL-safe
  chars). `/api/*` requests must carry it in the `X-AgentSync-Token`
  header; missing/wrong/non-ASCII values get a structured 401 (constant-time
  `hmac.compare_digest`; the token is never echoed). Static assets
  (`/`, `/app.css`, `/app.js`) stay open so the page can bootstrap.
- Bootstrap is the preferred URL-fragment design: `serve()` prints and
  launches `http://127.0.0.1:<port>/#t=<token>`. Fragments are never sent
  to the server, so the token stays out of HTTP request URLs, server logs
  (already suppressed) and `Referer`; no API response contains it (tested).
  `app.js` reads `#t=` once at init and attaches the header to both API
  fetches. The fragment deliberately stays in the address bar so a page
  refresh keeps working; nothing is written to localStorage/sessionStorage.
- Host allowlist and same-origin Origin checks are unchanged and run
  before the token check; no CORS headers; CSP/nosniff unchanged.
- `serve()`'s signature, the browser-launch and `--no-open` workflows and
  `cli.py` are untouched: `--no-open` prints the full fragment URL to copy.
  A restart generates a new token (an old tab then shows the actionable
  401 message).
- Tests: `test_server_api_requires_token` (401 without/with wrong token on
  both APIs, 200 with the right one, clean 401 for a non-ASCII header),
  `test_server_token_is_fresh_per_server_and_never_leaks` (two servers
  differ; token absent from bodies and response headers),
  `test_server_assets_do_not_require_token`; the updated
  `test_serve_prints_url_ctrl_c_exits_zero` (browser opened with the full
  fragment URL) and `test_cli_serve_smoke` (real subprocess: 401 without
  the token, 200 with the header parsed from the printed fragment).

### F3 — cached resolution + bounded per-poll filesystem work (resource)

- **Resolution cache.** `hub._resolved_groups` memoizes `_group_roots`
  (the `git rev-parse` subprocess path) in the server-owned cache under a
  reserved key. Explicit refresh policy: recompute when the ordered,
  normcased root set or `AGENT_SYNC_DB` changes; otherwise reuse for the
  server's lifetime. `project_index` and `web_overview` accept the cache;
  both HTTP endpoints pass it. Database existence, sessions, events, lock
  probes and the staleness cutoff are still re-read every poll.
- **Git-free opens.** `hub._open_readonly_at(root, db_path)` opens
  `db.connect_readonly` at the already-resolved path (same read-only
  guarantees; `core.py` untouched). `_web_project_snapshot` and
  `history_page` use it, so a steady-state poll or history request spawns
  **zero** git subprocesses (tested by counting
  `paths._main_worktree_root` calls: 1 across 3 overview polls + 3 history
  requests).
- **Bounded delegation lock work.** New `hub._web_delegations` (web path
  only) replaces the unbounded glob-and-probe-every-lock behavior:
  - at most `WEB_LOCK_PROBE_LIMIT = 64` lock files are opened/probed per
    overview refresh, prioritized: report-window ids (≤24), previously
    held locks, never-probed files newest-mtime first, other known
    non-final states;
  - a released (`ended`) lock is **final** — delegation ids are single-use
    — so its state is remembered per server/per database and never
    re-probed; steady-state probe work tracks live and new delegations,
    not the historical lock directory;
  - held and not-started locks are re-probed while budget allows, so
    live status still refreshes without any event revision;
  - the legacy terminal `_delegations` (probe everything, id order) is
    byte-for-byte behavior-preserved via shared `_delegation_rows` /
    `_rank_delegations` helpers; the CLI snapshot contract is unchanged.
- Tests: `test_server_resolution_is_cached_across_polls`,
  `test_server_resolution_refreshes_when_roots_change`,
  `test_resolution_cache_tracks_db_override`, and
  `test_overview_lock_work_bounded_and_live_state_fresh` (150 released
  historical locks + 1 live: every poll ≤64 probes, the live lock is
  probed and ranked first even cold, the backlog drains newest-first,
  steady state re-probes only the live lock, the held→released transition
  is visible without a new event, and a fully-final directory costs zero
  probes). Existing live-status tests
  (`test_overview_session_end_and_locks_refresh_without_events`,
  `test_overview_cache_reuses_event_rows_until_revision_moves`,
  `test_overview_live_delegation_ranks_first_when_bounded`) still pass.

## 2. Visibility / refresh tradeoffs (documented as required)

- **Resolution:** a git worktree layout change (or git appearing/disappearing)
  while the server runs is not re-resolved; restart the server. Roots and
  `AGENT_SYNC_DB` changes do refresh. A missing database that later appears
  is still picked up (existence is checked per poll, not cached).
- **Locks:** with a large cold backlog, never-probed lock files are omitted
  from the bounded overview until a later poll reaches them (newest first,
  ≤64 per poll; a 150-file backlog drains in 3 polls). A known lock the
  budget could not re-probe keeps its last observed state for that poll
  (a released-but-not-yet-reprobed lock still reads "lock held; may be
  queued" — the existing honest hedge — and corrects next poll). An
  unreported ended delegation can also fall outside the top-24 ranking
  window among many ended locks; that is the pre-existing bounded-view
  ranking, unchanged.
- **Enumeration:** the lock directory is still enumerated (names only) each
  poll — directory metadata reads, with no per-file open for known-final
  locks and one stat per never-probed entry (cached by the OS enumeration
  on Windows). The expensive per-file work (open + lock probe) is bounded;
  name enumeration itself remains proportional to directory size. Capping
  enumeration was rejected because it could permanently hide a held lock.
- **Finality assumption:** "ended" is treated as final because delegation
  ids are single-use random hex. Reusing an old id (manually setting
  `AGENT_SYNC_DELEGATION`) would show the remembered ended state; restart
  the server to clear.
- **Token:** the fragment persists in the address bar/browser history so
  refresh works; it never reaches the server, logs or responses. Users must
  keep the printed URL private (printed guidance says so). The README hub
  section documents the token workflow and the refresh bounds.

## 3. Changed files (all within the task's allowed list)

- `src/agent_sync/hub_web.py` — cursor bounds, per-server token + 401 guard,
  fragment launch URL, cache-aware project index, OverflowError mapping,
  docstrings.
- `src/agent_sync/hub.py` — resolution cache, `_open_readonly_at`,
  `_web_delegations` + probe budget constant, shared row/rank helpers
  (legacy behavior preserved), docstrings.
- `src/agent_sync/data/web/app.js` — fragment token bootstrap,
  `X-AgentSync-Token` header on both API fetches. No new DOM sinks; all
  rendering unchanged (`textContent`/`setAttribute` only).
- `tests/test_hub_web.py` — request helpers inject the server token (with
  opt-out); 9 new hardening tests; serve/CLI-smoke tests updated for the
  fragment URL. 31 → 40 tests.
- `README.md` — hub section: token bootstrap/privacy, `--no-open` copy-the-
  URL workflow, resolution refresh policy and bounded lock-refresh tradeoffs.
- `Docs/Handoffs/TASK-011D-web-hub-hardening.md` — this report.

Not touched: `cli.py`, `core.py`, `db.py`, `paths.py`, `index.html`,
`app.css`, Architecture.md, AGENTS.md, all other tests and systems.

## 4. Tests and checks actually run

- `python -m pytest -q tests/test_hub_web.py tests/test_hub.py`
  → **93 passed** (40 web + 53 hub) in 13.00 s.
- `python -m pytest -q` (full suite, regression insurance)
  → **971 passed, 12 skipped** in 174.19 s. No failures.
- `node --check src/agent_sync/data/web/app.js` → **passed**.
- All tests ran in the existing isolated fixtures (tmp home, no ambient
  AgentSync env, real loopback sockets, real read-only SQLite opens).
  Defensive unit/functional checks only; no exploits constructed, no
  other service probed.
- One test iteration was needed: the lock-budget test initially expected a
  released *unreported* delegation to stay visible among 150 ended locks;
  the pre-existing top-24 ranking legitimately drops it. The test now uses
  a reported delegation (the realistic case) and passes.

## 5. Limitations and unresolved issues

- **Out of scope, still open from TASK-011C:** F4 (unindexed wildcard
  search), F5 (uncapped event fields besides `details`), F6 (Unicode
  bidi/format characters), N1–N4 (body draining on rejected requests,
  extra hygiene headers, error-surface headers, `project.database` never
  shown). None was changed here.
- **Architecture note (integrator-owned):** D29 requires loopback but
  records no authentication/trust model. The per-run token is a defensive
  addition consistent with D29 (still loopback-only, read-only, no outbound
  calls); if the integrator wants the browser trust model and the
  search-cost bound recorded in Architecture.md, that is a follow-up —
  this task did not edit it.
- The token protects the JSON APIs, not the static assets (which contain no
  project data). A local process can still fetch the page shell; it cannot
  read any project data without the token.
- Live browser behavior (fragment bootstrap, refresh-with-token, 401 error
  card) was verified by code inspection, `node --check` and the HTTP-level
  tests, not by browser automation; the integrator's browser check should
  confirm the end-to-end flow.
- POSIX behavior is reasoned from the shared stdlib code paths
  (`os.scandir`, `hmac`, `secrets`, URL fragments), not executed here;
  Windows-specific paths (DirEntry cached stats, `msvcrt` lock probing,
  paths with spaces) are exercised by the suite on this machine.
- Pre-existing and unchanged: concurrent overview requests can transiently
  mislabel a lock as held while another thread's probe holds it for an
  instant (next poll corrects); the overview's revision-keyed event cache
  and 24-event report/review window tradeoffs from TASK-011A/011C remain.
## Integration follow-up

The final implementation limits discovery to 128 directory entries and 64 lock probes per project per overview refresh. It retains a bounded cache and resumes discovery from the previous refresh. Observed live locks get priority, and discovery reserves part of each refresh's budget. A large directory can delay discovery of a new delegation that has yet to report. The HTTP server serializes overview refreshes and closes the directory iterators on shutdown. A regression test verifies the directory enumeration budget across consecutive refreshes.

