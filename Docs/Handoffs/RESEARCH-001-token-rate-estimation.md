# RESEARCH-001: Token-rate estimation — read-only investigation

Status: complete. Read-only research; no source, test, config or Architecture
changes. Only this handoff was written.

## Question and short answer

Can the existing logging, events, sessions and architecture estimate output or
total tokens per second across runs, grouped by model and agent type (main,
delegated, reviewer)?

**Partly, but not a token rate yet.** AgentSync reliably records *some*
wall-clock durations and *some* model labels, but it records no token counts at
all. The grouping scaffolding in `metrics.py` already exists; the token
dimension and a defensible generation duration are missing. Details and exact
gaps are below.

Two definitions matter, and the current code does not choose one:

- **throughput**: output (or input+output) tokens / wall-clock seconds of a run.
- **generation rate**: output tokens / time the model was actually generating,
  excluding tool execution, queueing and idle time.

AgentSync currently has neither numerator; its durations are wall-clock only.

## Verdict table

| Measurement | Available | Source (file:line) | Gap |
| --- | --- | --- | --- |
| Session wall duration | **Yes**, when the end was recorded | `sessions.started_at`/`ended_at` (`db.py:27-28`); inserted `core.py:265-269`; ended `core.py:272-280`; aggregated `metrics.py:385-391` | NULL `ended_at` after a crash/kill; second precision; includes idle/tool/queue time; a resumed session keeps its first `started_at` (`core.py:248-256`) |
| Delegation launch time | **No** | Only a lock file written with `b"started"` (`completion.py:54-66`); file mtime is the only clue | No launch event/timestamp; `task_started` is valid (`models.py:26`) but **nothing publishes it** (only `metrics.py:461` consumes it) |
| Delegation finish time | **Yes** (as a report time) | `task_completed` timestamp (`completion.py:153-188`; `core.py:136`) | The report is the agent's last tool call, not process exit; SessionEnd is later |
| Per-turn start/end | **No** | — | Hook handlers write no turn rows; `hooks.log` is failure-only (`hooks.py:50-85`); event timestamps are per event, not per turn |
| Input/output token counts | **No** | — | No token fields in the schema or event model (`models.py:55-74`); hooks receive no usage (`Docs/Tasks/TASK-005-hooks.md:23-24`; `tests/test_hooks.py:81-82`); `metrics.py:13,51-53` states tokens are not stored |
| Per-message tokens | **No** (inside AgentSync) | Claude Code transcripts exist but are only substring-checked (`main_session.py:73-83`) | No usage parser; transcript schema is **not found** anywhere in the repo |
| Model per run/event | **Partly** | `sessions.model` (`db.py:25`), `events.author_model` (`db.py:39`), `hooks._identity` (`hooks.py:126-149`), `delegate.build_claude_env` (`delegate.py:578-585`) | NULL for a plain session when neither the payload `model` nor `ANTHROPIC_MODEL` is set; `SessionStart.model` is optional (`TASK-005-hooks.md:24`) |
| Route/tier per run | **Yes** when launched through AgentSync | `sessions.agent` holds the route ID (`hooks.py:128-135`), set via `AGENT_SYNC_ROUTE` (`delegate.py:1010-1013`); route→model mapping in `data/providers.json`; `metrics._classify_route` (`metrics.py:243-265`) | The route label is not an agent type; plain sessions have neither route nor tier |
| Agent type (main/delegated/reviewer) | **No direct field** | Partial derivations only: delegation report (`completion.py:171-188`), review event (`review.py:54-57,384-393`), main-session registry outside the DB (`main_session.py:29-61`) | No `agent_type` column; an unreported delegated session is indistinguishable from a main one; subagents share the parent `session_id` (`TASK-005-hooks.md:23`) |
| Grouping by model/type | **Yes, without tokens** | `session_summary.by_model/by_provider/by_agent/by_route/by_tier` (`metrics.py:370-384`); routing/window rollups (`metrics.py:585-656`) | No token dimension; `by_agent` is a route/model label, not main/delegated/reviewer |
| Tokens per second | **No** | Requires both missing pieces | No token counts and no generation-duration field |

## Q1. Which durations are recorded?

**Session start/end — yes.**
`register_session` inserts `started_at = utc_now()` (`core.py:265-269`); the
`SessionStart` hook calls `ensure_session` (`hooks.py:362-364`). `SessionEnd`
calls `end_session`, which sets `ended_at` only when it is NULL (`hooks.py:574-586`;
`core.py:272-280`). The installer registers `SessionEnd` (`installer.py:30-37`).

Caveats:

- A killed window, a failed hook or print mode without `SessionEnd` leaves
  `ended_at` NULL. `metrics.py` labels that `active`, explicitly not proof of a
  live process (`core.py:567-578`; `metrics.py:51-60`).
