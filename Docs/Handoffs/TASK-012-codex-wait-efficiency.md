# TASK-012 handoff — Codex-to-AgentSync wait efficiency

Status: **complete (source review and recommendation only).** No source, test,
configuration, architecture or skill file was changed. Only this handoff was
written. No real Codex, Claude/provider session, model or API key was started or
read; AgentSync itself made no network call. Codex evidence below comes from
public source, docs and issues (URLs in §4) and is **not** a substitute for a
run against the installed Codex.

- Task: `Docs/Tasks/TASK-012-codex-wait-efficiency.md`
- Reviewed revision: `5adca7b` (`Add AgentSync web hub and delegation workflow`).
  During the final full-suite run another task (`TASK-011D`) was modifying
  `hub_web.py`, `hub.py`, `app.js`, `test_hub_web.py` and `README.md` in the
  same working tree. Those changes are not mine, were not touched, and explain
  the one unrelated full-suite failure recorded in §11.
- Read: `Docs/Architecture.md` (D25, D28; D24/D26/D29 for context),
  `src/agent_sync/mcp_server.py`, `completion.py`, `cli.py` (`wait`, `delegate`,
  guide), `delegate.py`, `context.py`, `hooks.py` (context only),
  `src/agent_sync/data/codex_skill.md`, the packaged copy
  `.agents/skills/agent-sync-delegate/SKILL.md` (byte-identical at review time),
  `README.md` ("Codex and other local agents"), `Docs/Tasks/TASK-007-codex-mcp.md`
  (the original contract), `Docs/Handoffs/TASK-007.md`, `tests/test_mcp.py`,
  `tests/test_completion.py`, and the wait-related tests in `tests/test_cli.py`.
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, pytest 7.4.3.

## 1. Verdict

The wait mechanism itself is sound: it is local-only, read-only, survives a
killed delegated session, distinguishes a report from a closed session, supports
concurrent waits and cancellation, and never pollutes MCP stdout. The
inefficiency is **structural, not a defect**:

1. A blocked `wait` costs **zero model tokens**, but every *returned* wait starts
   a new Codex sampling request that re-sends the whole conversation.
2. The server caps one wait at **270 s** (default 240 s) because the generated
   Codex table sets `tool_timeout_sec = 300`; Codex kills a tool call at its own
   timeout. A long task therefore forces one sampling round every ~4.5 minutes:
   ~13 waits/hour at 270 s, ~15/hour at the 240 s default.
3. Codex **cannot receive a completion push** from the server today. Public
   Codex source receives `notifications/progress` and `notifications/message`
   but only writes them to tracing; neither reaches the model or the TUI
   (evidence in §4). So the only levers are longer blocking calls, fewer/zero
   model waits, or aggregating several delegations into one call.

Ranked recommendations (details in §5):

| Rank | Recommendation | Main cost | Expected effect |
| --- | --- | --- | --- |
| R1 | Coordinate a longer wait window: server cap via a generated env var, matching `tool_timeout_sec`, and a skill rule to use the maximum. | config table must be re-copied; code + tests | up to ~13x fewer waits (1/hour at 1 h vs 13/hour at 270 s) |
| R2 | Skill policy: decide *whether* the model should wait; one wait, no narration; after a timeout, re-wait only if the user asked; use the zero-token terminal wait otherwise. | skill content only; `--force` reinstall | immediate; can make long waits cost **zero** model turns |
| R3 | Ergonomics: default the wait to the maximum; return session state/elapsed; give `delegate` a suggested wait and revision; shorten the per-round note. | small code + tests | fewer wasted retries; small per-round token savings |
| R4 | Extend `wait` to accept several delegations (`any`/`all`). | moderate code + tests | one turn for N concurrent delegations; avoids serial blocking |
| R5 | MCP progress notifications. | small code | **do not ship yet**: Codex drops them; no model-turn benefit, only future UX |
| R6 | Cancellation / stale-waiter hygiene. | policy + optional code | prevents local thread accumulation if Codex never sends `notifications/cancelled` |

The highest-value **zero-migration** action is R2: for long or unattended tasks
do not have Codex poll at all — the user runs `agent-sync wait <id>` in a terminal
(or watches `agent-sync hub`), which uses no tokens and does not grow Codex's
context; when the model must stay engaged, use one maximum-length wait (R1).

