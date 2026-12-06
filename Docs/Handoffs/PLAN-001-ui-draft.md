# PLAN-001 handoff: AgentSync UI draft

Status: complete (planning only).
Changed files: `Docs/Handoffs/PLAN-001-ui-draft.md` (this file, new). No code,
tests, configuration, architecture or other files were modified.
Tests: none required by the task; none run. All claims below were checked by
reading the cited source in this working tree (schema version 4,
`db.SCHEMA_VERSION`).

---

## 1. Recommended UI surface and tradeoffs

**Recommendation: a loopback-only local web app (`agent-sync ui`) as the
target surface, delivered incrementally behind a read-only terminal hub
(`agent-sync hub`) that ships first and needs no architecture change.**
The web app requires one new architecture decision (section 7, Q1) because
`README.md` and D24 say "no network"; a server bound to `127.0.0.1` makes no
external calls, but the wording must be settled by the user/architecture, not
by this plan.

| Surface | Pros | Cons |
| --- | --- | --- |
| Terminal hub (`agent-sync hub`, stdlib only) | Zero architecture risk; works in the same terminal as `start`; no server, no ports; trivially read-only | Cramped for tables + filters + detail panes; no curses in the Windows stdlib — needs `msvcrt`/`ctypes` VT handling on Windows and `termios`/`tty` on POSIX; weak at multi-project overview |
| Loopback web app (`http.server` bound to `127.0.0.1`, page shipped as package data like `delegate._data_text`) | Real hub layout: sortable tables, filters, detail panes, several projects at once; stdlib only; polling JSON endpoints map 1:1 onto existing `core.AgentSync` read methods | Needs the "no network" decision (Q1); a local HTTP endpoint is reachable by *any* local process, so user-privileged actions need a token design (Q2, section 5.5); more code to keep Windows-safe |
| Static snapshot export (`agent-sync hub --json` / HTML report) | Cheapest; no server; diffable, shareable | Not live; no interaction; a hub that must be re-run manually is not a hub |

Rationale: the objective is a *hub* — active agents, tasks, activity and
knowledge side by side. That is a table-and-detail-pane shape, which the
terminal does poorly. But the terminal hub is a strict subset of the same
read-only snapshot model, so milestone U1 builds the data layer and a usable
fallback; U2 adds the web surface only if Q1 is approved. If Q1 is rejected,
U1 remains the product and U2 is dropped without rework.

Runtime constraints honored by the design: Python 3.11+ stdlib only
(`http.server`, `json`, `sqlite3`, `msvcrt`/`termios`, `ctypes`), Windows and
POSIX, no outbound network, no LLM calls. The UI is a *reader* of local state;
it never scans, detects or publishes on its own (section 5.1).

---

## 2. What is observable today (verified against code)

### 2.1 Agent/session state — observable

- `core.AgentSync.status()` (`core.py`) returns `Status(revision, sessions)`;
  each `SessionStatus` (`models.py`) carries `session_id, agent, provider,
  model, cursor, started_at, ended_at` plus `unseen` (events past the cursor
  not authored by the session, D7). This is the hub's agent table, already
  exposed as `agent-sync status --json` (`cli._dispatch`).
- `sessions.notified` and `sessions.stop_reminded` columns (`db._M4`);
  `core.mark_notified`, `core.get_unnotified_updates` (D21). "Shown" vs
  "reviewed" is distinguishable: cursor = reviewed, notified = shown.
- Tracked unpublished edits per session: `core.count_edits`, table `edits`
  (`db._M4`) with `worktree, path, display_path, digest, session_id,
  updated_at`. `core.stale_edit_sessions(max_age_seconds=7200)` lists sessions
  whose newest edit is older than the cutoff.
- Identity: `hooks._identity` derives provider from `ANTHROPIC_BASE_URL`
  hostname (else `"anthropic"`) and model from the hook payload or
  `ANTHROPIC_MODEL`; `core.ensure_session` keeps the original agent label.
  Authorship on events is derived, never claimed (D8, `core.publish_event`).

