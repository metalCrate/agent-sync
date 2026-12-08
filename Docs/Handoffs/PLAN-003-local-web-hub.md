# PLAN-003 handoff: Local web hub

Status: complete (planning only).
Changed files: `Docs/Handoffs/PLAN-003-local-web-hub.md` (this file, new). No
code, tests, configuration, architecture or other files were modified; no
implementation, commits, agent launches or web research were performed.
Tests: none required by the task; none run. Every claim below was checked by
reading the cited source in this working tree (schema version 4,
`db.SCHEMA_VERSION`), including the uncommitted TASK-008/009/010 features.

---

## 1. Executive decision

Build the web hub as **`agent-sync hub --serve`**: a loopback-only
`http.server.ThreadingHTTPServer` bound to `127.0.0.1`, serving bundled plain
HTML/CSS/JS from package data (the `delegate._data_text` pattern), with a
read-only JSON API over the existing `hub.snapshot()` plus new bounded `core`
reads. The terminal hub, `--json` contract, registry and database/worktree
dedupe stay exactly as they are; the web page is one more consumer of the same
snapshot. The hub stays **read-only forever**: no write endpoints; user actions
are shown as the equivalent `agent-sync` command (PLAN-002 U5 recommendation).

This needs one architecture decision before code (section 8, D29): CLAUDE.md
says "no network", and PLAN-002 Q1 left loopback serving undecided. The task
brief authorizes planning a loopback server, so this plan assumes approval and
records the wording; it does not edit Architecture.md.

**Launch/routing options compared:**

| Option | Verdict |
| --- | --- |
| `hub --serve [--port N] [--no-open]` | **Chosen.** Reuses `hub.select_roots`, the registry, exit codes and `--project/--all` scoping; one command family; `--serve` is mutually exclusive with `--watch`/`--json` (usage error, exit 2). |
| New `agent-sync ui` command | Rejected: duplicates root selection, registry wiring and guide surface for no benefit. |
| Static HTML export (`hub --html`) | Not live; keep as a possible later offline complement, not the hub. |
| tkinter window | Rejected already in PLAN-002: Linux packaging/headless limits. |

Routing: server routes are few and static (`GET /`, `/app.css`, `/app.js`,
`/api/...`); all view routing is client-side **hash routing**
(`#/project/<key>/sessions`, `#/delegation/<id>`), so no history-API fallback
is needed and deep links work. Default port 0 (OS-assigned, printed and opened
via `webbrowser.open`); `--port N` requests a fixed port, failing with exit 1
if taken — never silently binding another interface.

## 2. User flows and layout

```
┌ AgentSync ─ projects ▾ ─ revision 13 ─ refreshed 2s ago ● ─────────────┐
│ Dashboard: one card per project (db_status badge, revision)            │
│  active 2 · stale? 1 · ended 4   delegations: 1 started (may be        │
│  queued), 2 reported (1 pass, 1 needs_changes)   [activity tail 5]     │
├ History: [sessions | delegations | events]  search… type ▾ author ▾    │
│  keyset-paginated table; row click → detail pane                       │
├ Detail (delegation 0123456789ab):                                      │
│  state: ended (lock released)   task: Docs/Tasks/TASK-009…             │
│  report [12] "…" — verified (self-reported claim)                      │
│  review: pass at aadf479… (event 14, matches latest report)            │
│  lineage: originator: not recorded · reported by session 43fd…         │
│           task file last claimed by session 7c1e… (event 9)            │
└────────────────────────────────────────────────────────────────────────┘
```

Flows: (1) open dashboard → see active work across registered projects;
(2) click a project → its sessions/delegations; (3) search history by text,
type, author session; (4) open a delegation → report tiers, review outcome,
lineage with evidence labels; (5) open a session → cursor/notified/unseen,
edits, worktrees touched, origin chain; (6) every pane offers copyable CLI
commands for actions (acknowledge, review packet, wait).

**States.** Loading: skeleton rows, never a blank page. Empty: per-project
"no sessions yet" / empty-registry onboarding naming `hub projects add DIR`.
Error: per-project cards for `missing | needs_migration | newer | busy |
error` with the same hints `hub.render_text` uses; a failed poll keeps the
last good snapshot and shows a "stale data, retrying" banner with its age.
**Accessibility:** semantic tables with scoped headers, native
buttons/links/inputs only (full keyboard use), visible focus, status text
never color-only, one `aria-live="polite"` region for refresh/error status
(not the tables), `prefers-reduced-motion`, rem sizing, stacked cards at
narrow widths. **Speed as history grows:** section 4.3.

## 3. Evidence audit (verified against the working tree)

### 3.1 Joinable reliably today