## 2. Current behavior (source-confirmed)

| Topic | Evidence | Behavior |
| --- | --- | --- |
| `delegate` | `mcp_server.py:236-257`, `delegate.py:725-745`, test `test_mcp.py:280-287` | Checks model/task/key/`claude`, launches a window on Windows (or prints a command on POSIX) and **returns at once**; `verified: false`; optional `delegation` id. |
| `wait` schema | `mcp_server.py:32-34, 94-121` | `timeout_seconds` is `1..270`, default **240**; `since` default 0; only `project` and `delegation` required. |
| Client timeout | `mcp_server.py:148-164`; `test_mcp.py:708-736` | Generated `[mcp_servers.agent-sync]` sets `startup_timeout_sec = 30`, `tool_timeout_sec = 300`. The 270 cap is a 30 s margin below it. |
| Wait loop | `completion.py:190-214` | Each iteration: check the delegation lock (`_has_ended`), scan events after `since`, return `finished` with the event, return `ended` if the lock is gone, return `not_started` on Windows after `START_GRACE` (60 s), return `timeout` at the limit. |
| Polling | `mcp_server.py:34` (`WAIT_POLL = 0.5`), `completion.py:214` | Server waits poll every 0.5 s; the CLI uses `poll=2` (`cli.py:1120-1122`). Poll interval also bounds cancellation latency. |
| Stdio / threads | `mcp_server.py:305-460, 463-483` | Only `wait` runs in a daemon thread, so `ping`, other tool calls and `notifications/cancelled` stay responsive; writes are serialized; stdout is isolated to protocol lines; EOF cancels waits and joins them; broken output ends the server. |
| Timeout note | `mcp_server.py:125-136` | On `timeout`: *"No report yet; the session may still be running. Call wait again to keep waiting."* This note actively encourages another round. |
| Skill | `data/codex_skill.md:60-63, 77-80, 110-111`; identical `.agents/.../SKILL.md` | Step 9: *"On outcome timeout, call it again only while the delegated session is running and the user wants to wait."* It does not say how long to wait, whether to narrate, or that a zero-token terminal wait exists. |
| CLI wait | `cli.py:426-438, 1117-1136`, guide `cli.py:129-133` | `agent-sync wait ID` defaults to **240 minutes** (4 h), runs in the user's shell and uses no model tokens; `delegate` prints the hint (`delegate.py:642-645`). |
| Windows | `completion.py:209-211`; `test_completion.py:67-70` | A window that never starts gives `not_started` after 60 s; closing/killing the window releases the OS lock and gives `ended`. |
| POSIX | same lines; skill `codex_skill.md:69-75` | `delegate` starts nothing; the user runs the printed command. `wait` **never** returns `not_started` — a wait made before the user starts the command consumes the full timeout. |
| Failure handling | `mcp_server.py:279-289, 396-441`; `completion.py:198-214`; `test_mcp.py:492-565` | Tool failures become one-line `isError` results; timeout is a normal result, not an error; a report is checked before returning `ended`; duplicate in-flight wait ids are rejected; cancellation drops the request without a response (MCP behavior). |

### 2.1 What is already good

- No model tokens are spent while the call is blocked; AgentSync reads SQLite and
  a lock file only (D25).
- A report made just before the session ends is still returned as `finished`.
- Concurrent waits are allowed and do not block other protocol traffic
  (`test_mcp.py:498-539`).
- A killed delegated session ends the wait through the OS lock, even without a
  report (`test_completion.py:46-64`).
- The server does not leak stdout; long waits produce one JSON-RPC line at the
  end, not streaming noise (`test_mcp.py:321-348`).

### 2.2 Friction points found in source

1. **Hard coupling without negotiation.** `MAX_WAIT` and
   `config_snippet()["tool_timeout_sec"]` are two unrelated constants
   (`mcp_server.py:32, 163`). Raising one without the other either wastes the
   margin or makes Codex kill the call before the server answers. The server has
   no way to learn the client's actual timeout.
2. **The timeout note encourages churn** (`mcp_server.py:133-135`) and the skill
   does not put a budget on it (`codex_skill.md:60-63`).