### 2.2 Agent/session state — NOT observable today

- **Process liveness.** `ended_at` is set only by `core.end_session`, called
  from `hooks._session_end` (SessionEnd hook) or `agent-sync session end`.
  A killed window leaves `ended_at NULL` forever; there is no heartbeat
  column and no PID stored for sessions. "active" in `status` means "no end
  recorded", not "running". `stale_edit_sessions` only covers sessions that
  have tracked edits. Indirect hints that exist: timestamps in
  `.agent-sync/runtime/hooks.log` (`hooks._log`, sanitized, ≤1 MB), the
  `notified` value, and `edits.updated_at`.
- **Main-session → project mapping.** `main_session._store` names the file
  `sha256(normcase(project))[:16].json` under `~/.agent-sync/sessions`;
  entries hold only `id, model, permission_mode, effort`
  (`main_session.remember`, `_valid`). `on_session_start` explicitly pops
  `project` before storing. The hash is one-way: given the store alone you
  cannot recover which project a session belongs to. `main_session.load`
  works only when you already know the project path.
- **Queue position.** A session waiting for a provider slot holds nothing
  (`locks.slot` calls `on_wait` and polls `_take_slot`); the wait is printed
  in its own window only (`delegate._session_slot.on_wait`). No queue is
  observable from outside.
- **Current activity** (which tool/command an agent is running) is not
  stored anywhere; hooks.log deliberately excludes prompts and commands
  (`hooks._log`).

### 2.3 Task and delegation state — observable

- **Delegation liveness via file locks** (D25): `completion._lock_path` →
  `<db parent>/delegations/<12-hex-id>.lock` (i.e.
  `.agent-sync/runtime/delegations/` in the *main* worktree, shared by all
  worktrees via `paths.database_path`). `completion._has_ended` gives three
  states: file missing or size 0 → not started yet; non-empty and lock
  acquirable → ended; non-empty and locked → running (a waiter may hold it
  for an instant). `completion.running` writes `b"started"` only after it
  takes the lock. `completion.wait` returns `finished | ended | not_started
  | timeout`; `START_GRACE = 60` s applies to `not_started` on Windows only;
  CLI default timeout 240 minutes (`cli._build_parser`, `p_wait`).
  **The hub can enumerate `runtime/delegations/*.lock` and probe each with
  `locks.try_lock` to list running/ended/not-started delegations without any
  new code in the core.**
- **Reports:** `completion.finish` publishes `task_completed` with
  `references = [task_rel, "delegation:<id>"]` and **no verification field**.
  The hub joins reports to delegations by scanning events for that reference
  (`core.get_events`).
- **Task lifecycle events:** `task_started` and `task_completed` are
  publishable types (`models.EVENT_TYPES`), but nothing publishes
  `task_started` automatically — `delegate.prepare`/`launch` persist nothing
  about a delegation except the lock file. `launch()` returns `pid`, model,
  task, project, delegation id, but only prints them (`delegate.run`).
- **Verification claims:** `models.VERIFICATION_STATUSES = (unverified,
  partially_verified, verified, failed)` with `tests_passed/failed/not_run`
  (`models._validate_verification`) — self-reported by the publisher.
- **Knowledge acceptance:** only the user may set `accepted`
  (`knowledge._check_permissions`, D10); `cli` requires `--as-user` for
  `knowledge accept` and `import`.

### 2.4 Task state — NOT observable today

- **No task entity.** Tasks are Markdown files under `Docs/Tasks/` by
  convention (CLAUDE.md), not rows. There is no task table in `db.MIGRATIONS`
  (tables: `sessions, events, baselines, claims, knowledge_revisions,
  edits`). The only task identifier is the project-relative file path;
  renaming a task file silently breaks every join.
