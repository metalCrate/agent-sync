# PLAN-002 handoff: AgentSync UI review and revision

Status: complete (planning only).

- Task: `Docs/Tasks/PLAN-002-ui-review.md`
- Draft reviewed: `Docs/Handoffs/PLAN-001-ui-draft.md`. It was not present when
  this review started and appeared while the review was in progress; the full
  current file was then read and is reviewed below.
- Changed files: this file only. No code, tests, configuration,
  `Docs/Architecture.md`, the draft or any other file was modified.
- Tests: none required by the task; none run. Every claim below was checked by
  reading the cited source in this working tree at schema version 4
  (`db.SCHEMA_VERSION = 4`). No network or LLM calls were made and no further
  delegation was used.

---

## 1. Verdict

The draft's direction is sound and much of its inventory is accurate:

- terminal/read-only hub first, with a richer surface gated on a decision;
- explicit, user-level project roots because no registry exists;
- delegation lifecycle from `completion` lock files, not from guesses;
- a clear split between an agent's report, a self-reported verification claim,
  and user acceptance.

The plan is **not yet safe to implement as written**. Five blocking corrections
follow; the first would break the read-only guarantee the whole design rests on,
the second mislabels queued work as running, the third misattributes providers,
the fourth omits output escaping for agent-authored text, and the fifth treats
session IDs as stable when they are not.

The rest of this handoff lists concrete corrections with evidence and impact,
then a revised prioritized plan that covers scope, flows, UI technology,
inventory, state derivation, data/API changes, platform cases, milestones and
acceptance tests.

---

## 2. Concrete corrections, evidence and impact

### 2.1 Blocking

#### C1. `core.AgentSync.open` is a write path; a read-only hub must not use it

The draft says (section 5.1) "Open via `core.AgentSync.open` so a newer database
is refused, never migrated down or modified (D3, `db.migrate`)." That is wrong
for an older database.

Evidence:

- `core.AgentSync.open` (`core.py:123-129`) calls `database_path` and
  `open_database`.
- `open_database` (`db.py:236-244`) calls `connect` then `migrate`.
- `connect` (`db.py:162-171`) first does
  `db_path.parent.mkdir(parents=True, exist_ok=True)` and
  `sqlite3.connect(...)`, so it **creates the runtime directory and an empty
  database if absent**.
- `migrate` (`db.py:200-233`) applies every migration from the current
  `user_version` up to `SCHEMA_VERSION`, inside `BEGIN IMMEDIATE`. It refuses a
  *newer* database, but it **writes to an older one**.
- This is already observed in practice: `Docs/Handoffs/TASK-007.md:100-101`
  records that `wait` "may create `.agent-sync/runtime/state.db` in a project
  that has a config", precisely because `AgentSync.open` migrates.

Impact: a hub that "only reads" but opens through `AgentSync.open` would
create directories/databases, migrate schemas, and run WAL recovery. That
contradicts the hub's central promise, the U1 test "leaves `PRAGMA user_version`
unchanged" (which would fail on an older or missing database), and D3's rule
that a newer database is never modified. It also makes the hub a mutator of
other projects a user merely browses.

Required change: define a read-only open that (a) does not `mkdir`, (b) does
not create a missing database, (c) never migrates, and (d) reads
`PRAGMA user_version` and reports `older -> needs migration, run agent-sync` /
`newer -> unsupported` instead of changing anything. See section 7.1.

#### C2. A delegated session waiting for a provider slot already looks "running"

The draft (section 2.2) says "A session waiting for a provider slot holds
nothing (`locks.slot` calls `on_wait` and polls `_take_slot`)". That is true for
main sessions, but **false for delegated sessions**.

Evidence:

- `delegate.run_here` (`delegate.py:501-527`) builds
  `tracked = completion.running(project, delegation)` and then enters
  `with tracked, slot or nullcontext():` (`delegate.py:522`). Context managers
  enter left to right, so **the delegation lock is taken and `b"started"` is
  written before the slot is acquired**.
- `completion.running` (`completion.py:44-56`) takes the lock, writes
  `b"started"`, and holds the lock for the whole block.
- `locks.slot` (`locks.py:58-71`) may then wait indefinitely for a slot.
- `completion._has_ended` (`completion.py:59-67`) reads size 0 as "not started"
  and a non-empty file that cannot be locked as "running".

Impact: while a delegated window is queued behind a provider limit, the hub's
lock probe reports **running**, and there is no session row yet (the
SessionStart hook only runs once claude starts after the slot is acquired). The
draft's queue statement is therefore wrong, and a "queued" row would be
indistinguishable from "running" unless the plan adds a phase marker. Label it
"started / lock held (may be queued)" and do not claim "running"; a true
queued-vs-running split needs a new signal (U4).

Main sessions waiting for a slot really are invisible: `main_session.start`
(`main_session.py:206-212`) enters the slot before `_run_claude`, and no session
row or lock exists until claude's hooks run.

#### C3. A session's `provider` is a hostname, not a configured provider name

The sketches (sections 3.1 and 3.3) label an event "provider qwencloud". The
stored value is different.

Evidence:

- `hooks._identity` (`hooks.py:120-136`) sets `provider = "anthropic"`, then,
  if `ANTHROPIC_BASE_URL` is set, replaces it with `urlparse(base).hostname`.
  That is a **host** such as `api.example.com`, not the provider name
  (`qwencloud`) from `~/.agent-sync/providers.json`.