3. **A timeout does not say whether the session is still running.** On Windows
   `not_started` is distinct, but on POSIX a `timeout` can mean "never started",
   "still running" or "queued for a provider slot". The model cannot choose
   intelligently without another call.
4. **POSIX `wait` before the user starts the command** burns a full timeout
   (the `not_started` branch is Windows-only by design).
5. **Each new wait call rescans events from `since=0`.** Within one call the
   cursor advances, but a fresh MCP `wait` defaults to 0, so a project with a
   long event history re-reads it once per round. This is local CPU, not model
   context, and is usually cheap; `delegate` could return the launch revision to
   make it O(new events).
6. **No aggregate wait.** N delegations need N `wait` calls (one turn if the
   model emits them together), and if Codex serializes them, a late report can
   hide behind an earlier long wait.
7. **A client-side kill may not cancel the server wait.** Codex's cancellation
   behavior is version-dependent (see §4); a stale daemon thread can poll until
   its own timeout and then write a reply for an abandoned request.
8. **Skill/copy update mechanics.** `delegate.skill_install` refuses to replace
   an installed skill whose bytes differ from the new package copy
   (`delegate.py:604-624`, test `test_mcp.py:758-779`). After an AgentSync
   update, the old installed skill looks "modified", so `skill install` needs
   `--force`; the checked-in `.agents` copy must also be updated manually.

## 3. Where wall time and model tokens go

Codex's turn loop is explicit in
`codex-rs/core/src/session/turn.rs`: the model replies with function calls or an
assistant message; a function call is executed and its output is sent back **in
the next sampling request**. Therefore:

- **While `wait` blocks:** wall-clock time passes; AgentSync polls locally;
  **zero model tokens** are generated.
- **Each time `wait` returns:** one Codex sampling request re-sends the
  conversation (plus the small wait result), and the model must decide whether
  to wait again, do something else, or answer. The wait result itself is tiny
  (~50-150 tokens; on `finished` it carries the event JSON), but the **re-sent
  context** and the model's output/reasoning are not.
- **History growth:** every wait call/output pair stays in the conversation.
  Thirty rounds add dozens of items and can push a large architect conversation
  toward Codex's auto-compaction, which itself costs a model request and may
  summarize away delegation detail.
- **Local DB work is proportional to wall time, not to the number of waits.**
  The server polls every 0.5 s regardless of the per-call timeout, so a single
  1-hour wait and fifteen 4-minute waits perform roughly the same number of
  polls. Longer waits do **not** reduce local polling; they reduce model turns
  and per-call event rescans.

Illustrative round counts (assuming each wait times out at its cap and no work
is interleaved):

| Per-wait cap | Waits per hour | A 30-min task | A 2-hour task |
| --- | --- | --- | --- |
| 240 s (current default) | 15.0 | 8 | 30 |
| 270 s (current max) | 13.3 | 7 | 27 |
| 600 s (10 min) | 6.0 | 3 | 12 |
| 1800 s (30 min) | 2.0 | 1 | 4 |
| 3540 s (59 min) | 1.02 | 1 | 3 |

A `delegate` turn and a final answer are added in every case. If the user does
not need the model to stay in the loop, the terminal `agent-sync wait` path has
**zero** wait turns and leaves Codex's context untouched.

Token/cost caveat: with provider prompt caching, re-sent prefixes are cheaper
than the table above implies, and cache TTL may expire across long gaps. Fewer
rounds still mean fewer full-context requests, less reasoning output, less
history growth and less compaction risk, but the exact token saving must be
measured, not inferred. This review makes no token measurement.

## 4. What Codex supports today (evidence, not assumptions)

Checked 2026-12-08 against public `openai/codex` `main`, docs and issues. The
installed version may differ; all of this needs local validation (§8).