- **No durable delegation → task/model/project record.** Before `finish`
  runs, a delegation id exists only as a lock filename; the task path and
  model live in the delegated process's environment
  (`completion.ID_ENV`, `TASK_ENV`, set in `delegate.run_here`). If the
  window dies without reporting, the hub can see "a delegation ended" but
  cannot say which task or model it was. If the project has no
  `.agent-sync/config.json`, `delegate.prepare` sets `delegation = None` and
  there is not even a lock file.
- **No assigned/in-progress/blocked/accepted task states.** "In progress"
  can only be inferred (lock held, or `task_started` without matching
  `task_completed`); "accepted" does not exist for tasks at all (D10
  acceptance is a knowledge-record status).
- **Handoff files** (`Docs/Handoffs/`) are a convention; nothing indexes them.

### 2.5 Project activity — observable

- Append-only event feed: `core.get_events(since, limit)`; revision =
  `MAX(event_id)` (D4, `core._revision`). Filters available in SQL today:
  by id range only; type/author/system/priority filtering would be done in
  the UI layer over `Event.to_json()` (fields in `models.Event`).
- Detection: `detection.detect_changes` produces one
  `external_change_detected` event with counts and optional HEAD/branch move
  in `details` (`detection._build_event`, ≤200 listed files).
  `DetectionResult.unreadable` (locked files, D14) is **returned, not
  persisted** — the hub cannot show last scan's unreadable paths without
  running a scan (a write; section 5.1).
- Known worktrees: `SELECT worktree FROM baselines` (`db._M2`,
  `detection.worktree_key` = normcased resolved root) enumerates every
  worktree that has ever been scanned — a ready-made worktree list.

### 2.6 Knowledge — observable

Everything the knowledge view needs exists:
`core.list_knowledge(status, category, system, include_inactive)`,
`core.search_knowledge` (case-insensitive AND), `core.get_knowledge`,
`core.knowledge_history` (append-only revisions, D16), `core.list_conflicts`
(D17 pairs), and derived `disputed_by` / `review_reasons` with the triggering
`event_id` (`knowledge._Derived.record`, D18). Hand-written files
`.agent-sync/knowledge/{project,constraints,open-questions}.md` are read by
`hooks._snapshot_data`; `core.export_knowledge` writes
`.agent-sync/export/records.json` (a write action, D16).

### 2.7 Provider capacity — observable

- `delegate.model_list()` returns per-model `provider, key_env, key_set
  (bool), max_sessions, default` — never a key value. `key_set` uses
  `delegate.find_key` (env, then Windows registry user environment).
- Slot occupancy: `delegate._session_slot` →
  `locks.slot(~/.agent-sync/slots/sha256(provider_name)[:16], limit)`.
  `locks._take_slot` counts locked `*.slot` files under a `gate` lock.
  The hub can map hash → provider by hashing the names from
  `delegate.load_providers()`, then count locked slot files to show
  "2/3 qwencloud sessions in use" **across all projects**, without any
  project registry. Slot files are empty (`open(path, "ab+")`, no write):
  occupancy is observable, **attribution (which session/project holds a
  slot) is not**.

### 2.8 Cross-project discovery — missing

There is no project registry anywhere. `paths.find_root` walks up from one
start directory; `~/.agent-sync/sessions` filenames are one-way hashes
(section 2.2); slot dirs are hashed provider names, not projects. A
multi-project hub cannot enumerate projects from existing state. Proposal
in section 6 (U2): a user-level `~/.agent-sync/ui-projects.json` list of
roots, explicitly added by the user — never a project-level file, mirroring
the D24 rationale (a cloned repository must not steer the tool).

---

## 3. View sketches

Data sources named per pane; all are read-only calls unless marked (U3).

### 3.1 Hub (main view)