- `delegate.build_claude_env` (`delegate.py:287-300`) sets
  `ANTHROPIC_BASE_URL = provider["base_url"]` for non-native providers, so this
  is exactly what delegated and main sessions on other providers record.
- Provider *names* are only in `delegate.load_providers()` /
  `delegate.model_list()` (`delegate.py:199-241, 531-549`).

Impact: joining `sessions.provider` / `author.provider` directly to configured
provider names is invalid and would misreport where an agent ran. The UI should
show the stored host (or `anthropic`), and may map host -> configured provider
name only by comparing `urlsplit(base_url).hostname`, marking the mapping as
derived; two providers can share a host, so it is not one-to-one.

#### C4. Session IDs are not a stable agent identity

The draft's stable-ID table (section 6) calls the session "stable". It is
stable for one conversation window, not across lifecycle events.

Evidence:

- `main_session.on_session_start` (`main_session.py:64-71`) replaces the
  remembered ID on `clear` or `resume`; D27 says `/clear` and `/resume` switch
  to another session ID.
- `core.register_session` (`core.py:147-197`) can reopen an ended session
  (clears `ended_at`) and `core.ensure_session` keeps the original agent label
  even when the model changes (`core.py:456-471`).

Impact: one logical agent produces several session rows over time, each with
its own cursor and edits; the hub must not treat `session_id` as a durable
agent key, must not assume one row per agent, and should pair rows with the
`agent` label plus `started_at`, showing the ID as an ephemeral handle. A
delegation ID (`completion.new_id`, 12 hex) is the better stable key when one
exists.

#### C5. Agent-authored text must be escaped for the output surface

The draft proposes terminal and HTML/web rendering but never mentions output
encoding. Event summaries, details, knowledge statements, file paths and
provider/model strings are arbitrary agent-authored text.

Evidence:

- `models.validate_event` (`models.py:149-237`) enforces type, non-blank and
  length for `summary` (<= 500) but does **not** strip control characters.
  `details` only has to be a string, with no length cap.
- `context.clean_line` (`context.py:25-32`) strips control characters and
  collapses whitespace, but that is the *injected-context* path; a hub reading
  the database directly would bypass it.
- Scanned paths can contain control bytes; `detection._build_event`
  (`detection.py:292-296`) only escapes undecodable bytes.

Impact: a terminal hub printing raw summaries can emit ANSI escape sequences
(terminal injection, cursor movement, cleared screens); an HTML report or web
page rendering raw text is a script-injection sink. Any hub must run every
agent-authored field through a control-character stripper for text output and
through HTML escaping (and `textContent`, never `innerHTML`) for HTML output,
and should truncate unbounded `details`.

### 2.2 Medium