| Feature | Evidence | Conclusion for AgentSync |
| --- | --- | --- |
| Per-tool timeout | `docs/config.md` / config reference: default 60 s; PR #3959 introduced `tool_timeout_sec` and `MCP_TOOL_TIMEOUT`; current `codex-rs/codex-mcp/src/rmcp_client.rs` snapshots use 30/120/300 defaults; `mcp_types.rs` stores it as a `Duration`. | AgentSync's generated `tool_timeout_sec = 300` is the effective cap when honored. No upper cap was found in the config parser, but a 1-hour value must be tested. Defaults differ by version, so do not rely on the client's default — keep pinning it. |
| `notifications/progress` | `rmcp-client/src/logging_client_handler.rs` `on_progress` only logs; issue #28003 (open) says the app-server progress item is dead and the TUI ignores it. | A progress notification would not reach the model or the TUI today. It cannot replace a wait call. Do not rely on it. |
| `notifications/message` | `on_logging_message` only logs; issue #18056 (open) asks to surface it to the model. A comment describes a local patched build with a `surface_notifications` gate, not upstream. | Do not use server push as a completion channel. |
| Cancellation on interrupt/timeout | Issue #26956 (open) reproduces **zero** `notifications/cancelled` on 0.159.1 and 0.163.0; current `main` has `rmcp-client/src/request_cancellation.rs` that sends cancellation when the local future is dropped, so newer builds may behave differently. | AgentSync already handles cancellation correctly when it arrives (`mcp_server.py:356-359, 437-441`; test). Until validated, assume a client-side kill may leave a wait thread until its own timeout. |
| Parallel MCP calls | PR #17667: MCP calls are **serial by default**; `supports_parallel_tool_calls = true` opts a server in. PR #23750 (merged 2026-05-22) additionally treats tools with `readOnlyHint: true` as parallel-safe without the flag. | `wait` is `readOnlyHint: true`, so recent Codex can run several waits concurrently when the model emits them in one assistant turn; older versions serialize. Either way, one assistant turn yields one sampling round after the calls finish; serial execution can delay a late report behind an earlier wait. |
| Shell-based wait | `core/src/exec.rs`: shell default timeout 10 s; `exec_command` yields after at most 30 s (`shell_spec.rs` / `unified_exec`); subsequent `write_stdin` polls are model turns. | Running `agent-sync wait` through Codex's shell does not beat MCP for turns and adds parsing/session complexity. A **user-run terminal** wait is the zero-token option. |
| Elicitation / sampling | Codex implements `create_elicitation`; no server-push completion channel to the model. Elicitation is user-facing and request-scoped. | Rejected as a completion notification path. |
| Protocol version | Server answers `2025-06-18`/`2024-11-05` and otherwise falls back to `2025-06-18` (`mcp_server.py:22-24, 374-386`). Newer Codex may request a newer version. | Existing behavior should be validated with the installed Codex; a version mismatch could affect future progress/elicitation work, not the current wait path. |

## 5. Ranked recommendations

### R1 — Coordinate a longer single wait (highest impact; server + config + skill)

**Goal:** make one `wait` cover a meaningful part of a delegated task, so a
2-hour task needs 2-3 rounds instead of 27-30, without silently breaking old
configurations.

**Why an env var:** the server cannot know the client's `tool_timeout_sec`.
`agent-sync mcp --config` runs in a separate process, so a constant in the
server would print the wrong value there. The generated table can set both the
client timeout and a server env var, keeping them self-consistent; a config
without the env var falls back to today's safe 270 s.

**Concrete changes (proposal, not applied):**

- `src/agent_sync/mcp_server.py`
  - Add `WAIT_LIMIT_ENV = "AGENT_SYNC_MCP_MAX_WAIT"`,
    `SAFE_MAX_WAIT = 270`, `CONFIG_MAX_WAIT = 3540`,
    `CONFIG_TOOL_TIMEOUT = CONFIG_MAX_WAIT + 60`.
  - Derive `MAX_WAIT` at import from the env var, accepting an integer in a
    sane range (e.g. 30..14400), falling back to `SAFE_MAX_WAIT` on absence or
    malformed input. Set `DEFAULT_WAIT = MAX_WAIT` (today's default 240 is
    below the cap for no benefit).
  - Build `TOOLS`/`_SCHEMAS` from that maximum (refactor to a
    `_build_tools(max_wait)` helper so tests can exercise a non-default cap
    without a subprocess).
  - `config_snippet()` prints `tool_timeout_sec = CONFIG_TOOL_TIMEOUT` and
    `env = { AGENT_SYNC_MCP_MAX_WAIT = "3540" }` (a literal, escaped with
    `_toml_string`; never a secret). Keep `env_vars` as it is. Validate that the
    target Codex accepts both `env` and `env_vars` for a stdio server.
  - Tool description: state that a wait costs no model tokens while blocked and
    that the maximum is the right choice when the user asked to wait for
    completion.