```
┌ AgentSync ─ project: agent-sync (main worktree) ─ revision 8 ────────────┐
│ Providers: qwencloud 2/3 in use · anthropic (no limit)   [keys: set ✓]   │
├ Agents ──────────────────────────────────────────────────────────────────┤
│ ● 43fd15c3…  qwen4-max   active*   cursor 6  unseen 2  edits 0           │
│ ◐ 7c1ea430…  opus        ended     cursor 8  unseen 0  edits 0           │
│ ○ a1b2c3d4…  sonnet      stale?    cursor 3  unseen 5  edits 2 (2h old)  │
│   * active = no end recorded; liveness not proven (see 5.2)              │
├ Delegations ─────────────────────────────────────────────────────────────┤
│ ▶ 0123456789ab  running   task ? (no report yet)      [wait]             │
│ ✓ fedcba987654  reported  TASK-007 · event 4 · unverified → review       │
│ ✗ 998877665544  ended without report                  → inspect changes  │
├ Tasks (Docs/Tasks/*.md joined with events) ──────────────────────────────┤
│ TASK-007  reported (event 4)   handoff ✓   acceptance: none              │
│ PLAN-001  in progress? (delegation running)   handoff ✗                  │
├ Activity (latest 5) ─────────────────────────────────────────────────────┤
│ [8] external_change_detected  external  2 files changed without event    │
│ [7] implementation_changed    agent:deepseek…  SMOKE-001 handoff         │
└──────────────────────────────────────────────────────────────────────────┘
```

Sources: agents = `core.status()` + `core.count_edits` +
`core.stale_edit_sessions`; providers = `delegate.model_list()` + slot-file
probe (2.7); delegations = `runtime/delegations/*.lock` probe
(`completion._has_ended` semantics) joined with `task_completed` events by
`delegation:<id>` reference; tasks = directory listing of `Docs/Tasks/` +
event join (2.4 gaps shown honestly as "?"); activity = `core.get_events`.

### 3.2 Task detail

```
┌ TASK-007-codex-mcp.md ───────────────────────────────────────────────────┐
│ Spec: <rendered Markdown of the task file>                               │
│ Lifecycle: task_started (— none published) → task_completed event 4      │
│ Delegation: fedcba987654 · model (unknown until report, 2.4) · ended     │
│ Report: "TASK-007 done … 805 passed"  verification: none (finish sets    │
│         no verification field)   → badge: REPORTED, NOT VERIFIED         │
│ Handoff: Docs/Handoffs/TASK-007.md ✓ (convention, not indexed)           │
│ Changed files: src/agent_sync/mcp_server.py, tests/test_mcp.py, …        │
│ Acceptance: none — user action (U3): accept → user-authored event or     │
│         knowledge record referencing this task (5.5)                     │
└──────────────────────────────────────────────────────────────────────────┘
```

Sources: task file text; `core.get_events` filtered where `references` or
`changed_files` contain the task path; delegation lock state; handoff file
existence check. Renamed-task fragility is displayed, not hidden (2.4).

### 3.3 Project activity

```
┌ Activity ─ project ▾ · worktree ▾ · type ▾ · author ▾ · since N ─────────┐
│ [8] 2026-12-07T… external_change_detected (external)                     │
│     2 files changed without a published event · details: {added:0,…}     │
│     ⚠ worktree not recorded on events (gap, 5.3)                         │
│ [7] implementation_changed (agent:deepseek…, provider qwencloud)         │
│     files: Docs/Handoffs/SMOKE-001.md  verification: unverified          │
│ [4] task_completed (agent:claude-sonnet-5-5)  refs: delegation:fedcba…   │
│ …                                                                        │
│ Side panel: selected event JSON (models.Event.to_json), links to         │
│ knowledge records whose files/invalidates match (knowledge._Derived).    │
└──────────────────────────────────────────────────────────────────────────┘
```

Sources: `core.get_events(since, limit)`; filters applied in the UI layer;
worktree list from `baselines` (2.5). The feed never triggers `detect` —
a "run agent-sync detect" hint is shown instead (5.1).

### 3.4 Knowledge