| ID | Correction | Evidence | Impact |
| --- | --- | --- | --- |
| C6 | `get_events(limit=N)` returns the **oldest** N, not the latest. | `core.get_events` (`core.py:329-342`) queries `event_id > ? ORDER BY event_id` then `LIMIT`. | An "activity (latest 5)" panel would show the first five events ever. Use `since = max(0, revision - N)` and take the tail, or add a `latest_events` read (direct SQL `ORDER BY event_id DESC`). |
| C7 | `hooks.log` is a failure/note log, not an activity log. | `_log` (`hooks.py:44-70`) is called from `_log_failure` and a few failure/note paths (detection failure, stale publication failure, env-file failure), not on every hook. | The draft's "stale? if newest hooks.log activity is old" heuristic is misleading. Derive last activity from `MAX(events.timestamp)` for the session, `edits.updated_at`, and `started_at`. `notified` is an event ID, not a timestamp; resolve it to an event timestamp if used. |
| C8 | `baselines.worktree` is an opaque normcased **absolute** key, not a display path. | `detection.worktree_key` (`detection.py:47-49`) = `os.path.normcase(str(Path(root).resolve()))`; `normcase` lowercases and backslashes on Windows. | Do not print it as the user's path. Map it to a registered root via `normcase`, otherwise label it "unknown worktree"; old worktree paths may no longer exist. |
| C9 | The hub needs read APIs that `core` does not expose. | `core` has no method to enumerate `baselines`, per-session edit age, latest events, delegation lock states or slot usage; `count_edits` (`core.py:502-506`) gives a count only, `stale_edit_sessions` (`core.py:602-622`) gives IDs over a cutoff, not ages. | The draft alternately says the lock probe needs "no new code in the core" and the worktree list comes from `baselines`, but Architecture says `core` is the only API. Resolve with Q4 and specify either new read-only `core` methods or an explicit `hub.py` direct-reader exception. |
| C10 | `task_started` must be published at actual start, not in `prepare`/`launch`; `details` is a string; idempotency can conflict. | `delegate.prepare` (`delegate.py:675-702`) is pure validation used by CLI and MCP; `launch` (`delegate.py:705-728`) starts nothing on POSIX (it returns a command). `validate_event` requires `details` to be a string (`models.py:199-203`). `publish_event` rejects an idempotent retry when the author differs (`core.py:286-304`), and a session author includes `session_id`. | Publishing in `prepare` creates events for validations that never start (and on POSIX for commands never run). Encode metadata as a JSON string in `details`. `idempotency_key="delegation:<id>"` with a changing `session_id` will raise `ConflictError` on retry; use a stable author or a different key. Publish inside `run_here` after the slot is acquired (or in the new-console child). |
| C11 | Multiple roots can resolve to one database. | `paths.database_path` (`paths.py:33-48`) honors `AGENT_SYNC_DB` for every root and maps linked worktrees to the main worktree's DB (`_main_worktree_root`, `paths.py:51-91`). The draft never mentions `AGENT_SYNC_DB`. | Registering a main root and a linked worktree (or setting the override) would double-count sessions/events. Dedupe roots by resolved `database_path`, and state clearly when the override is in effect. |
| C12 | Read-only SQLite on a WAL database has caveats. | `db.connect` (`db.py:162-171`) enables WAL; D3. A `mode=ro` URI can fail if the `-shm` is missing or the DB needs recovery; a writable connection may run recovery. | Do not silently fall back to a writable open. Try read-only, and if it fails report "database busy / needs recovery, retry" (or require the user to run a normal command). Validate this with a spike rather than assuming. |
| C13 | `status()` returns **all** historical sessions and does per-session `unseen` counts. | `core.status` (`core.py:376-389`) selects every session ordered by `started_at`, then runs one COUNT per session. | A hub labelled "active agents" must filter/dedupe (ended vs active vs stale) and should avoid O(sessions) queries per refresh, or cache. |
| C14 | The static HTML export is dismissed too quickly. | It needs no server, no architecture decision and no GUI dependency; `webbrowser.open` is stdlib. | It is the only "hub layout" (tables + detail panes) surface that fits the current no-network rule. Elevate it to U2 instead of treating it as "not a hub" (section 5). |
| C15 | Unmanaged agents need an explicit place in the model. | An agent is registered only by hooks/CLI (`hooks._start_flow`, `hooks._post_tool_use`, `core.register_session`); without hooks it has no row. It surfaces only as a published event with author `unknown/user/external` or as `external_change_detected` after a scan (`detection.detect_changes`). | Show an "Unmanaged / external activity" section derived from external events and scan freshness. Never invent an agent row. A delegated agent in a project without hooks can still `finish` but may report with no session. |
| C16 | There is no reliable task -> handoff mapping. | Tasks and handoffs are conventions (`CLAUDE.md`); filenames differ (`TASK-007-codex-mcp.md` vs `Docs/Handoffs/TASK-007.md`). Nothing indexes them. | Do not show a deterministic "handoff ✓". List `Docs/Handoffs/` and fuzzy-match by the task ID prefix, marked as a heuristic. |

### 2.3 Minor

| ID | Correction | Evidence | Impact |
| --- | --- | --- | --- |
| C17 | `DetectionResult.unreadable` is not persisted; the event `details` are counts and HEAD/branch only. | `detection._build_event` (`detection.py:260-297`); `DetectionResult` (`models.py:421-445`). | The activity view cannot show locked/unreadable paths from the last scan. Say "not recorded", and offer a manual `agent-sync detect` hint (a write, never from the refresh loop). |
| C18 | "Verified" knowledge is a *different* session's claim, not an arbitrary agent claim. | `knowledge._check_permissions` (`knowledge.py:202-222`) forbids creating as verified, forbids verifying a statement you changed in the same write, and forbids a session verifying its own statement. | Label `verified` as "verified by another session (claim)" and keep `accepted` as the only user authority (D10). `tests_passed/failed` are optional; absence means "not reported", not 0. `verification.status` may be `failed`; surface it prominently. |
| C19 | Slot occupancy without the gate lock is approximate, and unknown providers are unmappable. | `locks._take_slot` (`locks.py:29-55`) holds a `gate` lock while counting; slot dirs are `sha256(provider_name)[:16]` (`delegate.py:460-474`). | Keep the draft's "approximate" label; note that a provider removed from config leaves a hash that cannot be named, and slot files are not attributed to a project/session. |
| C20 | The agent label may be `claude-code`, not a configured model. | `hooks._identity` (`hooks.py:120-136`) uses the hook `model`, else `ANTHROPIC_MODEL`, else `"claude-code"`; native providers set no `ANTHROPIC_MODEL` (`delegate.build_claude_env`, `delegate.py:287-288`). | Do not equate `sessions.agent` with a model in `providers.json`. Show it as the recorded label and the model separately when present. |

---

## 3. Revised observability inventory

This is the revised version of the draft's section 2, with the unmanaged, queued
and worktree cases made explicit. "Read" below means a SQLite `SELECT` (or a
read-only `core` method); no call below writes.

### 3.1 Projects and roots

- No registry exists. `paths.find_root` (`paths.py:12-30`) walks up from one
  start directory and stops at a `.git` boundary; it cannot enumerate projects.
- The DB path is `database_path(root)` (`paths.py:33-48`): `<root>/.agent-sync/
  runtime/state.db`, mapped to the main worktree's subpath for linked
  worktrees, overridable by `AGENT_SYNC_DB`.
- Therefore the hub needs an explicit, user-level root list (D24 rationale: a
  cloned repository must not steer the tool). Do not read a project-level root
  list.
- Dedupe by resolved `database_path` (C11); show one DB once even if several
  roots or worktrees point at it.

