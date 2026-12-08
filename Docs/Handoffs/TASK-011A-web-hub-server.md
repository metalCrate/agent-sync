# TASK-011A handoff: local web hub server and history API

Status: complete (server, CLI and bounded history backend). The frontend
bundle under `src/agent_sync/data/web/` is owned by TASK-011B and was not
edited; it already exists in the working tree and is served verbatim.

## Changed files

- `src/agent_sync/hub_web.py` (new): loopback-only `ThreadingHTTPServer`,
  fixed routes, strict Host/Origin validation, CSP, opaque keyset cursors,
  `serve()` lifecycle (URL print, optional browser launch, Ctrl+C exits 0).
- `src/agent_sync/hub.py`: web backend (`project_index`, `web_overview`,
  `history_page`, `_project_key`, `WEB_SECTION_LIMIT = 24`, `HISTORY_KINDS`)
  built on the existing row builders and labels. Shared helpers
  (`_group_roots`, `_stale_cutoff`, `_schema_status`, `_apply_db_error`,
  `_known_roots`, `_attach_reviews`) were extracted from the legacy path with
  identical messages/behavior; `_delegations` gained an optional
  `section_limit` (legacy order untouched when unbounded). Module docstring
  updated.
- `src/agent_sync/core.py` (reads only): the working tree already contained
  `events_page`, `sessions_page`, `events_referencing`, `session_counts`
  (partial TASK-011 work) but the helpers they call were **missing anywhere
  in the repo** — every call raised `NameError`. Added the missing read
  support: `SEARCH_TEXT_MAX = 200`, `PAGE_LIMIT_MAX = 100`,
  `_SESSION_OVERVIEW_SELECT`, `_check_page_limit`, `_check_search`,
  `_like_escape`, `_like_contains`. `session_overview` now uses the shared
  SELECT constant (byte-identical SQL). Added one bounded read,
  `session_worktrees_for(session_ids)` (parameterized IN list, capped at
  `PAGE_LIMIT_MAX`, uses `edits_session`), so a page never aggregates the
  whole edits table.
- `src/agent_sync/cli.py` (hub area only): `hub --serve [--port N]
  [--no-open]`; `--serve` rejects `--watch`/`--json` (exit 2), `--port`/
  `--no-open` require `--serve` (exit 2), port range 0–65535 (exit 2),
  `hub projects` rejects the serve flags (exit 2), no project exit 3 —
  all via the existing `UsageError`/`NotInitializedError` mapping. Guide
  text gained one `agent-sync hub --serve` example and two description
  lines. Legacy text/JSON/watch/registry dispatch is unchanged.
- `tests/test_hub_web.py` (new): 31 focused backend/HTTP/CLI tests.

Not changed: frontend assets, README (its `--serve` section was already in
the working tree and matches the implemented flags), Architecture.md,
AGENTS.md, every other in-progress change (completion/review/context/Exa).
No installs, commits, full-suite runs or delegation.

## Usage

```
agent-sync hub --serve                     # OS-assigned port, opens browser
agent-sync hub --all --serve --no-open     # every registered project
agent-sync hub --serve --port 8765         # fixed port; exit 1 if taken
```

Prints `AgentSync web hub (read-only): http://127.0.0.1:<port>/`; Ctrl+C
exits 0. Root selection (`--project`/`--all`/cwd), registry, dedupe by
normcased database path and per-project error isolation are reused unchanged.

## Browser contract (as implemented)

- `GET /`, `/app.css`, `/app.js` serve the fixed bundled files
  (`importlib.resources`, source tree or wheel) with correct Content-Type,
  restrictive CSP (`default-src 'none'; script-src/style-src/connect-src
  'self'; base-uri/form-action/frame-ancestors 'none'`), `nosniff`, no CORS.
  Missing asset → 404 `{"error": ...}`. No other path is ever looked up;
  paths are never unquoted (traversal → 404).
- `GET /api/overview` → `{"projects": [...]}`; each project has exactly
  `id, root, roots, db_status, error, revision, sessions, delegations,
  activity`. `id` is `sha256(normcase(database_path))[:16]` (opaque, stable;
  errored projects key on the root). Errored projects keep the same shape
  with `revision: null` (legacy semantics) and empty arrays. The document
  also carries `generated_at`, `stale_after_seconds`, `db_override`
  (additive top-level keys; `projects` is exactly the contract).
  Every section is bounded to **24 rows**: newest 24 sessions
  (`sessions_page`), newest 24 activity events, and delegations ranked
  live-lock-first then by latest report recency, truncated to 24. Reports
  come from the newest 24 `task_completed` events; reviews attach from the
  newest 24 `finding_reported` events (newest per delegation). Row
  structures, state values and honest labels are the existing hub ones
  (`started (lock held; may be queued)` is never "running"; verification is
  self-reported).