- Re-registering an existing session clears `ended_at` but **not**
  `started_at` (`core.py:248-256`). `agent-sync start --resume` reuses the same
  conversation ID (`main_session.py:198-199`), so a resumed session's
  `started_at`→`ended_at` spans multiple runs and idle time. It is not a
  per-run duration.
- Timestamps are UTC ISO-8601 to the second (`models.utc_now`, `models.py:79-85`;
  D11 in `Docs/Architecture.md:42`). Sub-second rates are impossible from these.

**Delegation launch — no timestamp is recorded.**
`delegate.prepare`/`launch` publish nothing (`delegate.py:1286-1415`).
`completion.running` opens `delegations/<id>.lock` and writes `b"started"`
(`completion.py:54-66`); it records no time value. The file's mtime is an
unintentional, non-portable approximation, and the lock is taken *before* the
provider slot wait, so it includes queue time.

`task_started` is an allowed event type (`models.py:26`) but has no producer:
a repo-wide search finds it only in `models.py:26` and as a consumer in
`metrics.py:461` (plus tests/evals fixtures). `metrics.py` already prefers a
`task_started` timestamp when one exists (`metrics.py:483-496`); production
data never supplies one.

**Delegation finish — yes, as the report time.**
`completion.finish` publishes `task_completed` (`completion.py:153-188`), and
the timestamp is assigned at insert (`core.py:128-136`). This is when the
delegated agent runs `agent-sync finish`, which happens before Claude exits;
the true process end is `SessionEnd`/`ended_at`, when available.

**Per-turn timing — no.**
`SessionStart`, `UserPromptSubmit`, `Stop` and `PostToolUse` update session
state, notified cursors, edits or snapshots (`hooks.py:357-586`), but none
inserts a timestamped turn record. `hooks.log` receives only failures and one
environment-file failure (`hooks.py:50-85`), not a line per turn. Events carry
timestamps (`core.py:136`), so event-to-event intervals are available, but
those are publish times, not turn boundaries.

**Per-edit timing — yes, but not per turn.**
`edits.updated_at` is refreshed on each tracked file edit (`db.py:152`;
`core.py:882-891`). It times file writes only.

## Q2. Which token counts are available to AgentSync at all?

**None. Explicitly, not found.**

- The event input model has no usage/token fields; `verification` holds only
  self-reported test counts (`models.py:55-74`; `metrics._verification`,
  `metrics.py:137-172`).
- The documented Claude Code hook facts list `session_id`, `cwd`,
  `hook_event_name`, `agent_id`, `source`, optional `model`, `prompt`,
  `tool_name`, `tool_input`, `stop_hook_active`, `reason` — no usage, token or
  transcript field (`Docs/Tasks/TASK-005-hooks.md:23-24`).
- The tests build hook payloads from exactly those fields
  (`tests/test_hooks.py:81-82`, minimal cases `686-689`). A search of `tests/`
  for `usage`, `input_tokens`, `output_tokens`, `cost` and `duration_ms` finds
  only unrelated uses (usage errors, auth tokens, and
  `tests/test_metrics.py:73-81`, which asserts that no token/cost keys exist).
- `metrics.py` states the limitation twice: its module docstring (`metrics.py:13`)
  and `LIMITATIONS` (`metrics.py:51-53`). `tests/test_metrics.py:73-81` pins it.
- A search of `src/` for `usage`, `input_tokens`, `output_tokens`,
  `total_cost_usd` and `duration_ms` finds no implementation (the only
  `--output-format` mention in the repo is a handoff, below).

The one place Claude Code usage normally exists locally is its transcript JSONL.
AgentSync already opens that file pattern for one substring check:
`main_session._has_conversation` globs `<profile>/projects/*/<session_id>.jsonl`
and tests only for `"type":"assistant"` (`main_session.py:73-83`). It does not
parse `message.usage` or any token field. The transcript's exact schema is
**not defined anywhere in this repo** (not found).

Print mode could expose usage without a transcript: the repo's own diagnosis
records that Claude Code 2.1.339 supports print-only `--output-format`
(`Docs/Handoffs/TASK-019-live-console-auto-close-diagnosis.md:189-194`), and
`delegate.run_here` already uses `-p` (`delegate.py:990-995`). But
`run_here` passes no `--output-format`, and `_run_claude` inherits the console
instead of capturing stdout (`delegate.py:908-917`). The JSON field names are
therefore **not found** in this repo and were not verified in this investigation.

## Q3. Which fields identify model and agent type, and are they reliable?

**Model: partly reliable.**