### 3.2 Managed agents/sessions — observable

- `core.status()` -> `Status(revision, sessions)`; each `SessionStatus` has
  `session_id, agent, provider, model, cursor, started_at, ended_at` plus
  `unseen` (`core.py:376-389`, `models.py:358-416`). `agent-sync status --json`
  already prints it (`cli.py:737-749`).
- `sessions.notified` and `sessions.stop_reminded` (`db.py:142-144`); cursor =
  reviewed, notified = shown (`core.mark_notified`, `core.get_unnotified_updates`,
  `core.get_updates` at `core.py:344-353, 476-500`).
- Tracked edits: `edits` table (`db.py:146-157`), `core.count_edits`,
  `core.track_edit`, `core.stale_edit_sessions` (`core.py:502-622`). Each edit
  row carries a `worktree`, so a session that has tracked edits can be given a
  **partial** list of worktrees it touched
  (`SELECT DISTINCT worktree FROM edits WHERE session_id = ?`); sessions
  themselves have no worktree column.
- Identity is the recorded label, not a provider name or a stable agent key:
  `hooks._identity` (`hooks.py:120-136`), C3, C4 and C20.

### 3.3 Managed agents/sessions — not observable

- **Liveness.** `ended_at` is set only by `core.end_session` (`core.py:199-207`)
  via the SessionEnd hook (`hooks._session_end`, `hooks.py:406-418`) or
  `agent-sync session end` (`cli.py:750-763`). A killed window leaves
  `ended_at` NULL forever. There is no heartbeat and no PID column (a Windows
  `launch` returns a PID to the caller but does not store it:
  `delegate.launch`, `delegate.py:705-728`; `delegate.run` only prints it).
  "active" in `status` means "no end recorded", not "running".
- **Current activity** (tool/command) is never stored. `hooks.log` is a
  failure/note log (C7), not an activity log.
- **Queue position.** A delegated session waiting for a slot holds the
  delegation lock and looks running (C2). A main session waiting for a slot has
  no row and no lock, so it is invisible (`main_session.start`,
  `main_session.py:206-212`).
- **Task/delegation link.** The `sessions` table has no task or delegation
  column; hooks do not persist `AGENT_SYNC_DELEGATION` / `AGENT_SYNC_TASK`
  (`completion.ID_ENV`, `TASK_ENV`) even though the delegated process has them
  (`delegate.run_here`, `delegate.py:506-515`).

### 3.4 Unmanaged agents / external activity — observable only indirectly

- An agent or human without AgentSync hooks produces no session row. If it
  publishes, the author is `unknown`, `user` or `external` (D8,
  `core.publish_event`, `core.py:276-285`).
- If someone runs detection (explicitly or via hooks), unclaimed file changes
  become one `external_change_detected` event with counts and optional
  HEAD/branch (`detection.detect_changes`, `detection.py:304-385`;
  `_build_event`, `detection.py:260-297`).
- Detection freshness is per worktree: `baselines.scanned_at_ns`
  (`db.py:73-91`; `_store_baseline`, `detection.py:225-244`). No scan => no
  baseline => unknown, not clean. `DetectionResult.unreadable` is returned but
  not stored (C17).
- A delegated agent in a project without hooks can still `finish` if the
  project has a config; the report event may then have no session author.

### 3.5 Delegations — observable

- Lock file: `<db parent>/delegations/<12-hex>.lock`
  (`completion._lock_path`, `completion.py:40-41`), i.e. the main worktree's
  `.agent-sync/runtime/delegations/`, shared by all worktrees.
- States from `completion._has_ended` (`completion.py:59-67`): missing or
  size 0 -> not started; non-empty and lock acquirable -> ended; non-empty and
  locked -> running / started. `completion.running` writes `b"started"` after
  taking the lock (`completion.py:44-56`). `wait` returns
  `finished | ended | not_started | timeout` (`completion.py:83-107`), with
  `START_GRACE = 60` s applying to `not_started` on Windows only.
- A naive probe that calls `locks.try_lock` on a **zero-length** file can
  mislabel "not started" as "locked/running", because `try_lock` translates the
  OS error to `False` (`locks.py:12-26`). Replicate the size-0 check first.
- No metadata is stored: the lock file holds only "started". Task path and
  model live only in the delegated process environment. If the window dies
  before `finish`, the hub knows a delegation ended but not its task/model.
- Reports: `completion.finish` publishes `task_completed` with
  `references = [task_rel, "delegation:<id>"]` and **no verification field**
  (`completion.py:70-80`). Join reports to delegations by that reference over
  `core.get_events` (C6 for "latest").
- `task_started` is a valid type (`models.EVENT_TYPES`, `models.py:15-32`) but
  nothing publishes it automatically.

### 3.6 Tasks — convention only

- No task table. Tables are `sessions, events, baselines, claims,
  knowledge_revisions, edits` (`db.MIGRATIONS`, `db.py:18-159`).
- A task is a Markdown file path; renaming breaks joins. Handoffs are
  convention, with no deterministic filename mapping (C16).
- "In progress", "blocked" and task "accepted" do not exist as stored states.
  "In progress" can be inferred from a held lock or `task_started` without a
  matching `task_completed`, and must be labelled as inferred.

### 3.7 Activity / events — observable