```
┌ Knowledge ─ status ▾ category ▾ system ▾ [search…] □ include inactive ───┐
│ arch.decoder  r3 (accepted)  decision                                    │
│ ui.surface    r1 (proposed)  [needs review: files_changed (event 8)]     │
│ scanner.locks r2 (verified)  [disputed by scanner.races]                 │
├ Detail ──────────────────────────────────────────────────────────────────┤
│ statement / rationale / evidence / files / contradicts / superseded_by   │
│ author + timestamp + event_id · history (r1…r3, knowledge_history)       │
│ review reasons with triggering event ids (D18)                           │
│ [Accept (user, U3)]  [Export (U3, writes records.json)]                  │
├ Conflicts (core.list_conflicts): a.id ↔ b.id, both statements ───────────┤
├ Hand-written files: project.md / constraints.md / open-questions.md      │
│ (read-only text, hooks._snapshot_data sources)                           │
└──────────────────────────────────────────────────────────────────────────┘
```

Sources: `core.list_knowledge`, `search_knowledge`, `get_knowledge`,
`knowledge_history`, `list_conflicts`. Accept/import stay user-only (D10,
`knowledge._check_permissions`); the UI must render `accepted` visually
distinct from `verified` — verified is still an agent claim (5.5).

---

## 4. Incremental rollout

Each milestone is a future task with its own spec and handoff; none is
implemented by PLAN-001.

### U1 — read-only snapshot + terminal hub (no architecture change)

- New `src/agent_sync/hub.py`: one `snapshot(root) -> dict` assembling
  revision/sessions (`core.status`), recent events (`core.get_events`),
  knowledge (`core.list_knowledge`), delegation lock states, slot occupancy,
  main-session entries for *known* projects (`main_session.load`), worktree
  list (`baselines`). Pure reads; no `detect_changes`, no
  `publish_unpublished_edits`, no `acknowledge`, no export.
- `cli.py`: `agent-sync hub [--json] [--project DIR]`; text mode renders
  section 3.1 as a refreshing table (`msvcrt.kbhit/getch` on Windows,
  `termios/tty/select` on POSIX; quit on `q`). `--json` prints the snapshot
  once (the static-export surface).
- Reuses `cli.main` error handling (exit 3 not initialized, 2 usage, 1
  error) and UTF-8 output (D12).
- Milestone tests (`tests/test_hub.py`): snapshot after a scripted
  publish/finish flow contains the report joined by `delegation:<id>`;
  rendering creates **no** new events and leaves `PRAGMA user_version`
  unchanged; delegation probe distinguishes not-started/running/ended using
  real `completion.running` locks; project path with spaces and non-ASCII;
  `config.json` with a UTF-8 BOM (D12); newer database refused untouched
  (`db.migrate`, D3); missing project → exit 3.

### U2 — loopback web UI (gated on Q1) + explicit project registry

- `src/agent_sync/ui_server.py`: `http.server.ThreadingHTTPServer` bound to
  `127.0.0.1` only, port 0 or a fixed default with fallback; serves one
  HTML/JS page from package data (`delegate._data_text` pattern) and
  `GET /api/snapshot?project=…` wrapping `hub.snapshot`. No CORS headers;
  no write endpoints in U2. Opens the browser via `webbrowser.open`
  (stdlib). Shuts down with its parent process; never writes to the project.
- Project registry: `~/.agent-sync/ui-projects.json`, user-level only
  (D24 rationale), entries are absolute roots the user added; a
  `ui-projects.json` inside a project is ignored, with a test mirroring the
  shipped-providers tests in `tests/test_delegate.py`.
- Milestone tests (`tests/test_ui_server.py`): socket bound to loopback
  only; every endpoint is GET-only (POST → 405); no response contains a key
  value (inject a fake env key, assert absence, mirroring `model_list`
  tests); snapshot readable while a writer holds `BEGIN IMMEDIATE`
  (`db.transaction`, WAL + `busy_timeout=5000`); registry ignores
  project-level files; paths with spaces.

### U3 — user actions (gated on Q1+Q2)

