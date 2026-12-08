# TASK-011C handoff — web hub defensive security review

Status: complete (review only; no source, tests, configuration or architecture
changed). Only this handoff was written.

- Task: `Docs/Tasks/TASK-011C-web-hub-security-review.md`
- Reviewed commit: `5adca7b3a95efbb4e36efcb56f2256dc47f08414`
  ("Add AgentSync web hub and delegation workflow")
- Authoritative requirement: Architecture **D29** (`Docs/Architecture.md:91`),
  plus `Docs/Tasks/TASK-011-web-hub.md` (and its 011A/011B split).
- Reviewed sources: `src/agent_sync/hub_web.py`, `hub.py`, `core.py`, `db.py`,
  the hub path in `cli.py`, `paths.py`, `locks.py`, `review.py`,
  `src/agent_sync/data/web/{index.html,app.js,app.css}`, and
  `tests/test_hub_web.py` / `tests/test_hub.py`.
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, Node v26.13.0.
- Method: static source review and path tracing; ran the focused test suites;
  `node --check` on the bundled JS; static greps for unsafe DOM sinks, external
  URLs and CORS/security headers; one in-process `sqlite3` language probe for
  the cursor finding (no service was contacted). No payloads, exploit steps,
  attack automation or live-service probing were performed.

## 1. Verdict

**No blocking security defects found.** The implementation matches D29 and
TASK-011 on the points that matter: it binds only `127.0.0.1`, serves a fixed
asset set and two read-only GET APIs, validates `Host` and a present `Origin`,
sets no CORS headers, sends a restrictive CSP plus `nosniff`, never takes a
filesystem path from browser input, opens every project database with SQLite
`mode=ro` (no create/migrate/writable fallback), bounds every page/section, and
renders all agent-authored text with `textContent`/`setAttribute` only (no
`innerHTML`, `eval` or external assets).

One low-severity robustness defect and several low-severity hardening /
resource concerns remain; none is exploitable through the shipped browser UI.
They are listed separately as **source-confirmed** vs **needs validation**.

| # | Severity | Class | Summary |
| --- | --- | --- | --- |
| F1 | Low | Robustness (source-confirmed) | A cursor whose decoded `before` integer exceeds SQLite's INTEGER range escapes the error handler (`OverflowError`), dropping that connection and printing a traceback; server stays up. |
| F2 | Low | Trust boundary (needs validation) | Loopback is not per-user: any local process/account can read `/api/overview` and all history; there is no token or auth. D29-compliant, but a deployment decision. |
| F3 | Low | Resource (source-confirmed) | `project_index`/`web_overview`/`history_page` re-resolve each project via `git rev-parse` subprocesses on every poll/request (≈2 per root per 5 s poll per tab). |
| F4 | Low | Resource (source-confirmed) | Server-side search is an unindexed leading-wildcard `LIKE`; returned rows are capped but scan cost grows with history. Per-task review lookup repeats this per row. |
| F5 | Low | Output size (source-confirmed) | Only `details` is truncated; `system`, `references`, `changed_files`, `invalidates` and `verification.tests_not_run` are uncapped in count/length, so one event can inflate a response/DOM. |
| F6 | Low | UI trust boundary (source-confirmed) | Sanitization strips C0/C1 control characters only; Unicode bidi/format characters survive into the DOM with no bidi isolation, allowing visual spoofing of agent text. |
| N1 | Nit | HTTP hygiene | Rejected methods / failed Host-Origin checks do not consume or close a request body while advertising HTTP/1.1 keep-alive. |
| N2 | Nit | Headers | No `Referrer-Policy`, `Cross-Origin-Resource-Policy`, `Cross-Origin-Opener-Policy` or `Permissions-Policy` (defence in depth only). |
| N3 | Nit | Error surface | Base-class 501/400 paths (e.g. `TRACE`) and the `HEAD` 405 omit CSP/`nosniff`; they carry no data. |
| N4 | Nit | Functional | `app.js` reads `project.database`, which `/api/overview` deliberately omits, so the database path is never shown. |