- Append-only feed: `core.get_events(since, limit)` (`core.py:329-342`);
  revision is `MAX(event_id)` or 0 (`core._revision`, `core.py:656-659`).
- Server-side filtering exists only for the ID range. Type/author/system/
  priority/session filters must be done in the hub layer (or in new read
  queries). `Event` fields are in `models.Event` (`models.py:288-355`).
- Replacements are forbidden by triggers (`db.py:54-64`).

### 3.8 Knowledge — observable

- `core.list_knowledge`, `search_knowledge`, `get_knowledge`,
  `knowledge_history`, `list_conflicts` (`core.py:416-449`).
- Derived `disputed_by` and `review_reasons` with the triggering `event_id`
  (`knowledge._Derived.record`, `knowledge.py:125-167`; D17/D18).
- `accepted` is user-only and protected; `verified` rules (C18)
  (`knowledge._check_permissions`, `knowledge.py:187-222`).
- Hand-written files are read by `hooks._snapshot_data` (`hooks.py:166-176`);
  `export_knowledge` is a write (`core.py:448-449`) and never belongs in a
  refresh loop.

### 3.9 Providers / capacity — observable

- `delegate.model_list()` (`delegate.py:531-549`) returns per model
  `provider, key_env, key_set, max_sessions, default`; never a key value.
  `key_set` uses `delegate.find_key` (`delegate.py:260-268`: environment, then
  the Windows registry user environment).
- Slot occupancy: `~/.agent-sync/slots/sha256(provider_name)[:16]`, with
  `gate` + `*.slot` files (`delegate._session_slot`, `delegate.py:460-474`;
  `locks._take_slot`, `locks.py:29-55`). Count locked `*.slot` files without
  the gate for an approximate "N of M in use" across all projects; no holder
  attribution (C19).

### 3.10 Report versus verification versus acceptance

Three tiers, never merged (the draft has this right; C18 refines it):

1. **Reported**: a `task_completed` exists. `finish` adds no verification;
   D25 says a report is a claim. Badge "reported".
2. **Verified (a claim)**: `event.verification.status` is
   `unverified | partially_verified | verified | failed`
   (`models.VERIFICATION_STATUSES`, `models.py:45-50`; `_validate_verification`,
   `models.py:116-146`). Automatic publication sets `unverified`
   (`core.publish_unpublished_edits`, `core.py:559-568`). Show test counts and
   `tests_not_run`; absence means "not reported". For knowledge, `verified` is
   another session's claim, not the author's (C18).
3. **Accepted (user)**: only user-authored state. For knowledge, status
   `accepted` (D10). For tasks there is no entity; a user-authored event
   referencing the task path and delegation ID, or an accepted knowledge record
   about the task, is the only honest representation. Do not infer acceptance
   from a green verification badge.

---

## 4. Revised prioritized plan

Priorities are ordered by what unblocks the next step and by risk. U0 is a
decision/design step, not code; U1 is the first shippable surface.

### U0 — prerequisites and decisions (no UI code)

- **U0.1 read-only access.** Specify `hub`'s database access as in 7.1: no
  `mkdir`, no create, no migrate, `user_version` check, `mode=ro` with a
  documented busy/recovery path.
- **U0.2 module placement (Q4).** Decide whether `hub.py` may read the
  database directly or whether `core` gains read-only methods. Architecture's
  module table says `core` is the only API that CLI/hooks/MCP call. Either add
  the reads to `core` (preferred for consistency) or record an explicit
  exception for a read-only hub.
- **U0.3 no-network (Q1).** Decide whether a loopback HTTP server is allowed.
  Until then, U1/U2 use no server.
- **U0.4 root registry format.** `~/.agent-sync/hub/projects.json` (user-level
  only; a project-level file is ignored). Define strict JSON validation and
  BOM tolerance (`utf-8-sig`, D12).
- **Acceptance for U0:** a written decision note in the next task's handoff;
  no runtime code.

### U1 — read-only snapshot + terminal hub (no architecture change)

**Scope.** A pure `hub` data layer and a text interface that answers "what is
happening in my projects right now, and what can I not know?" It never writes.

- `src/agent_sync/hub.py` (new): `snapshot(roots) -> dict` with
  `projects[]`, each containing:
  - `revision`, `database`, `db_status` (`ok | needs_migration | newer |
    missing | busy`);
  - `sessions[]`: recorded fields, derived `state` (`ended | active_unconfirmed
    | stale_candidate`), `last_activity`, `unseen`, `edit_count`,
    `worktrees_touched[]` (from `edits`), `provider_host`, `agent_label`;
  - `delegations[]`: `id`, `state` (`not_started | started_lock_held | ended`),
    `report` (joined `task_completed`), `verification`, `task` (only if a report
    names it);
  - `tasks[]`: task files + events referencing their path + fuzzy handoff
    matches (labelled heuristic);
  - `activity[]`: latest N via `since = max(0, revision - N)`, with filters
    applied in the hub;
  - `knowledge`: counts, accepted/review/disputed, conflicts, optional detail
    on selection;
  - `providers[]`: configured models, key set, limit, approximate in-use;
  - `unmanaged`: external events, per-worktree `last_scanned`, "never scanned"
    markers.