- Storage: `sessions.model` (`db.py:25`) and `events.author_model` (`db.py:39`);
  provider is `sessions.provider` (`db.py:24`) and `events.author_provider`
  (`db.py:38`).
- Ingest: `hooks._identity` uses `AGENT_SYNC_ROUTE` for the agent label, the agy
  `modelName`/`model`, then the payload `model`, then `ANTHROPIC_MODEL`, then
  None (`hooks.py:126-149`). AgentSync launches set `ANTHROPIC_MODEL`
  (`delegate.py:578-585`), so sessions it starts normally get a model.
- `SessionStart.model` is optional (`TASK-005-hooks.md:24`). A plain `claude`
  session with no payload model and no `ANTHROPIC_MODEL` stores model NULL and
  the agent label `claude-code` (`hooks.py:136-149`).
- A known session may update `sessions.model`/`provider` on re-registration
  (`core.py:248-256`), while each event snapshots the session row's
  `author_model` at insert time (`core.py:349-356`), so per-event attribution is
  stable once written.

**Route is not a type.**

When `AGENT_SYNC_ROUTE` is set, `sessions.agent` is the route ID and
`sessions.model` keeps the real model (`hooks.py:128-135`;
`delegate.py:1010-1013`). `metrics._classify_route` can map `(agent, model)` to
a route/tier via `data/providers.json` (`metrics.py:243-265`). A route label
(`flash-t1`, `glm-review`, ...) is not `main`/`delegated`/`reviewer`; `glm-review`
is a route name that happens to be used for reviews, not a stored agent type.

**Agent type: no field; only partial derivations.**

- No `agent_type` column exists (`db.py:21-30, 143-158`).
- Delegated sessions that reported can be found by joining the session to a
  `task_completed` event carrying `delegation:<id>` (`completion.py:171-188`;
  `metrics.py:444-462`).
- Delegated sessions that never reported cannot be identified: `task_started`
  is never published, and the delegation lock file is named only by delegation
  ID (`completion.py:50-52`), with no session ID.
- Main sessions set `AGENT_SYNC_MAIN` in the environment (`main_session.py:207`),
  and `hooks._session_start` already checks it (`hooks.py:395`), but neither the
  flag nor a type is written to the database. The resume registry lives in
  `~/.agent-sync/sessions`, outside the project DB (`main_session.py:29-61`).
- Reviewers can be inferred from `finding_reported` events carrying `review:<id>`
  (`review.py:54-57,384-393`). Authorship is reliable only when the recorder
  passed `--session`/`AGENT_SYNC_SESSION` (`cli.py:1009-1013`); otherwise the
  review event is authored `unknown`.
- Subagents share the parent `session_id` and no `agent_id` is stored
  (`TASK-005-hooks.md:23`), so subagent work would be attributed to the parent
  session/model.

## Q4. Could ~3 runs per model/agent type give a rate?

Arithmetically yes, statistically weak. Three agentic runs have large variance
because wall-clock time is dominated by tool execution, thinking, retries and
queueing. A report should expose `n`, median, min and max rather than a single
mean.

A "run" must also be defined. Session rows are not runs after a resume (one row,
first `started_at`, later `ended_at`; `core.py:248-256`), and a delegated run
has no `started_at` of its own (no launch event). The cleanest grouping key today
is the delegation ID for delegated runs and a new per-run ID for main runs.

### Minimal new fields, and where to store them

All values are local counts derived from Claude Code; no network and no
credentials are involved (D24, `Docs/Architecture.md:68`). Never store a key or
transcript text, only numbers and labels.

1. **Agent type** on the session:
   `sessions.agent_type TEXT` with values `main`, `delegated`, `reviewer`,
   `unknown`. Set at registration from the already-present environment
   (`AGENT_SYNC_MAIN`, read at `hooks.py:395`; `AGENT_SYNC_DELEGATED`, set at
   `delegate.py:571-572`). A review record can promote the session to
   `reviewer`. Store in the project DB (`db.py`), migration v5
   (`SCHEMA_VERSION` is 4 at `db.py:14`; migrations at `db.py:160`).
2. **Per-run usage**, as an append-only table rather than mutable session
   columns (sessions are reopened and reused):
   `usage(session_id, run_key, source, recorded_at, model, input_tokens,
   output_tokens, cache_read_input_tokens, cache_creation_input_tokens,
   duration_ms)`. `source` distinguishes `transcript`, `result-json` and
   `self-report`; `duration_ms` is NULL unless the source measured it. Store in
   `.agent-sync/runtime/state.db` (D2, `Docs/Architecture.md:24`) under
   migration v5. Append-only triggers would match the D4 style.