- **Report ↔ delegation:** `completion.finish` writes references
  `[task, handoff:<rel>, delegation:<id>]`; `hub._reports_by_delegation` /
  `hub._delegations` join on the 12-hex id; lock state via `hub._lock_state`
  (size-0 guard, then `locks.try_lock`, released immediately).
- **Review ↔ report ↔ delegation:** `review.list_reviews` /
  `_review_from_event` parse `review:`, `reviewed-base:`, `reviewed-head:`,
  `review-outcome:`, `completion-event:`; `hub._project_snapshot` attaches
  `delegation["review"]` with `matches_latest_report`.
- **Report author → session row:** `events.author_session_id`
  (`core.publish_event`, D8). This proves *who reported*, never who launched.
- **Main session ↔ project:** for each registered root, `main_session.load`
  reads `~/.agent-sync/sessions/<sha256(normcase(project))[:16]>.json`
  (`main_session._store`); entries `{id, model, permission_mode, effort}`
  join by exact `id` to `sessions` rows. Bounded to `_KEEP = 10`; entries
  carry no timestamp, no project field (`on_session_start` pops it) and no
  parent link.
- **Task-producing session (a claim join):** events whose `changed_files`
  name a task path, and the `claims` table (`core.publish_event`, D15),
  identify which session last claimed the task file. Label it "task file
  last claimed by session S (event N)" — a claim, not authorship proof.
- **Session activity/worktrees:** `core.session_overview` (one statement,
  no O(sessions) loop) and `core.session_worktrees` (from `edits`, partial).

### 3.2 Missing from historical records

- **No `task_started` ever published.** It is a valid type
  (`models.EVENT_TYPES`) but `delegate.prepare`/`launch`/`run_here` persist
  nothing except the lock file; `launch` returns pid/model/task only to
  stdout. A window that dies before `finish` leaves `task: ?` in the hub.
- **No originating session anywhere.** The delegating shell has
  `AGENT_SYNC_SESSION` (written by `hooks._write_env_file`), but
  `delegate.run` never reads it. The MCP `delegate` schema
  (`mcp_server.TOOLS`) has no originator parameter, and `config_snippet`
  does not forward `AGENT_SYNC_SESSION`.
- **No session columns** for delegation, task, origin or worktree
  (`db._M1`, `db._M4`). `hooks._task_context` reads `AGENT_SYNC_TASK` /
  `AGENT_SYNC_DELEGATION` for injection but persists nothing.
- **No clear/resume/fork links.** `main_session.on_session_start` remembers
  the new id on `clear`/`resume` but never records old→new; other sources
  (e.g. a fork) are ignored. Store order is not evidence and must not be
  used as such.
- **In-session helpers** (subagents, tool-side sessions) produce no rows and
  no evidence; they are "not recorded", never invented.
- **Non-AgentSync projects:** `delegate.prepare` sets `delegation = None`
  without `.agent-sync/config.json` — no lock, no id, unjoinable.
- Slots carry no holder identity (`locks._take_slot`; empty slot files);
  queue position is unobservable. Events carry no worktree column.

### 3.3 Four distinct relationships, four labels

1. **Parent delegation** — originator session → delegation id → delegated
   session. Today only the last edge exists (report author). Originator:
   "not recorded" until W3.
2. **Main-session clear/resume/fork** — old session id → new session id.
   Nothing durable today; W4 records it. Never infer from store order,
   timestamps, model names or shared worktrees.
3. **Task-producing session** — the session that claimed the task file
   (3.1). Joinable today, labeled as a claim.
4. **In-session helpers** — no identity stored; show "not recorded".

**If no originating session was supplied** (MCP launch, plain terminal,
pre-instrumentation history): `task_started` is still published with author
`unknown` and no `origin-session:` reference; the UI shows "originator: not
recorded (launched via MCP, a terminal, or before instrumentation)". The
report author remains the delegated session. No fallback guesses.

## 4. Architecture and data/API contracts

### 4.1 Server (`src/agent_sync/ui_server.py`, new)

Stdlib only. Bind `127.0.0.1` exclusively; validate the `Host` header against
`127.0.0.1`/`localhost` + the actual port (anti-DNS-rebinding), else 403.
GET-only; other methods 405. No CORS headers. Assets loaded via
`importlib.resources` from `src/agent_sync/data/web/`; responses carry
`Content-Security-Policy: default-src 'none'; script-src 'self';
style-src 'self'; connect-src 'self'`. All agent-authored text reaches the
DOM through `textContent` (never `innerHTML`), on top of the existing
`hub._safe_text` C0/C1 stripping; JSON embedded in HTML escapes `<`.
No outbound calls, no key values in any response (mirror the
`model_list` tests). Ctrl+C exits 0 like `--watch`; daemon threads; the
server never writes to a project — registry actions stay CLI-only.