No issue at Critical/High/Medium was found. Details, evidence and remediation
follow.

## 2. Requirement compliance (D29 + TASK-011)

| Requirement | Verdict | Evidence |
| --- | --- | --- |
| IPv4 loopback only | Yes | `HubServer` binds `("127.0.0.1", port)` (`hub_web.py:338`); test asserts the bound address (`test_hub_web.py:520-521`). No `0.0.0.0`/IPv6 path. |
| Existing project selection and DB identity | Yes | `cli.py:840` reuses `hub.select_roots`; groups/dedupe via `_group_roots` (`hub.py:628-661`); ids derive from the normalized DB path (`hub.py:705-710`). |
| No outbound requests | Yes | No socket client, urllib, HTTP or LLM calls in the served modules. `webbrowser.open` (`hub_web.py:353-357`) launches a local browser and is optional; it is not a request made by the tool. |
| No create / migrate / write of a project DB | Yes | `db.connect_readonly` uses `as_uri() + "?mode=ro"` and refuses a missing file (`db.py:175-199`); schema mismatch is reported, not migrated (`hub.py:510-531`, `hub.py:929-933`). Test asserts size/mtime/`user_version` unchanged (`test_hub_web.py:692-721`). The only files SQLite may create are empty `-shm`/`-wal` sidecars (documented, test-allowed). |
| Legacy hub CLI and JSON contract kept | Yes | `--serve` is additive; dispatch preserves text/JSON/watch (`cli.py:829-870`); contract-key test (`test_hub_web.py:211-239`). |
| History reads bounded | Mostly | Section cap 24 (`hub.py:55`), page cap 100 (`core.py:72`), cursor 512, URI 4096, query fields 16, search 200. F4 notes scan cost is bounded by table size, not result size. |
| Live status independent of revision | Yes | Sessions, lock probes and staleness cutoff are re-read every poll; only event-derived rows are cached by revision (`hub.py:755-836`). Tests `test_overview_session_end_and_locks_refresh_without_events`, `test_overview_cache_reuses_event_rows_until_revision_moves`. |
| Fixed bundled assets; no arbitrary path lookup | Yes | Exact `ASSETS` map (`hub_web.py:48-52`, `201-208`); path is never unquoted (`hub_web.py:200`); traversal and encoded traversal return 404 (`test_hub_web.py:572-574`). |
| Host / foreign-Origin validation, no CORS | Yes | `_guard` (`hub_web.py:145-172`); no `Access-Control-*` emitted (grep); tests `test_hub_web.py:535-561, 579-586`. |
| Restrictive CSP, safe rendering | Yes | CSP `default-src 'none'; script-src/style-src/connect-src 'self'; base-uri/form-action/frame-ancestors 'none'` (`hub_web.py:43-47`); `h()` uses `textContent`/`setAttribute` (`app.js:41-64`); zero `innerHTML`/`eval`/external URLs (grep). |
| Malformed / unavailable / unknown handled cleanly | Yes | 400/403/404/405/503 mapping (`hub_web.py:238-322`); tests `test_hub_web.py:564-576, 617-660`. |
| Read-only browser UI; honest labels | Yes | GET-only routes; no write action in `app.js`; labels and the honesty footer (`index.html:84-90`) match `hub.py:61-71`. |
| Search, pagination, drill-down, evidence | Yes | Keyset cursors (`hub_web.py:74-110`, `core.py:580-700`); report/review/handoff rendering (`app.js:150-208, 302-312`); review is shown as a separate record. |
| Dedupe and per-project error isolation | Yes | `_group_roots` + per-project try/except (`hub.py:609-617, 827-831`); tests `test_overview_dedupes_shared_database`, `test_overview_error_project_has_same_shape`. |

## 3. Source-confirmed findings

### F1 — Low (robustness): an out-of-range `before` cursor escapes the error handler