- Accept knowledge (`core.put_knowledge(author_kind="user")` via the same
  path as `cli` `knowledge accept`), publish a user acceptance event for a
  task (5.5), launch a delegation (`delegate.prepare` + `launch`), run
  `wait` in a background thread. Every action endpoint requires a
  per-launch random token printed in the UI's own terminal and embedded in
  the page; agents cannot read it from project state (Q2).
- Milestone tests: action without token → 403; accept without user author
  kind impossible (D10 already enforced in `knowledge._check_permissions`);
  delegation launch from UI produces the same lock/report flow as CLI
  (`tests/test_delegate.py` patterns); token never logged.

### U4 — durable task/delegation identity (gated on Q3)

- `delegate.prepare`/`run_here` publish `task_started` with
  `references = [task_rel, "delegation:<id>"]`, model/provider in `details`,
  `idempotency_key = "delegation:<id>"` (D5 makes retries safe), when the
  project has AgentSync. This closes the "ended without report, task
  unknown" gap using the existing append-only model — no new table.
- Optional follow-ups, each needing its own decision: worktree name in
  event `details` (5.3); a session heartbeat column (5.2); slot files
  carrying holder identity (2.7).
- Milestone tests: launch → `task_started` exists with the delegation
  reference; second launch with same id is idempotent (D5); window killed
  without finish → hub shows task + "ended without report"; events remain
  append-only (`db` triggers).

---

## 5. Handling the hard cases

### 5.1 Locks and write avoidance

The hub is a reader. SQLite WAL allows concurrent readers
(`db.connect`: WAL, `foreign_keys=ON`, `busy_timeout=5000`); every core
write runs in `BEGIN IMMEDIATE` (`db.transaction`), so a UI that only reads
never blocks agents beyond the busy timeout. Rules:
- Never call `detect_changes`, `publish_unpublished_edits`, `acknowledge`,
  `export_knowledge` from a refresh loop — all are writes.
- Delegation-lock probing takes an exclusive lock for an instant
  (`completion._has_ended` does exactly this); the hub must close the handle
  immediately and poll no faster than `completion.wait`'s 2 s cadence, so
  `completion.running`'s 0.05 s acquire loop is not starved.
- Never touch the slot `gate` file; count `*.slot` locks with `try_lock`
  and release at once (`locks._take_slot` holds the gate while counting —
  a hub probe without the gate may see a transient miscount; display
  occupancy as approximate).
- Open via `core.AgentSync.open` so a newer database is refused, never
  migrated down or modified (D3, `db.migrate`).

### 5.2 Stale sessions

Display three states, not two: `ended` (`ended_at` set), `active*`
(`ended_at NULL`, with the asterisk explained as "no end recorded"), and
`stale?` (active* and `stale_edit_sessions` lists it, or newest
hooks.log/notified/edits activity is old). Do not kill, end or clean up
sessions from the hub — `end_session` is an agent/user action. A real
heartbeat is a U4 follow-up decision, not a UI trick.

### 5.3 Worktrees

One database per project, shared by all linked worktrees
(`paths.database_path`, `_main_worktree_root`; submodule/bare repos fall
back to the root itself; `AGENT_SYNC_DB` overrides). Consequences for the UI:
- Enumerate worktrees from `baselines.worktree` (2.5); show a worktree
  selector for edits/claims-derived panes.
- **Events carry no worktree column** (`db._M1`); `changed_files` are
  project-relative (D11) and ambiguous across worktrees. The activity view
  must not guess; show the gap and propose `details.worktree` in U4.
- Delegation locks live in the main worktree's runtime dir, so delegation
  state is already project-global — correct for the hub.
- `hooks._find_project` keeps a session on its home database even when cwd
  moves to another worktree; the hub should label sessions with the project
  root, not cwd.

### 5.4 Provider slots

Global panel from `model_list()` + hashed slot dirs (2.7): "used/limit" per
provider, key set/unset (never values, D24). Waiting sessions are invisible
(2.2) — label the panel "in use", not "queue". Attribution of slots to
projects/sessions needs holder identity in slot files (U4 follow-up).