- `src/agent_sync/data/codex_skill.md` and
  `.agents/skills/agent-sync-delegate/SKILL.md` (identical): use the schema
  maximum for a requested wait, one wait at a time, no narration between calls.
- `README.md`: the Codex section must say the printed table now asks for a
  1-hour per-tool timeout and must be re-copied and Codex restarted; an old
  300 s table keeps working with the 270 s fallback.
- `Docs/Architecture.md` (follow-up, not edited here): D28 should record that
  the MCP wait is bounded by the client's `tool_timeout_sec` and that
  server-initiated notifications are not model-visible in Codex today. This is a
  documentation gap, not an architectural conflict.

**Tradeoffs:**

- A long call shows no progress (Codex TUI shows a static invocation). The user
  can interrupt and send a message; on versions without cancellation the server
  waiter survives until its own cap (see R6).
- A hung delegated session holds the Codex turn until the cap. Choose the cap
  deliberately (1 h is a compromise; the CLI's 4 h is for a user-run wait, where
  no model turn is blocked).
- Timeout behavior must stay strictly below the client's timeout. The 60 s
  margin (3540 vs 3600) covers local scheduling; the generated pair is the
  contract.

**Compatibility:**

- Old tables (300 s, no env var) -> server falls back to 270 s and the schema
  advertises 270; no breakage.
- New table + old server (no env support) -> old server ignores the env var and
  keeps 270; safe.
- Hand-editing one side only can mismatch: cap > client timeout gives a
  client-side tool error; client timeout > cap gives shorter waits. Document
  that the two values belong together.
- Skill content change: `skill install` refuses an existing old copy, so the
  release notes must say `--force`; update the checked-in `.agents` copy.

**Tests (see §7):** env parsing/clamping/default, schema bounds, config
self-consistency, old-config fallback, timeout note, skill content, and a
subprocess test with a non-default env.

### R2 — Skill policy for when to wait (very high impact; no migration)

**Goal:** stop the model from turning a long task into an indefinite polling
loop, and use the zero-token path when the user did not ask Codex to stay
engaged.

**Concrete changes (both identical skill copies):**

- Add a "Waiting for a report" section after "What the tools do":
  - A blocked wait uses no model tokens; each returned wait starts a new model
    turn and re-sends the conversation, so prefer one long wait over many short
    ones.
  - When the user asks to wait for completion, call `wait` **once** with
    `timeout_seconds` at the schema maximum (270 with an old table; 3540 with
    the R1 table).
  - On `timeout`: the session may still be running. Call `wait` again **only**
    if the user asked you to stay until the report. Otherwise end the turn,
    report that no report has arrived, and tell the user they can run
    `agent-sync wait <id>` in a terminal or watch `agent-sync hub` without
    spending model tokens; resume when they say it finished.
  - On `ended`: inspect the changes; on `not_started`: do not keep waiting
    (Windows); on other systems do not call `wait` until the user confirms the
    printed command is running.
  - For several delegations, request all their waits in the same assistant turn
    (one `wait` per delegation); do not wait for them one per turn. If the
    client serializes them, prefer shorter per-call timeouts or the aggregate
    form (R4).
  - Do not narrate between waits; do not re-ask the user on every timeout.
- Clarify procedure step 9 to match. Keep the existing required phrases
  (`list_models`, `delegate`, `wait`, `MCP server`, `sandbox`, `Closing Codex`,
  `Obtain user approval`) so the existing content test remains meaningful.
- Optionally note that useful independent work should be done **before** the
  long wait; a wait blocks the turn.

**Tradeoffs:** Skill prose is advisory; the model may ignore it. The tool
description and result note (R3) are always in context and are a stronger
channel. Users who only asked "delegate this" get a prompt to check later rather
than a silently blocking agent, which is the intended behavior.

**Compatibility:** content only; `--force` reinstall; both copies must change.

**Tests:** extend `TestSkill.test_codex_skill_content` with the new rules; add
a check that the checked-in `.agents` copy equals `_data_text("codex_skill.md")`
(they were identical at review time; currently no test enforces it).