### 4.2 API (all read-only, project key = `sha256(normcase(database_path))[:16]`)

- `GET /api/snapshot` → the existing `hub.snapshot()` document,
  **byte-compatible key sets** (see 4.4). `?activity_limit=N` bounded.
- `GET /api/revision` → `{revision, generated_at}` per project; the client
  polls this (≥1 s cadence, matching lock-probe courtesy) and refetches the
  snapshot only when a revision moves.
- `GET /api/events?project=&before=<event_id>&limit=&type=&author_session=`
  → new `core.events_page`: `WHERE event_id < ? [AND type=?] [AND
  author_session_id=?] ORDER BY event_id DESC LIMIT ?` — keyset pagination,
  never OFFSET, never a full-history fetch.
- `GET /api/lineage?project=&delegation=<id>` (or `&session=<id>`) → edges
  with an `evidence` field each: `task_started event N`, `report event N`,
  `session row`, `main-session store`, `claim event N`, or `not_recorded`.
  Lineage lives **here**, not in the snapshot document.

### 4.3 Performance

One `BEGIN`-pinned read snapshot per refresh (`db.connect_readonly` already
does this). Server-side SQL filtering; `events_author_session` index exists
(`db._M1`); add `CREATE INDEX events_type ON events(type, event_id)` in the
v5 migration so type filters and `events_of_type` stop scanning. Client
renders only the current page (≤100 rows) and caps the timeline DOM; search
debounced ≥250 ms; revision short-circuit makes idle polling O(1).

### 4.4 Compatibility

`hub --json` and `hub.snapshot()` keep every existing key and value;
`tests/test_hub.py:428` asserts an exact delegation key set, so **no new
keys are added to snapshot entries** — lineage is a separate endpoint.
New `core` reads are pure SELECTs (the HUB-001 Q4 resolution: core is the
only API; `hub.py`/`ui_server.py` contain no SQL). Registry, dedupe by
normcased `database_path`, `AGENT_SYNC_DB` handling and per-project error
isolation are reused unchanged.

### 4.5 Lineage instrumentation (incremental, gated on D30)