### 5.5 Reports versus verified acceptance

Three distinct tiers, never conflated in the UI:
1. **Reported** — a `task_completed` event exists. `completion.finish`
   attaches no verification, and D25 says a report is a claim. Badge:
   "reported". `cli` already prints "This is the agent's own report."
2. **Verified (claimed)** — `event.verification.status == "verified"` with
   test counts (`models._validate_verification`). Still self-reported by
   the publishing agent; badge must say "verified (self-reported)", and
   `tests_not_run` must be visible.
3. **Accepted (user)** — only user-authored state. For knowledge this is
   `status accepted` (D10, `knowledge._check_permissions`). For tasks no
   acceptance entity exists; U3 lets the user accept a task by publishing a
   user-authored event (`author_kind="user"`, D8) referencing the task path
   and delegation id, or by accepting a knowledge record about it. The hub
   derives task acceptance from those user events — no new stored state.

Security note (Q2): a loopback write endpoint is reachable by any local
process. An agent could POST "accept as user" and bypass the `--as-user`
confirmation hook, which only string-matches shell commands
(`hooks._pre_tool_use`). Therefore U2 is strictly read-only, and U3 actions
require a per-launch token that exists only in the UI's terminal and page,
never in project files or the database.

---

## 6. Stable IDs and cross-project discovery (summary of gaps)

| Entity | ID today | Stability | Gap |
| --- | --- | --- | --- |
| Event | `event_id` (D4) | stable per project DB | none |
| Session | Claude UUID (`hooks._session_id`) | stable | no liveness, no project on main-session store entries |
| Knowledge | dotted id (`models.validate_knowledge_id`) | stable | none |
| Delegation | 12-hex (`completion.new_id`) | stable but only in lock filename + report references | no durable task/model join before `finish` (U4) |
| Task | file path | breaks on rename | no entity, no id (U4 convention or registry decision) |
| Project | none | — | no registry; session-store hashes one-way; propose user-level `ui-projects.json` (U2) |

---

## 7. Architecture questions — flagged, not changed

Per CLAUDE.md these are raised here instead of editing `Docs/Architecture.md`:

- **Q1 (blocks U2/U3):** does "no network or LLM calls anywhere in the tool"
  permit a server bound to `127.0.0.1` that makes no outbound calls? D24
  already allows `http` on localhost for provider `base_url`, which is a
  precedent but not a decision about serving. Needs a new decision (e.g.
  D29) before any server code.
- **Q2 (blocks U3):** approval of the token-gated user-action design in
  5.5, or a decision that the UI stays permanently read-only and user
  actions are performed by printing the equivalent `agent-sync` command.
- **Q3 (blocks U4):** may `delegate` publish a `task_started` event at
  launch (extending D24/D25), and may events carry an informational
  worktree field in `details`? Both use existing append-only mechanisms.

Nothing in the current architecture looks *wrong*; these are extensions the
UI needs, and U1 is deliberately designed to require none of them.

---

## 8. Limitations and unresolved issues

- This is a plan only: no UI code exists, no runtime tests were run, and the
  sketches have not been rendered.
- Liveness, queue position, slot attribution and pre-report delegation
  identity cannot be shown accurately with today's state; the sketches mark
  them explicitly rather than inventing data.
- The terminal hub's Windows input handling (`msvcrt` + VT via `ctypes`) is
  proposed, not prototyped; console quirks (QuickEdit selection pausing
  output, legacy code pages) need a spike in U1.
- Task joins rely on path strings in `references`/`changed_files`; until U4,
  a renamed task or a delegation in a non-AgentSync project
  (`delegate.prepare` → `delegation = None`) is unjoinable.
- `DetectionResult.unreadable` is not persisted, so locked-file visibility
  in the activity view is limited to what the last external event's
  `details` counts show.
- Q1–Q3 are unresolved and gate U2–U4.