- `GET /api/history?project=<id>&kind=tasks|sessions|events&q=<text>&cursor=<opaque>&limit=25`
  → `{"items": [...], "next_cursor": ...}`. Keyset pagination only (never
  OFFSET): events/tasks cursor is the last `event_id`; sessions cursor is
  the last `(started_at, session_id)` pair. Cursor = base64url JSON
  `{"kind", "before"}`, bound to its kind (cross-kind or malformed → 400).
  `next_cursor` is null when a page is short; an exactly-full last page
  yields one extra empty page (standard keyset behavior). Default limit 25,
  cap 100. `q` (≤200 chars) is server-side bound/escaped LIKE over
  summary/details/system/references/changed_files (events, tasks) or
  session_id/agent/provider/model (sessions); blank `q` means no filter.
  - tasks: sanitized `Event.to_json()` dicts filtered to `task_completed`
    server-side; repeated reports preserved as separate rows; references
    carry `handoff:<rel>` and `delegation:<id>`. An optional `review` object
    is attached when a review bound to that exact report exists:
    `{event_id, completion_event_id, base, target, outcome}` (no
    `matches_latest_report` — the row *is* the reviewed report; the overview
    delegation review keeps its legacy shape including that flag).
  - sessions: rows contain the contract keys `session_id, agent, provider,
    model, started_at, ended_at` plus the existing hub labels
    (`agent_label`, `provider_host`, `state`, `last_activity`, `unseen`,
    `edit_count`, `cursor`, `notified`, `worktrees_touched`). Newest first.
  - events: sanitized `Event.to_json()` dicts, all types, newest first.
- Errors are `{"error": "message"}`: 400 malformed query/cursor/params,
  403 Host/Origin, 404 unknown route/project/asset, 405 non-GET
  (`Allow: GET`; HEAD gets no body), 503 unavailable/older/newer database
  (same messages as the overview, never created or migrated), 500
  unexpected, 414 over-long URI. Unknown query params are ignored;
  repeated keys are first-wins; query fields capped at 16.
- Safety: binds only `127.0.0.1`; Host must be `127.0.0.1`/localhost with
  the actual port (when present); a present Origin must equal
  `http://127.0.0.1:<port>` or `http://localhost:<port>` (`null` and foreign
  origins rejected). GET-only, no writes anywhere, no outbound calls, all
  SQL parameterized in `core`, agent text control-char-stripped and details
  truncated by the existing `_sanitize_event`.

## Overview refresh and caching

The overview is refreshed independently of event revision, as D29 requires:
session rows, delegation lock probes and the staleness cutoff are re-read on
**every** poll (register/end/acknowledge/track_edit and lock state change
without any event). Only event-derived rows (reports, reviews, activity)
are reused from a per-server cache while the revision is unchanged — events
are append-only (UPDATE/DELETE triggers), so the revision is a sound cache
key. No poll fetches all history: every read is a newest-N keyset/aggregate
query bounded by 24 rows (history pages by `limit` ≤ 100).

## Verification (actual results)

- `python -m pytest tests/test_hub_web.py tests/test_hub.py -q` →
  **84 passed** (31 new + 53 existing hub tests unmodified; legacy
  snapshot/JSON key sets, labels, registry, dedupe, read-only guarantees
  all intact).
- Focused regression for the other touched files:
  `python -m pytest tests/test_core.py tests/test_sessions.py
  tests/test_cli.py tests/test_installer.py::TestGuideAndAbbrev -q` →
  **134 passed** (includes the guide-parses-every-command test with the new
  `hub --serve` line). Full suite not run, per the task.
- Real-asset smoke (temp project, real 011B bundle): `/`, `/app.css`,
  `/app.js` → 200 with correct types, served verbatim (3893/9486/32082
  bytes); `/api/overview` project keys exactly the contract set.
- Read-only invariant tested over repeated overview+history requests:
  DB size/mtime/`user_version` unchanged; only `-shm`/`-wal` sidecars may
  appear; a missing database is never created.
- Two test-side fixes during development (aged-session staleness needed a
  pinned `now`; `next_before` is the last row's key) — no product-code
  failures remained.

## Limitations and unresolved issues

- **Bounded-window tradeoffs (deliberate, per the task's bound):**
  `report_count` counts reports within the newest-24-report window, and a
  review older than the newest 24 review events will not attach in the
  overview. History task rows look up their exact review per row
  (`events_referencing`, limit 1) — correct regardless of age, but each
  lookup is a bounded LIKE scan over `references` (no index exists; cost is
  page-sized, not history-sized). The session `unseen`/`edit_count`
  subqueries are the existing overview cost, now bounded to 24 rows.
- The row cache assumes the append-only triggers hold; a database corrupted
  externally *without* a revision change could serve cached event rows
  until the revision moves. The legacy snapshot path is unaffected.
- Lock-probe cadence is set by the browser poll interval (TASK-011B);
  PLAN-003 recommends ≥1 s so `completion.running`'s acquire loop is not
  starved. The server does not throttle.
- `--port 0` is the default (OS-assigned). A taken fixed port fails with
  exit 1 (`allow_reuse_address = False`, so no silent bind sharing on
  Windows).
- Lineage, `task_started` instrumentation and schema v5 (PLAN-003 W3/W4)
  are outside this task; nothing here implies a lock-held session is
  running or a report is verified.
- The frontend (011B) was integrated only at the HTTP boundary (assets
  served verbatim, contract shapes verified); browser behavior checks are
  the integrator's step.

Nothing in the architecture looks wrong: D29's recorded wording matches
this implementation (IPv4 loopback only, read-only, bounded history, live
status independent of revision, legacy contract preserved).