### R3 — Result and default ergonomics (small, low risk)

- `DEFAULT_WAIT = MAX_WAIT` (with R1) so a model that omits the argument does not
  pick a shorter window.
- `delegate` result: add `max_wait_seconds` (and optionally a ready-made
  `wait_arguments` object with `project`, `delegation`, `timeout_seconds`), plus
  `since` = the project revision at launch when the project has an AgentSync DB
  (safe because a report for this new ID cannot precede it). This reduces wrong
  arguments and repeated history scans. Do not create a DB for a project without
  `agent-sync init`.
- Timeout result: add `session` (`"not_started" | "running" | "ended"`) and
  `elapsed_seconds`. This lets the model stop retrying a command the user never
  started (POSIX) instead of burning a full timeout. Reuse a small public
  `completion.state(sync, delegation)` helper or re-check the lock after
  `completion.wait`; keep the single-delegation result shape backward
  compatible.
- Shorten `_WAIT_NOTES["timeout"]` and move the retry policy into the skill/tool
  description. The note is appended to every round; the skill is not. Keep a
  short one-line note for users who have not reinstalled the skill.
- Add the zero-token hint ("the user can run `agent-sync wait <id>`") to the MCP
  `delegate` note, matching the CLI output (`delegate.py:642-645`).

**Tradeoffs:** a few extra result fields (tokens) and one extra lock check; the
`since` revision requires opening the DB in `_delegate` (only when an AgentSync
project exists). No behavioral break.

**Tests:** `TestDelegateResult`/`TestSession` for the new fields; a POSIX-style
test (monkeypatched platform) for `session: "not_started"` at timeout; a test
that `since` from `delegate` still sees the report.

### R4 — Aggregate wait for multiple delegations (moderate)

**Goal:** one model turn and one result for N concurrent delegations, and avoid
a late report being hidden behind an earlier serial wait.