- `cli.py`: `agent-sync hub [--json] [--project DIR] [--all] [--watch N]`.
  `--json` is the stable data contract; text is a rendered view. `--watch N`
  reprints every N seconds; Ctrl+C exits. Prefer `--watch` over raw keyboard
  handling for the first version (no `msvcrt`/`termios` VT work in U1).
- Never call `detect_changes`, `publish_unpublished_edits`, `acknowledge`,
  `export_knowledge`, `register_session`, `end_session`, or `AgentSync.open`.
- Sanitize every agent-authored field for text output (C5).

**User flows.**

1. `cd <project> && agent-sync hub` shows that project.
2. `agent-sync hub --all` shows every registered root, deduped by DB.
3. `agent-sync hub projects add|remove DIR` / editing the home registry manages
   roots (a separate, explicit config action; not part of the refresh loop).
4. Select a session -> detail: label, model, provider host, started, last
   activity, cursor/notified, unseen, edits, worktrees touched, delegation link
   if any.
5. Select a delegation -> state, report, verification claim, task (if known),
   changed files, handoff (heuristic).
6. Select a task -> spec text, referencing events, handoff (heuristic),
   report/acceptance tiers.
7. Knowledge list/filter/search/detail/history/conflicts/review reasons.
8. Activity feed with type/author/priority filters and "last scanned" per
   worktree.
9. Error states: not initialized (exit 3), missing DB, older/newer DB, busy DB,
   empty registry, unreadable baseline.

**Milestone tests** (`tests/test_hub.py`, no GUI):

- Read-only guarantee: snapshot a current DB; assert `PRAGMA user_version`,
  file size/mtime and the set of files under `.agent-sync/runtime` are
  unchanged; snapshot a missing DB and assert nothing is created; snapshot an
  older DB and assert "needs_migration" with no write; newer DB -> "newer",
  untouched (D3).
- Session state: publish as a session and as the user; end one session; assert
  `ended`, `active_unconfirmed`, `unseen`, cursor/notified, edit count.
- Staleness: no activity for a session (no edits, old event) -> `stale_candidate`;
  a recent event/edit -> `active_unconfirmed`.
- Delegations: use real `completion.running` to create locked (started) and
  released (ended) files; zero-length (not started); assert the size-0 guard
  prevents a false "locked"; assert the probe releases the lock immediately.
- Queued delegated: hold the last slot with `locks.slot` and enter
  `completion.running`; assert the hub says "started, may be queued", not
  "running".
- Report join and tiers: `finish` -> reported/no verification; a
  `task_completed` with `verification.status="verified"` -> self-reported tier;
  a user-accepted knowledge record -> accepted tier; `failed` shown.
- Activity latest: create more than N events; assert the **latest** N appear
  (regression test for C6).
- Worktrees: create two baselines; assert both listed; assert the display maps
  a known root and labels an unknown key.
- Multi-project and dedupe: two roots with separate DBs; a linked worktree (or
  `AGENT_SYNC_DB`) pointing at the same DB; assert one DB is shown once.
- Sanitization: summary with `\x1b[31m` and `<script>` is neutralized in text
  and JSON; long `details` truncated; non-ASCII survives (D12).
- Platform: project path with spaces and non-ASCII; `config.json` with a UTF-8
  BOM; Windows `normcase` worktree mapping.
- Concurrency: a writer holds `BEGIN IMMEDIATE`; the hub either returns within
  `busy_timeout` or reports busy; never hangs.

### U2 — static HTML export (no server, no architecture change)

**Scope.** `agent-sync hub --html PATH [--open]` writes one self-contained HTML
file from the same snapshot. This is the real "hub layout" (tables, filters,
detail panes) without a listener.

- Escape **all** data (C5); no external stylesheets, scripts, fonts or URLs;
  no `innerHTML`; use `textContent`/text nodes.
- Optional small inline JS for client-side filtering over embedded JSON; the
  JSON itself is escaped (e.g. `<` as `<`) and marked as data.
- `--open` uses `webbrowser.open("file://...")`, no server.
- **Acceptance:** generated file contains no `http://`/`https://` references;
  a `<script>` in an event summary is inert; a concurrency/writer test still
  reads; works with spaces/non-ASCII paths; the file is byte-deterministic
  enough for diffing (sorted keys, UTC timestamps).

### U3 — optional live desktop surface (gated on Q1)

If the user wants a window, prefer **tkinter** (`agent-sync hub --gui`) over a
loopback server because it needs no network and no new architecture decision.
It is stdlib but not guaranteed on Linux (`python3-tk`) and cannot run headless;
keep it a thin shell over `hub.snapshot` and test only the data layer. A
loopback HTTP UI remains possible only after Q1 is approved and must bind
`127.0.0.1`, validate the `Host` header (anti-DNS-rebinding), and remain
read-only. Do not put a write endpoint in U3.

### U4 — durable delegation/task identity (gated on Q3)

- Publish `task_started` when a session actually starts (inside `run_here`
  after the slot, or in the new-console child), not in `prepare`/`launch` (C10).
  Use a JSON string in `details`; keep the idempotency key stable, or publish
  with a stable author so D5 retries do not raise `ConflictError`.
- Persist `AGENT_SYNC_DELEGATION` / `AGENT_SYNC_TASK` on the session row when
  the hook sees them, so a session can be joined to its delegation before a
  report exists.