- **Evidence:** `_decode_cursor` accepts any non-negative JSON integer
  (`hub_web.py:108-110`); `history_page` forwards it to
  `core.events_page`/`sessions_page`, which bind it directly into SQL
  (`core.py:616-618`, `683-686`). `sqlite3` raises `OverflowError` for an
  integer wider than the SQLite INTEGER range. `_api_history` catches
  `ValidationError`, `DatabaseError`/`sqlite3.Error`/`OSError`,
  `AgentSyncError` and `(ValueError, TypeError, KeyError)` — but not
  `OverflowError` (`hub_web.py:284-291`). `ThreadingMixIn.process_request_thread`
  then handles it, so the connection is dropped without a JSON body and a
  traceback is printed to the server's stderr; the server itself keeps running.
- **Why it matters:** only server-issued cursors are produced by the UI, so this
  is reachable only by a local caller that fabricates an opaque cursor. It is a
  robustness/log-noise gap, not a data-exposure or state-change primitive.
- **Confirmation:** the code path is direct; an in-process `sqlite3` probe
  (not sent to any server) confirms the exception type for an oversized bound
  integer. No payload was constructed against the service.
- **Remediation:** reject `before` outside `0 <= before <= 2**63 - 1` in
  `_decode_cursor` (raise `ValidationError` → 400), or add `OverflowError` to
  `_api_history`'s 400 mapping. Add a regression test asserting a 400 and a
  still-serving process.
- **Coverage gap:** `test_hub_web.py` covers malformed base64, cross-kind and
  negative/zero limits (`:642-660`) but not numeric range overflow.

### F2 — Low (trust boundary; needs validation): loopback is machine-wide, not user-scoped

- **Evidence:** the listener is loopback-only (`hub_web.py:338`) and `_guard`
  validates `Host`/`Origin` (`hub_web.py:145-172`), but there is no
  authentication or per-run secret. `/api/overview` returns every project's
  roots, session ids, provider/model, event summaries/details and delegation
  state to any caller; `/api/history` is reachable with an id taken from that
  response. A local process (or another OS user/account on a shared or
  sandboxed host) can therefore read all registered project data with an
  ordinary local request. Web-page cross-origin reads are blocked (no CORS,
  SOP, `nosniff`), and DNS rebinding is blocked by the `Host` allowlist; the
  exposure is local-process/local-user.
- **Status:** consistent with D29, which requires IPv4 loopback but not
  authentication. Whether it is acceptable is a deployment decision, so this is
  recorded as a concern rather than a defect.
- **Remediation (choose per threat model):** (a) document the single-user
  workstation assumption in README/Architecture; (b) preferably, generate a
  random per-run token, include it in the printed URL, and require it on
  `/api/*` (the bundled UI can attach it as a same-origin header); (c) keep the
  process short-lived. An auth token would also make accidental exposure to
  other local tooling less likely.
- **Coverage gap:** no test asserts the intended local trust model; tests only
  exercise network-origin rejection.

### F3 — Low (resource): repeated `git rev-parse` subprocesses per poll/request

- **Evidence:** `_group_roots` calls `database_path(root)` for every root
  (`hub.py:646-649`). `database_path` always calls `_main_worktree_root`, which
  runs `git rev-parse ...` as a subprocess (`paths.py:33-48, 51-91`). The web
  overview calls `_group_roots` (`hub.py:853`) and then `open_readonly` (which
  calls `database_path` again) per project (`hub.py:782`); every history request
  calls both `project_index` (`hub_web.py:265`, which groups again) and
  `history_page` → `open_readonly` (`hub.py:928`). With the 5 s browser poll
  (`app.js:13, 778-780`), that is roughly two `git` processes per project per
  poll per open tab, plus more for history.
- **Why it matters:** avoidable CPU/process churn (notably on Windows), thread
  occupancy up to the 10 s git timeout, and slower first paint with many
  registered projects. It is local and bounded per call, so severity is low.