3. **Per-message samples**, only if a generation rate (not throughput) is
   wanted: `usage_samples(session_id, message_id, timestamp, model,
   output_tokens, input_tokens, cache_read_input_tokens,
   cache_creation_input_tokens, source)` with `UNIQUE(session_id, message_id)`
   so repeated imports are idempotent. Same database. This is the only shape
   that supports "output tokens per second of generation".
4. **Run boundaries**: either a `run_key` (new UUID per launch) or reuse the
   delegation ID. To make main-session runs separable, record a per-launch run
   row (start/end) rather than relying on `sessions.started_at`.

Three runs per `(model, agent_type)` then means three rows of aggregate
`output_tokens`/`duration_ms` (or the sum of per-message samples), grouped by
the labels above. Nothing in the current schema prevents this; the missing piece
is the ingestion source, not storage capacity.

## Q5. Smallest change that would make the estimate reliable (not implemented)

Recommendation, smallest first:

**R1 — an offline, read-only transcript-usage reader, plus one label column.**
Add a helper (natural home: `metrics.py`, which already opens the DB read-only
and refuses to estimate, `metrics.py:8-22, 268-278`) that, for each session in
the DB, finds `<profile>/projects/*/<session_id>.jsonl` using the same pattern
as `main_session.py:73-83`, sums the assistant `message.usage` counters, and
pairs them with the session (or per-message) timestamps. Parse only `type`,
`timestamp`, `message.model`, `message.id` and `message.usage`; bound the read,
deduplicate by `message.id`, and never print transcript content. Add
`sessions.agent_type` as in Q4. No launch behavior changes, no new stored data,
no network, no keys. This covers main and delegated runs with one code path.
Its weaknesses are transcript retention/rotation and the still-missing pure
generation duration, so report **throughput** (tokens / wall seconds), not
model speed.

**R2 — exact delegated usage from print mode.**
For unattended runs, add `--output-format json` to the existing `-p`
invocation (`delegate.py:990-995`; flag availability is recorded at
`Docs/Handoffs/TASK-019-live-console-auto-close-diagnosis.md:189-194`), capture
the child's stdout (`delegate.py:908-917` currently inherits it), and parse the
result's usage and duration fields after exit. Persist one `usage` row keyed by
delegation. This gives an exact aggregate for delegated runs and avoids
transcript globbing, but changes console behavior and relies on field names not
documented in this repo (**not found**); verify them against the installed
Claude Code before relying on them.

**R3 — hook-native usage.** Not possible today: the hook payloads carry no
usage (`TASK-005-hooks.md:23-24`), so a hook-only solution cannot exist without
a Claude Code change.

If only one change is made, R1 is the smallest that produces a defensible
number for both main and delegated sessions. R2 is the smallest that produces an
*exact* number for delegated runs. Either way, name the metric for what it
measures: wall-clock token throughput, not tokens per second of generation.

## Changed files

- `Docs/Handoffs/RESEARCH-001-token-rate-estimation.md` (this file) only.
- No source, test, config or Architecture changes; no commit; no delegation.

## Tests

- Required tests: none (read-only research). Not run.
- No code changed, so no test was applicable. The optional full suite
  (`python -m pytest`) was not run because the permission mode denied shell
  commands; this is recorded as a limitation, not a failure of the code.

## Limitations and unresolved issues

- **Permission-denied limitation:** the environment's "don't ask" mode denied
  Bash executions (including an optional read-only SQLite query of
  `.agent-sync/runtime/state.db`). All findings above are from static source
  reading. No live database contents were inspected.
- No Claude Code run was started. Therefore these are unverified here:
  whether `SessionEnd` fires for delegated `-p` sessions (if it does not,
  `ended_at` is absent and delegation duration can only use the report time);
  whether the installed version includes a transcript path in hook input;
  and the exact JSON field names of `--output-format json`.
- The transcript JSONL schema is not documented in this repository; the
  recommendation to read `message.usage` is based on Claude Code's local
  transcript being the only plausible local source, not on a repo contract.
  Its field names must be verified before implementing R1.
- A resumed main session conflates several runs in one session row
  (`core.py:248-256`); the estimate must either split on a new run key or
  exclude resumed sessions.
- Subagent activity shares the parent session ID (`TASK-005-hooks.md:23`), so
  per-agent-type attribution would still include subagents in the parent.
- **Open architecture question:** whether usage should be persisted (new
  migration and table) or computed on demand from local transcripts. This
  affects D2 (database location), D4 (append-only style) and privacy/retention
  of transcript reads; Architecture.md does not yet decide it.
- **Open product question:** "tokens per second" needs a definition before
  implementation. This research recommends reporting wall-clock throughput and,
  if needed, a separate per-message output-token figure; it does not recommend
  claiming a pure generation speed that the available data cannot measure.