- Add a session `worktree` (from `worktree_key(root)` at SessionStart) and an
  informational worktree on events; today neither exists.
- Optional: slot holder identity (project + session) and a session heartbeat.
- Each item is a schema/architecture change and needs its own decision; none is
  required for U1/U2.

### U5 — user actions (gated on Q2)

Default recommendation: **keep the hub read-only forever** and print the exact
`agent-sync` command for an action ("run: agent-sync knowledge accept ...").
If write actions are approved, a per-launch token stored only in the UI's
terminal/page, `Host` validation if a server is used, and the existing user-only
rules (D10) must be preserved. Never let a local process POST "accept as user";
the `--as-user` shell guard only string-matches commands
(`hooks._pre_tool_use`, `hooks.py:193-213`).

---

## 5. UI technology — revised recommendation

| Surface | Verdict | Reason |
| --- | --- | --- |
| `agent-sync hub` text with `--watch` | **U1, ship first** | No server, no GUI dependency, no architecture change; testable; honest about gaps. Avoids the draft's `msvcrt`/`termios` VT input work in the first version. |
| `--json` | **U1, ship with text** | Stable data contract; makes every surface thin; enables diffing and tests. |
| Static self-contained HTML (`--html`) | **U2, not "not a hub"** | Gives the real table/detail layout with zero network and zero architecture change; the draft's dismissal undersells it (C14). Must escape all data. |
| tkinter window (`--gui`) | **U3, optional** | The only stdlib live GUI; no network; but Linux packaging and headless limits. Thin shell over the same snapshot. |
| Loopback web app | **Only after Q1** | Technically a local service; the no-network rule must be decided first. Add Host validation and no writes. |
| `curses` TUI | **Do not use** | Absent from the Windows standard library; the tool must work on Windows. |

No surface may use external fonts/CDNs or make outbound calls. Output is UTF-8
(D12); text output strips control characters; HTML escapes.

---

## 6. State derivation and uncertainty rules

Display a confidence label; never invent state.

- **Session:** `ended` iff `ended_at` is set. Otherwise `active_unconfirmed`;
  add `stale_candidate` if the newest of (session-authored event timestamp,
  `edits.updated_at`, `started_at`) is older than a threshold. Do not use
  `hooks.log` (C7). Do not equate "no end" with "running".
- **Delegation:** from the lock file with the size-0 guard first (3.5). Label
  locked as `started` (may be queued, C2), not `running`. A held delegation
  lock plus no session row is normal while queued.
- **Task:** `reported` iff a `task_completed` references the task path;
  `in_progress?` is inferred from a held delegation lock or an unmatched
  `task_started`, marked inferred; `accepted` only from user-authored state.
  Renames break joins; show the path rather than a fabricated ID.