- **Remediation:** the root set is fixed for the server's lifetime (`roots`
  captured at `HubServer.__init__`), so cache the resolved
  `{id, root, roots, database}` index on the server (and/or memoize
  `_main_worktree_root` per root) and reuse it for both endpoints; refresh only
  per-project DB state. Add a test that repeated requests do not re-resolve
  roots. Keep D29's live-status refresh intact.

### F4 — Low (resource): unindexed wildcard search scales with history

- **Evidence:** event search builds `%q%` `LIKE` clauses over `summary`,
  `details`, `system`, `"references"` and `changed_files` (`core.py:625-632`);
  session search does the same over four columns (`core.py:687-693`); the review
  lookup repeats a `LIKE` over `"references"` per task row (`hub.py:874-887`,
  `core.py:730-733`). There is no index on these text columns, so a page of 25
  can scan the whole table; the response size is bounded but the work is not.
- **Why it matters:** a local caller (or several tabs) can cause repeated full
  scans. No write or disclosure beyond the already-readable data.
- **Remediation:** consider SQLite FTS5 (a schema addition, outside this task),
  or at minimum document the cost and keep the page limit low. If schema changes
  are undesirable, leave as a documented limitation.

### F5 — Low (output size): event fields other than `details` are uncapped

- **Evidence:** `_sanitize_event` truncates `details` to 2000 characters
  (`hub.py:101-102`) but passes `system`, `changed_files`, `invalidates`,
  `references` and `verification.tests_not_run` through `_safe_text`
  item-by-item with no count or per-item length cap (`hub.py:96-119`). The
  publisher accepts arbitrary-length string lists (`models.py:93-96`) and an
  unbounded `system` (`models.py:199-203`). The overview returns up to 24 such
  events and the history page up to 100 (`hub.py:793-826, 956-976`), and
  `app.js` renders every list item and non-truncated `system` (`app.js:180-208,
  262-284`).
- **Why it matters:** a carelessly or maliciously large event (or a tampered
  local DB) can inflate a response and DOM, costing memory/CPU in the server and
  browser. It cannot inject markup (all text goes through `textContent`).
- **Remediation:** apply the same bound used for `details` to `system`, and cap
  list counts/per-item lengths in `_sanitize_event` (e.g. first N items, each
  ≤ 500 chars, with a “… [truncated]” marker). Add a test parallel to
  `test_server_agent_text_is_sanitized_in_json`.

### F6 — Low (UI trust boundary): Unicode bidi/format characters are not neutralized

- **Evidence:** `_CONTROL_RE` strips `\x00-\x1f` and `\x7f-\x9f` only
  (`hub.py:58, 79-83`). Agent-authored `summary`, `details`, `system`, task
  names and references reach the DOM as text (`app.js:49, 180-208, 239-284`),
  which prevents script execution, but `app.css` defines no `unicode-bidi`
  isolation and the HTML sets no `dir`/`bidi-override` policy. A right-to-left
  override or zero-width character can visually reorder or disguise report
  evidence. Server-issued state labels are constants and are not spoofable.
- **Why it matters:** a human reviewer could be misled about report content;
  this is a presentation-spoofing concern, not a code-execution one.
- **Remediation:** strip Unicode format characters
  (`unicodedata.category(ch)` starting with `C`, notably `Cf`) in `_safe_text`,
  and/or apply `unicode-bidi: plaintext`/`isolate` and `dir="auto"` to
  agent-content nodes. This echoes HUB-002 N2 but is more relevant in a browser.

## 4. Concerns needing validation / design limitations

1. **Local-machine trust model (F2).** Decide whether a same-host non-owner
   process reading all registered project data is acceptable; if not, add a
   per-run token. This is the only exposure that is not a hardening nit.
2. **Sidecar writes.** `mode=ro` still lets SQLite create empty `-shm`/`-wal`
   files in the project runtime directory when reading a WAL database
   (`db.py:180-199`). This does not write the database and is documented/tested,
   but it is the precise boundary of "no writes": a read-only project directory
   with pending WAL can fail as `busy`. Confirm this is acceptable for
   read-only checkouts.