**W3 — no schema change.** `delegate.run_here` publishes `task_started`
*after the slot is acquired, immediately before `_run_claude`* — never in
`prepare`/`launch` (PLAN-002 C10: those run for validations and POSIX
dry-runs). References: `[task_rel, delegation:<id>]` plus
`origin-session:<sid>` only when `AGENT_SYNC_SESSION` is present **and**
`core.session_exists(sid)` in this database (a `--project` launch from
another project's session must not reference a foreign row). `details` is a
JSON *string* (`models.validate_event`): model, provider name, launcher
(`cli`/`mcp`/`here`). Author is always `unknown` with idempotency key
`task-started:<id>`: a stable author makes D5 retries safe and avoids
`ConflictError` when the originator differs between attempts; origin is a
reference, not an authorship claim (D8). MCP and plain-terminal launches
simply omit the reference (3.3).

**W4 — schema v5 (`db._M5`, atomic, D3).** `ALTER TABLE sessions ADD
COLUMN delegation_id TEXT, task TEXT, origin_session_id TEXT, worktree
TEXT`; `hooks._start_flow` persists `AGENT_SYNC_DELEGATION`/`AGENT_SYNC_TASK`
(validated by `hooks._task_rel_path`) and `detection.worktree_key(root)` at
SessionStart. `main_session.on_session_start` gains the old→new link: the
previous remembered id is known before `remember` replaces it; write
`session_links(parent_session_id, child_session_id, kind, timestamp)` in the
same hook transaction (`kind` = `clear`/`resume`; other sources recorded
only if Claude emits them — fork handling is an open decision). Legacy rows
keep NULL columns; the hub reports `needs_migration` on v4 databases exactly
as today and never migrates. Durable keys: delegation 12-hex, `event_id`,
`session_id` as an ephemeral handle (C4); tasks remain paths, renames shown
as broken joins, never repaired by guessing.

## 5. Milestones

- **W1 — read-only web shell** (gated on D29): `ui_server.py`, bundled page,
  dashboard + session/delegation tables from the existing snapshot,
  revision polling, safety and escaping tests. No schema change.
- **W2 — history at scale**: `core.events_page` + filtered reads, keyset
  pagination, timeline and search views, empty/loading/error states,
  accessibility pass, 10k-event performance tests.
- **W3 — launch lineage** (gated on D30): `task_started` at real start,
  origin reference, `/api/lineage`, evidence/fallback labels, legacy tests.
- **W4 — session origin persistence**: v5 migration, hook-persisted
  delegation/task/worktree, clear/resume links, fork decision, additive
  lineage data; migration and compatibility tests.

## 6. Acceptance tests (concrete)

1. Socket bound to `127.0.0.1` only; `POST /api/snapshot` → 405;
   `Host: evil.example` → 403; no response contains an injected fake key
   value; no outbound `socket.connect` (monkeypatched to raise).
2. Read-only invariants: after serving snapshots, `user_version`, DB
   size/mtime and the runtime file set are unchanged (only the documented
   `-shm`/`-wal` sidecars); missing DB never created; v4 DB after a v5
   upgrade → `needs_migration`, untouched; newer DB → `newer`, untouched.
3. A writer holding `BEGIN IMMEDIATE` never blocks a poll beyond
   `busy_timeout`; a corrupted event row yields a per-project `error`,
   other projects still render (HUB-002 F2 class).
4. `<script>` and `\x1b[31m` in summaries/paths are inert in the DOM
   (`textContent`) and absent from raw HTML; non-ASCII survives; long
   details truncated.
5. With 10,000 events, `/api/events?before=&limit=50` returns the correct
   window; `EXPLAIN QUERY PLAN` shows PK/index use, no full scan; type
   filter uses `events_type` after v5.
6. `delegate --here` (real `completion.running` + slot) publishes exactly
   one `task_started`; a retry with the same id is idempotent (D5);
   `prepare`/`launch` and POSIX command-printing publish nothing; a window
   killed before `finish` shows task + "ended without report".
7. MCP-shaped launch (no `AGENT_SYNC_SESSION`) → no `origin-session:`
   reference; UI shows "originator: not recorded"; a `--project` launch
   whose originator session lives in another database omits the reference.
8. Legacy report without `task_started` → lineage edges labeled
   `not_recorded`; no timestamp/model/worktree-based inference anywhere
   (assert with adversarial fixtures: same model, adjacent timestamps,
   shared worktree → still "not recorded").
9. v5 migration preserves all rows; old sessions have NULL origin columns;
   clear/resume produces one `session_links` row with the correct parent.
10. Spaces/non-ASCII project paths, BOM registry, Windows normcase dedupe;
    Ctrl+C during serve exits 0; `--serve` with `--watch`/`--json` exits 2.
11. `hub --json` output key sets unchanged (existing exact-set tests keep
    passing unmodified).

## 7. Risks

- **Loopback is reachable by any local process.** Read-only + Host
  validation is the mitigation; a write endpoint would need the PLAN-002
  Q2 token design and is deliberately out of scope.
- **Origin is a convention, not proof** (D8): any local process can set
  `AGENT_SYNC_SESSION`. Label origins "recorded", never "verified".
- **Idempotency/author conflicts** (C10) if `task_started` ever switches
  author; the stable-`unknown` rule must be tested, not assumed.
- **Polling load** on big databases; mitigated by revision short-circuit,
  keyset pages and the pinned read snapshot. Lock probes must keep the
  ≥1 s cadence so `completion.running`'s 0.05 s acquire loop is not starved.
- **v5 migration** touches every worktree's shared database; D3 atomicity
  and newer-DB refusal are the guard; the hub must keep reporting, not
  migrating.
- **Windows specifics:** `webbrowser.open` quirks, percent-encoded paths in
  URLs, console Ctrl+C handling, `ThreadingHTTPServer` daemon shutdown.
- **Scope creep** toward actions/acceptance in the UI; the read-only rule
  and D10 (user-only acceptance) stay untouched.

## 8. Open decisions (flagged, not changed)

- **D29 (blocks W1):** does "no network or LLM calls anywhere in the tool"
  permit a `127.0.0.1`-bound server with no outbound calls? Suggested
  wording: "A local web hub may serve bundled assets and read-only JSON on
  loopback only; it makes no outbound requests and never writes to a
  project." Also add `hub.py`/`ui_server.py` rows to the module table
  (HUB-002 O1).
- **D30 (blocks W3/W4; PLAN-002 Q3):** may `delegate` publish `task_started`
  at real start with an `origin-session:` reference, and may schema v5 add
  session origin columns, `session_links` and `events_type`?
- **Fork/compact semantics:** which Claude SessionStart sources count as
  lineage transitions; is `compact` a link or the same session?
- **Port policy:** ephemeral default vs a fixed default with fallback.
- **Task identity:** remain path-based (rename-fragile, honest) or adopt a
  durable task-id convention later.
- Whether a static HTML export remains worth adding as an offline
  complement once the server exists.

Nothing in the current architecture looks wrong; these are the extensions
the web hub needs, and W1 is designed to need only D29.