- **Verification:** `none` (no field), `unverified`, `partially_verified`,
  `verified` (a claim; for knowledge, another session's), `failed`. Always
  show `tests_passed/failed/not_run` as reported or "not reported".
- **Scan freshness:** per worktree `scanned_at_ns`; "never scanned" if no
  baseline. "No external event" is not "no changes".
- **Providers:** key set/unset from `find_key`; slots approximate; host vs
  configured name per C3.
- **Worktrees:** known roots map by `normcase`; unknown keys are opaque; a
  session's worktrees are only partially known from `edits`.
- **IDs:** events and delegations are stable per project; sessions are
  ephemeral (C4); tasks are paths; projects are roots. Cross-project keys are
  `(resolved_db_path, id)`.

---

## 7. Data/API changes

### 7.1 Read-only database access (required for U1)

Add a reader that:

1. resolves `database_path(root)` (honor `AGENT_SYNC_DB`);
2. refuses if the file does not exist (do not create it);
3. opens with `sqlite3.connect("file:<path>?mode=ro", uri=True)`,
   `row_factory = sqlite3.Row`, `PRAGMA busy_timeout = 5000` (no WAL change,
   no migrations);
4. reads `PRAGMA user_version` and reports `needs_migration` when it is below
   `db.SCHEMA_VERSION`, `newer` when above (D3), without writing;
5. on a read-only/WAL failure, reports "busy / needs recovery" rather than
   silently opening writable (C12).

This is a new helper in `db.py` or `hub.py`; it must not be `db.connect`
(which `mkdir`s and creates, `db.py:162-171`) and must not be
`core.AgentSync.open` (C1).

### 7.2 Read APIs vs the "core is the only API" rule (Q4)

The hub needs reads that `core` does not expose: worktree/baseline enumeration,
per-session edit age, latest events, delegation lock states, slot usage, and
per-worktree scan freshness. Choose one:

- **Preferred:** add read-only methods to `core` (e.g. `list_worktrees()`,
  `session_edits(session_id)`, `latest_events(limit)`, `delegation_states()`,
  `slot_usage()`), keeping the Architecture rule and testable behavior; or
- record an explicit Architecture exception that `hub.py` is a read-only
  reader of the same database.

Do not silently bypass the rule. Note that `core.status()` is O(sessions) in
`unseen` queries (C13); a hub refresh should use a bounded/aggregate query.

### 7.3 Root registry

`~/.agent-sync/hub/projects.json` (name may change), user-level only,
`utf-8-sig`, strict validation, absolute or `~` paths, project-level files
ignored. Dedupe by resolved `database_path`; report `AGENT_SYNC_DB` collisions.
Adding/removing roots is an explicit config action, never part of the refresh.

### 7.4 U4 schema (later, gated)

Optional session `worktree`, `delegation_id`, `task` columns (or a
`delegations` table), `task_started` at real start, slot holder metadata,
heartbeat. Each needs a migration (D3) and a decision (Q3); none is in U1/U2.

---

## 8. Platform edge cases

- **Windows:** paths with spaces and non-ASCII; PowerShell 5.1 BOMs
  (`utf-8-sig`, D12); console code pages (reconfigure output UTF-8 as
  `cli.main` does, `cli.py:893-901`); `normcase` lowercases and backslashes
  worktree keys (C8); a zero-length lock file and `msvcrt.locking` (3.5);
  QuickEdit/legacy consoles if a live text UI is added; do not probe UNC/device
  paths (checking one contacts the host; `mcp_server._refuse_network_path`,
  `mcp_server.py:216-219`); long paths.
- **POSIX:** no bundling of tkinter/tk guarantees; headless CI cannot run a
  GUI; `curses` is not on Windows, so do not standardize on it; file
  permissions may prevent reading a DB.
- **SQLite:** WAL readers (C12); `busy_timeout`; older/newer `user_version`
  (D3); corrupt baseline blobs (`_load_baseline` raises
  `AgentSyncError`, `detection.py:187-204`) — the hub should show "unreadable
  baseline", and should avoid decompressing snapshots unless HEAD/branch is
  displayed; concurrent writers.
- **Encoding:** D12 for input/output; UTF-8 output; control-character
  sanitization (C5).
- **Time:** stored timestamps are UTC `...Z` (D11); display local time with an
  explicit zone; never compare naive local strings.
- **Multiple roots/worktrees/override:** dedupe by DB (C11); a registered root
  that no longer exists is shown as an error, not silently dropped.

---

## 9. Acceptance tests (summary)

U1/U2 tests are pure/headless; no GUI automation is required.

1. **No writes:** `user_version`, file size/mtime and runtime file set unchanged
   after a snapshot; missing DB and older DB are not created/migrated; newer DB
   is untouched; a missing project exits 3 (2 usage, 1 error, matching `cli`).
2. **Snapshot content:** sessions (active/ended/stale), unseen, edits,
   worktrees touched; delegations (not started/locked/released); report join;
   report vs verification vs acceptance tiers; knowledge accepted/disputed/
   review/conflicts; providers and approximate slots.
3. **Queued delegated:** held slot + `completion.running` is labelled
   "started, may be queued".
4. **Latest activity:** > N events shows the last N (C6).
5. **Sanitization:** ANSI and `<script>` neutralized; long details truncated;
   non-ASCII preserved.
6. **Multi-project/dedupe:** separate DBs both shown; shared DB shown once;
   `AGENT_SYNC_DB` stated.
7. **Platform:** space/non-ASCII path; BOM config; Windows worktree key
   mapping; POSIX run.
8. **Concurrency:** reader vs `BEGIN IMMEDIATE` writer; no hang.
9. **No network:** no socket; HTML has no external URLs.
10. **Registry:** home file honored; project-level file ignored; malformed JSON
    handled.

---

## 10. Architecture questions (revised; flagged, not changed)

- **Q1 (blocks a server):** does "no network or LLM calls anywhere in the tool"
  permit a server bound to `127.0.0.1`? D24's http-on-localhost allowance is
  about outbound provider `base_url`, not about serving. Until decided, U1/U2
  use no listener.
- **Q2 (blocks write actions):** approve token-gated user actions, or decide
  the hub stays read-only and prints the equivalent CLI command (recommended).
- **Q3 (blocks U4):** may `delegate` publish `task_started` at real start, and
  may sessions/events carry an informational worktree? Both are extensions of
  D24/D25 and need a decision. `details` is a string, so any metadata is JSON.
- **Q4 (new; blocks U1 design):** where does a read-only hub sit relative to
  "core.py is the only API that CLI, hooks and MCP call"? Add read methods to
  `core`, or record an explicit read-only-reader exception and add `hub.py` to
  the Architecture module table.

---

## 11. Limitations and unresolved issues

- Plan only: no UI code exists, no sketches were rendered, no runtime tests were
  run. The one repository command run was `python -m pytest --collect-only`
  (815 tests collected) to confirm the tree is intact; it was not part of the
  plan's acceptance.
- Read-only WAL behavior (`mode=ro` when `-shm` is missing or recovery is
  needed) is a design assumption that needs a spike; do not assume it always
  works, and do not fall back silently to a writable open.
- The live terminal's `--watch` is the recommended U1 refresh; raw key input
  (`msvcrt`/VT) was not prototyped and is deferred.
- Queue position, per-slot attribution, pre-report delegation task/model, and
  session worktree remain unobservable until U4.
- Task joins are path strings; renames and handoff filename heuristics are
  fragile (C16).
- `DetectionResult.unreadable` is not persisted; locked-file visibility is
  limited to what the last external event's counts show.
- Q1-Q4 are unresolved; U2-U5 are gated accordingly.
- No claims here were verified at runtime against a live agent; all are from
  source at schema version 4.