3. **`localhost` vs `127.0.0.1`.** `localhost` is accepted in `Host`
   (`hub_web.py:42`) although the server binds only `127.0.0.1`. On systems
   where `localhost` resolves to `::1` first, a manually typed
   `http://localhost:<port>` may fail even though the printed URL
   (`127.0.0.1`) works. Not a security issue; a usability note.
4. **Overview report/review window.** The overview reads the newest 24
   `task_completed` and `finding_reported` events (`hub.py:793-823`), so a
   delegation whose latest report/review is older than 24 newer events can show
   "no report" or an unattached review even though the history tabs preserve it.
   The 011A handoff documents this bounded-window tradeoff; confirm it is the
   intended accuracy/latency tradeoff.
5. **Cache assumption.** The overview's per-server event cache is keyed only by
   revision (`hub.py:786-803`). It is sound while the append-only triggers hold;
   external tampering that changes rows without moving the revision can serve
   stale event rows until the next append. Already noted in the 011A handoff.
6. **Error text.** 5xx bodies return `str(exc)` (`hub_web.py:234, 287`), which
   may include absolute paths/SQLite wording. The same roots are already
   returned in `root`/`roots`, so this is path repetition rather than new data.
7. **Connection/resource ceilings.** `ThreadingHTTPServer` with daemon threads
   and `timeout = 30` (`hub_web.py:122, 325-333`) has no concurrent-connection
   or request-rate cap; each idle connection can occupy a thread for up to 30 s.
   Loopback-only makes this low risk; a bound would be defence in depth.
8. **Fixed-port restart.** `allow_reuse_address = False` (`hub_web.py:333`)
   intentionally fails loudly on a taken port; on POSIX a quick restart on a
   fixed port can hit `TIME_WAIT`. Intentional; worth a README note if users
   script restarts.
9. **Project count.** Every poll opens each registered project
   (`hub.py:855-865`); a very large registry makes polling proportional to the
   number of projects. No hard cap on registered roots. Local configuration.

## 5. Verified clean (best-effort coverage)

- **Loopback and origin:** binds `127.0.0.1`; `Host` must be
  `127.0.0.1`/`localhost` with the server port when a port is present; a
  present `Origin` must be the exact same-origin URL; `null` and foreign
  origins are rejected; no `Access-Control-*` header is emitted.
- **Route/path safety:** only `/`, `/app.css`, `/app.js`, `/api/overview` and
  `/api/history` are routed; the request path is never unquoted; unknown,
  encoded-traversal and missing-asset requests are clean JSON 404s; there is no
  directory listing or traceback in the response.
- **Request validation:** methods other than GET/HEAD are 405 with
  `Allow: GET`; `HEAD` is 405 (by design); malformed query strings, bad
  `kind`, missing `project`, unknown project ids, non-numeric/out-of-range
  `limit`, malformed base64 and cross-kind cursors are 400/404; duplicate query
  keys are first-wins and fields are capped at 16.
- **Read-only:** `mode=ro`; no `mkdir`/create/migrate/writable fallback;
  older/newer schema reported with database untouched; repeated
  overview+history requests leave DB size, mtime and `user_version` unchanged
  (only sidecars may appear); a missing DB is never created.
- **Data exposure to the browser:** project ids are opaque (`sha256[:16]`),
  browser-supplied ids are resolved through `project_index`, never treated as
  paths; the overview omits the database path; all SQL is parameterized;
  search wildcards are escaped (`core.py:115-121`).