**Design (keeps D28's three-tool list; extends `wait`):**

- Add optional `delegations: [id, ...]` (1..16) and `mode: "any" | "all"`
  (default `any`) beside `delegation`, mutually exclusive with it.
- `any`: return as soon as one delegation is `finished`, or all have ended /
  not started, or the timeout. `all`: return when every delegation is
  `finished`/`ended`/`not_started`, or the timeout.
- Result keeps the single form's `outcome`/`event` for compatibility; add
  `outcomes: {id: {"outcome", "event"}}` only for the list form. `since` applies
  to all; per-delegation second reports keep using the single form.
- `_check_arguments` currently supports only string/number/bool-free bounds; add
  a small validator for the enum/list/mutual-exclusion rules (or validate in
  `_wait` and return a one-line `isError`).
- Implement the combined loop in `completion.py` (one event scan per poll, not
  one per delegation), or have `mcp_server` call a new `completion.wait_many`.
  Keep the cancellation check inside the loop.

**Tradeoffs:** larger result for `all`; more tests and state. Only worthwhile if
multiple simultaneous delegations are common. The parallel `wait` calls that
work today are simpler; this is the fallback when Codex serializes, or when the
model would otherwise issue them across turns.

**Compatibility:** same tool name; old clients ignore the new optional
arguments; the single-delegation shape is unchanged.

### R5 — MCP progress notifications (defer)

**Do not ship this as an efficiency fix.** Evidence (§4): Codex receives
`notifications/progress` and `notifications/message` but only logs them; the
TUI/app-server progress pipeline is dead (#28003) and model visibility does not
exist (#18056). Even if it were surfaced, progress is a human-UX improvement
during a blocked call; it does not reduce model turns. Revisit when a released
Codex version renders progress or exposes model-visible notifications. If
implemented then: read `progressToken` from the request's `_meta`, send at a low
rate (e.g. 30 s), keep stdout protocol-only, and test that a missing token
produces no notification. Do not use elicitation/sampling as a completion push.

### R6 — Cancellation and stale waiters (validate, then decide)

The server already cancels on `notifications/cancelled` and on stdin EOF
(`mcp_server.py:356-359, 437-448`; tests `test_mcp.py:498-539`). The open client
gap (#26956) means a user interrupt or a client-side timeout may not reach the
server; the thread then polls until its own cap and may write a reply for an
abandoned request. Options, in order:

1. **Validate** whether the installed Codex sends cancellation on interrupt and
   on tool timeout. If it does, no change is needed.
2. If it does not: accept bounded daemon threads (they are local-only, read-only
   and die at the cap), and/or supersede a previous wait for the same
   `(project, delegation)` when a new wait arrives, with a defined result for
   the old request. This must not break intentional parallel waits or a
   `since`-based second report; a per-server waiter cap with an `isError` is a
   simpler alternative.
3. Keep the server-side cap below the client timeout (R1) so a stale thread's
   lifetime is bounded and predictable.

## 6. Caller actions available today (no AgentSync change)

1. When the user explicitly asks to wait for completion, call `wait` with
   `timeout_seconds: 270` (the current maximum), not the 240 default, and make
   it the **only** wait before deciding.
2. On `timeout`, do not immediately re-call by reflex. If the user asked you to
   stay until the report, re-call once; otherwise end the turn and hand the
   zero-token terminal wait or `agent-sync hub` to the user.
3. For multiple delegations, emit all `wait` calls in one assistant turn. Recent
   Codex treats `readOnlyHint` tools as parallel-safe; older versions serialize
   them but still return all results before the next sampling request. Keep
   per-call timeouts modest if the client serializes.
4. Do not run a long `agent-sync wait` through Codex's shell: `exec_command`
   yields after at most 30 s, and each `write_stdin` poll is a turn. A terminal
   run by the user is the zero-token path.
5. Do independent work before starting the long wait; a wait blocks the turn.
6. Use `since` only when waiting for a second report from the same session; it
   is not needed for the first report.

## 7. Proposed tests (for the implementation tasks that follow)

| Change | Tests |
| --- | --- |
| R1 env cap | `tests/test_mcp.py`: unit-test the env parser (absent -> 270, valid -> value, malformed/out-of-range -> 270, clamp); `TestConfig` expects `tool_timeout_sec = 3600` and `env = { AGENT_SYNC_MCP_MAX_WAIT = "3540" }`; assert `int(env[...]) < tool_timeout_sec`; spawn the server with a non-default env and assert `timeout_seconds = 3540` is accepted and `3541` is rejected; assert an old default env still rejects `271`. |
| R2 skill | `tests/test_mcp.py::TestSkill::test_codex_skill_content`: add the one-wait/no-narration/`agent-sync wait`/same-turn rules while keeping the existing required strings; add a check that `.agents/.../SKILL.md` equals the packaged `codex_skill.md`. |
| R3 ergonomics | `tests/test_mcp.py`: `delegate` result has `max_wait_seconds`/`since`; `wait` timeout has `session`/`elapsed_seconds`; `TestSession` timeout note assertion updated; `tests/test_completion.py`: `state()` / `_has_ended` cases (absent, started, ended, killed). |
| R4 aggregate | `tests/test_completion.py`: two locks/reports, `any` returns on the first, `all` waits for both, timeout, ended, cancellation, invalid/duplicate lists. `tests/test_mcp.py::TestWait`: subprocess with two delegations, one finishing; `ping` stays responsive; result shape and `since`; single-delegation shape unchanged. |
| R5 progress (only if implemented) | Server emits a progress line only with a `progressToken`; no token -> no line; stdout remains protocol-only; broken output still ends the server. |
| R6 cancellation | Already covered for `notifications/cancelled` and EOF; add a stale-waiter/supersede test only if that policy is adopted. |

## 8. Validation required against the installed Codex

None of these were run here; they are the minimum before adopting R1/R4/R6.

1. **Effective tool timeout:** a throwaway stdio MCP server with a `sleep`
   tool; run Codex with `tool_timeout_sec` 5 and with 3600; confirm the error
   at 5 s and success at 3600; check no undocumented cap.
2. **Long wait behavior:** `wait` with the R1 maximum (e.g. 3540 s) and a
   delegated task that finishes after ~5 min; confirm Codex keeps the call
   alive, the TUI remains interruptible, and the result arrives normally.
3. **Cancellation:** interrupt a long wait and a timed-out tool; check
   `notifications/cancelled` in the server (temporary stderr log) and whether
   the wait thread exits promptly.
4. **Late reply:** after a client timeout with no cancellation, let the server
   timeout finish; check Codex's handling of a reply for an abandoned request
   (no crash, no confusing model-visible error).
5. **Parallel waits:** two readOnly `wait` calls in one turn; measure wall time
   serial vs parallel on the installed version; confirm both results arrive
   before the next sampling request.
6. **Progress:** send `notifications/progress` from a test server; confirm the
   installed TUI/model ignores it (as expected) before deciding R5.
7. **Protocol version:** confirm the installed Codex accepts the server's
   `2025-06-18` reply when it requests a newer version.
8. **POSIX:** user-run `delegate` command + wait; confirm no `not_started` and
   that a wait before the command starts consumes the full timeout.
9. **Measurement:** compare a fixed fake task at 240 s, 270 s, 600 s and
   3540 s: count `wait` calls in the Codex rollout, record input/output tokens
   and whether compaction ran. This separates turn count from token usage and
   tests the cache caveat in §3.

## 9. Architecture notes (no change made)

- D25 ("wait blocks ... only reads local state and uses no tokens") is accurate
  **server-side**. The handoff/skill should not imply the whole loop is
  token-free: every returned wait is a client sampling turn. This is the central
  distinction for this task.
- D28's three-tool list is preserved by R4 (extending `wait`), so no architectural
  change is needed. A separate `wait_many` tool would require a D28 update and is
  not recommended for that reason.
- D28 should eventually record the client-timeout coupling and the fact that
  server-initiated notifications are not model-visible in Codex today. That is
  documentation, not a change to the decision.
- No architecture defect was found. The 270 s cap and 300 s client timeout are
  internally consistent; the issue is that they are constants rather than a
  negotiated pair.

## 10. Limitations and unresolved issues

- No real Codex, Claude/provider session or model was run; all client behavior
  is from public source/docs/issues and must be validated (§8).
- The Codex timeout defaults conflict across versions/docs (60 vs 30/120/300).
  AgentSync pins 300 in the generated table, so the effective value should be
  300 when the key is honored; this still needs a local check.
- Whether the installed Codex sends `notifications/cancelled` on interrupt and
  on tool timeout is unresolved (#26956 open; newer `main` has a cancellation
  path).
- Whether `readOnlyHint` enables parallel waits on the installed version is
  unresolved (#23750 merged 2026-05-22; older builds serialize).
- Progress/logging notifications are not model-visible upstream; the referenced
  issues are open.
- No token or wall-time measurement was made; the round-count table is
  arithmetic, not a benchmark.
- POSIX has no `not_started`; the only safe behavior today is skill guidance
  (do not wait until the user confirms the command is running).
- R1's config/env coupling cannot be enforced if a user hand-edits one value;
  the generated table keeps them consistent.
- Skill changes require `--force` for existing installations; the checked-in
  `.agents` copy must be updated with the packaged copy.
- For a large event history, a fresh wait still scans from `since=0`; R3's
  `delegate` revision is an optional local optimization, not a turn reduction.
- The full-suite run coincided with another agent's TASK-011D edits; see §11.

## 11. Tests run (actual)

Focused (the suites relevant to this review):

```text
$ python -m pytest tests/test_mcp.py tests/test_completion.py -q
120 passed, 2 skipped in 19.43s
```

Full suite, run while TASK-011D was being edited in the same working tree:

```text
$ python -m pytest -q
1 failed, 961 passed, 12 skipped in 183.71s (0:03:03)
FAILED tests/test_hub_web.py::test_cli_serve_smoke - assert 401 == 200
```

`test_hub_web.py::test_cli_serve_smoke` is in the web-hub token/auth area that
the concurrent TASK-011D work was changing (the file's line numbers moved during
the run); it is unrelated to `mcp_server.py`/`completion.py` and was not
investigated or fixed, per this task's scope. The focused MCP/wait suites passed
both before and after. `README.md` also shows an external, unstaged TASK-011D
edit; I did not touch it.

## 12. Files changed

- `Docs/Handoffs/TASK-012-codex-wait-efficiency.md` (this file).

No code, tests, configuration, architecture, skill copies, README or packaged
assets were changed. No `agent-sync publish`, no delegation, no network or LLM
call was made by the tool during this review. `agent-sync finish` is run as the
final step to report this handoff.