- **UI:** zero `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`eval`/`new
  Function`; no external URLs in HTML/CSS/JS; no inline scripts or handlers; a
  project id, query and cursor are sent through `URLSearchParams`; handoff
  paths and references are inert text, not links; CSP `script-src 'self'` and
  `style-src 'self'` are satisfied by the bundle.
- **Honesty:** lock-held delegations are "may be queued", active sessions are
  "no end recorded", verification is always labelled self-reported, reviews are
  a separate record, and the footer repeats the limits.
- **Windows/POSIX:** `as_uri()` percent-encoding (spaces/non-ASCII) for the
  read-only open; `normcase` dedupe and worktree keys; `msvcrt` lock probing
  exercised by the suite here; `git` subprocess uses
  `CREATE_NO_WINDOW`; Ctrl+C exits 0; optional browser launch failures are
  swallowed; fixed-port bind failure is a clean error.

## 6. Test coverage gaps

- F1: no numeric-overflow cursor test (and no assertion that the server
  survives it).
- F3: no test that repeated `/api/overview` / `/api/history` requests avoid
  re-resolving roots or spawning `git`.
- F4: no cost/limit test for wildcard search over a large history.
- F5: no test for oversized `system`/`references`/`changed_files`/
  `tests_not_run` (only `details` is tested).
- F6: no bidi/format-character test.
- N1: no test with a request body on a rejected method or failed guard.
- No duplicate-`Host`, absolute-form request-target, or IPv6-literal `Host`
  tests (current behavior appears correct by inspection).
- No test for the 414 over-long-URI path, idle-connection timeout, or
  concurrent overview requests exercising the shared cache.
- The frontend has no automated tests (only `node --check` and static checks);
  live browser behavior (CSP enforcement, polling/disconnect, pagination) was
  not observed in this review.
- POSIX-only behavior was reasoned from shared stdlib code, not executed.

## 7. Tests and checks actually run

- `python -m pytest -q tests/test_hub_web.py` → **31 passed in 6.19 s**.
- `python -m pytest -q tests/test_hub.py` → **53 passed in 7.72 s**.
- `node --check src/agent_sync/data/web/app.js` → **passed**.
- Static grep over the three bundled assets: no `innerHTML`, `eval`,
  `new Function`, `http(s)://` URLs, or `url(...)` references.
- Static grep over `hub_web.py`: no `Access-Control-*`,
  `Referrer-Policy`, `Cross-Origin-*` or `Permissions-Policy` headers.
- In-process `sqlite3` check: binding an integer above the SQLite INTEGER
  range raises `OverflowError` (supporting F1; no server was contacted).

The full suite was not run (not required by the task) and no live browser or
running service was used.

## 8. Limitations of this review

- Static review plus focused tests; no fuzzing, live-service probing, browser
  automation or attack tooling, per the task's defensive constraints.
- Windows 11 / CPython 3.13.2 only; POSIX and non-x86 behavior are reasoned,
  not executed.
- Findings bind to commit `5adca7b`; the working tree additionally contained
  only this task file at review time.
- The review covers the web-hub surface named by the task, not the whole
  codebase; pre-existing HUB-002 findings (e.g. `hub.py`-level robustness) were
  not re-audited except where the web paths reuse that code.
- No third-party dependency review was needed: the runtime is standard library
  only.

## 9. Changed files

- `Docs/Handoffs/TASK-011C-web-hub-security-review.md` (this report) — only
  file written. No source, tests, configuration, README or Architecture changes
  were made.

## 10. Recommended follow-up order

1. **F1** — bound the decoded cursor integer (one small, testable change; closes
   the only source-confirmed defect).
2. **F2** — record the single-user loopback trust decision in README/Architecture
   (integrator-owned) or add a per-run token if untrusted local processes are in
   scope.
3. **F3** — cache the project index/database paths per server lifetime to remove
   per-poll `git` subprocesses.
4. **F5 / F6** — cap event field sizes and neutralize Unicode format characters.
5. **F4, N1–N4** — document or accept; optional hardening.

Nothing in Architecture D29 looked wrong against this implementation. The
architecture does not currently record the browser trust model (local-process
access, no authentication) or the search-cost bound; if the integrator wants
those recorded, that is an Architecture/README follow-up, not a code defect.