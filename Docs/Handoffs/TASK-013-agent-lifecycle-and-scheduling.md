# TASK-013 handoff — agent lifecycle and provider-slot scheduling

Status: **complete (analysis and design only).** No source, test, configuration,
architecture, skill, README or packaged asset was changed. Only this handoff was
written. No other agent or provider session was launched, no model or API key was
used, AgentSync made no network call, and nothing was published with
`agent-sync publish` (per the task). `agent-sync finish` is run as the final step
because the task explicitly requires it.

- Task: `Docs/Tasks/TASK-013-agent-lifecycle-and-scheduling.md`
- Reviewed revision: commit `5adca7b3a95efbb4e36efcb56f2256dc47f08414`
  ("Add AgentSync web hub and delegation workflow"), AgentSync event revision
  27. The working tree also contains concurrent, unstaged TASK-011C/011D/012/014
  changes (`README.md`, `hub.py`, `hub_web.py`, `app.js`,
  `test_hub_web.py`, and other handoffs). Those are not mine, were not touched,
  and are noted only where they affect a citation.
- Read: `Docs/Architecture.md` (D24–D29), `src/agent_sync/delegate.py`,
  `locks.py`, `completion.py`, `main_session.py`, `mcp_server.py`, the
  delegate/start/wait paths in `cli.py`, `hub.py` (labels and lock probing),
  `src/agent_sync/data/providers.json`, `README.md`, and
  `tests/test_sessions.py`, `test_completion.py`, `test_delegate.py`,
  `test_mcp.py`, `test_hub.py` (plus the lock-label tests in
  `test_hub_web.py`).
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, pytest 7.4.3.
- Method: static source and path tracing, plus the focused test suites in §11.
  No real Windows console, Claude/provider session, model or key was exercised;
  the console-close behavior in §4 is therefore a design based on source and
  documented Windows console semantics, not a measurement.

## 1. Verdict and recommendations

The three lifecycle signals are **already separate in the code**:

- a completion report is a `task_completed` event published by
  `agent-sync finish`;
- process exit is claude ending and the wrapper returning from `_run_claude`;
- slot release is the `locks.slot` context exiting (or the OS releasing the lock
  when the process is killed).

Today the slot and the delegation lock are released **before** the console pauses
for Enter, so a finished console costs no capacity; it only accumulates as a
window. Automatic closure is therefore a hygiene/UX feature, not a scheduling
fix, and should be **opt-in and gated on a clean exit plus a matching report**,
with a short review dwell and the current pause preserved on errors.

The provider-slot queue is a **polling race**, not a fair queue. `locks._take_slot`
hands a free slot to whichever waiter wakes first; D26 explicitly says “Order is
not guaranteed”, and the hub can only say “started (lock held; may be queued)”.
There is no queue identity, position, cancellation, or slot attribution. A FIFO
ticket queue layered over the existing OS-lock design gives ordering, crash
recovery, and visibility without a new database or network.

There is a real **capacity deadlock**: a main session started on `qwencloud`
holds one of the three qwencloud slots for its whole lifetime; if it delegates
to `qwencloud`, the child needs another slot, and the parent cannot release its
slot while it waits. D24's “delegated sessions cannot delegate” guard does not
prevent main→delegated same-provider nesting. With `max_sessions = 1` (or all
slots held by waiting main sessions) the child waits forever while `wait`
returns timeouts. Recommended mitigation: fail fast in `delegate` when a main
session on the target provider would have to queue, and document the safe
patterns (native parent, top-level coordinator, raise/reserve the limit).
A separate-limit or reserved-slot rule is the longer-term architecture fix.

**Recommended phasing** (details in §8): (1) opt-in auto-close and a
report-lookup helper; (2) FIFO tickets with identity, cleanup and read-only
visibility; (3) same-provider deadlock fail-fast; (4) an approved D26 amendment
(limits by class or a reserved child slot) and a top-level fan-out policy.

## 2. Current behavior, source-confirmed

| Topic | Evidence | Current behavior |
| --- | --- | --- |
| Delegation model (D24) | `Architecture.md:68`; `delegate.py:647-652` | A delegation is a full interactive Claude Code session against another provider; `_refuse_nested` rejects a delegated session (`AGENT_SYNC_DELEGATED`) and its subprocesses. Main sessions are not marked delegated and may delegate. |
| Main sessions (D24/D26/D27) | `Architecture.md:68,85,87`; `main_session.py:206-213` | `agent-sync start` runs a main session on any configured model and holds a provider slot for the entire claude process. `AGENT_SYNC_MAIN` (model, permissions, effort, project) is inherited by Claude's tools and hooks (`main_session.py:21,64-70,206`). |
| Windows launch | `delegate.py:722-745`; tests `test_delegate.py:868-918,1333-1372` | `launch` spawns `agent-sync delegate --here` with `CREATE_NEW_CONSOLE` and returns at once; the child window re-runs all preflight checks. Its PID is reported but not persisted. |
| POSIX launch | `delegate.py:725-731`; `test_delegate.py:1313-1331` | Nothing starts; the command is printed for the user to run in their own terminal. There is no owned window to close. |
| Console pause | `delegate.py:512-546` (`pause` at 542-545); `test_delegate.py:856-866,1333-1372` | After claude exits, the window prints “Press Enter to close this window.” and blocks on stdin indefinitely. The real-console test asserts the child is still alive at that point. |
| Slot acquisition | `locks.py:29-70`; `delegate.py:459-473,539-541`; `main_session.py:207` | A `gate` lock serialises counting; a waiter takes the first unlocked `*.slot` or creates `{used}.slot`; if `used >= limit` it sleeps `poll` (default 2 s) and retries. `on_wait` prints once. |
| Lock/slot release before pause | `delegate.py:538-545`; Python `with` semantics | `with tracked, slot:` exits the slot first, then the delegation lock, **before** the `finally` pause. A killed process releases both through the OS. |
| Completion report (D25) | `completion.py:152-187`; `Architecture.md:70-83` | `finish` publishes `task_completed` with `task`, optional `handoff:`, and `delegation:` references; changed files and verification are self-reported. |
| Wait semantics (D25) | `completion.py:190-214`; `test_completion.py:29-70` | Polls events and the delegation lock. A matching report wins (“finished”); an unlocked, non-empty lock is “ended”; Windows returns “not_started” after `START_GRACE=60 s`; otherwise “timeout”. The lock is checked before the events so a just-before-exit report is not missed. |
| Queue visibility today | `hub.py:76-81,343-359,387-421`; `test_hub.py:291-348` | A held delegation lock is labelled `started (lock held; may be queued)`, never “running”. There is no count, position, identity or ETA, and a queued window already holds its lock because `completion.running` is entered before the slot. |
| Not in current release | `README.md:267` (HUB-001 note) | “queue positions and slot attribution” are explicitly deferred. |
| MCP delegation | `mcp_server.py:236-257,260-273` | `delegate` checks and launches, then returns immediately with `verified: false`; `wait` blocks in a cancellable thread. No MCP tool can close, cancel or inspect a queued session. |
| MCP cancellation | `mcp_server.py:356-359,424-449`; `test_mcp.py:498-539` | `notifications/cancelled` and EOF stop the **wait thread**, not the delegated session or its slot/queue position. |
| Provider limit | `data/providers.json:4`; `delegate.py:206-242`; `README.md:170-183` | Shipped limit: `qwencloud: 3`, shared by all three qwencloud models. A user-level `~/.agent-sync/providers.json` can lower/raise it or set `null`. The native `claude` provider has no limit. Only AgentSync-started sessions are counted. |
| Tests | `test_sessions.py:15-89` | A killed holder frees its slot; a lowered limit counts all running locks; eight simultaneous threads never exceed the limit. The tests do not assert arrival order. |
| Cross-platform locks | `locks.py:12-26` | Windows uses `msvcrt.locking` on one byte; POSIX uses `flock`. Both are released when the process dies. POSIX locks are advisory; Windows byte-range locks are mandatory between cooperating processes. |

What is already sound:

- The OS, not coordinated shutdown, proves that a session ended; a killed
  session releases its slot and lock (`test_sessions.py:51-58`,
  `test_completion.py:46-64`).
- A report made just before exit is checked before “ended”
  (`completion.py:199-208`).
- A queued window is honestly labelled “may be queued” and never “running”
  (`test_hub.py:321-348`).
- A finished but paused console does not block capacity, because both locks are
  released before the pause.

## 3. Report, process exit and slot release are three different things

| Signal | Produced by | Observed through | Does it imply the others? |
| --- | --- | --- | --- |
| completion report | `agent-sync finish` (`completion.py:152-187`) | `task_completed` event with `delegation:<id>`; `wait` returns `finished` | No. It can be published while claude continues; it is a claim, not proof (D25); it does not release a slot. |
| process exit | claude terminates; `_run_claude().wait()` returns (`delegate.py:492-501`) | The wrapper returns; the OS releases the delegation lock; `wait` sees `ended` once the lock is closed | No. Exit code 0 does not prove the task succeeded or reported; the report may be missing. |
| slot release | the `locks.slot` context exits, or the process is killed (`locks.py:58-70`) | Another waiter's `_take_slot` finds the slot unlocked | No. Capacity can free before claude's window finishes reviewing, and while the report does not exist. |

Consequences that matter for the design:

1. **Do not close or keep a console based on a slot.** The slot is already
   released before the pause; closing later changes no capacity.
2. **Do not close on the report alone.** The report can precede the process exit
   and can be published for a failed task (“also if you could not complete”).
   Closing then would cut the final transcript and hide the failure.
3. **Do not equate “ended” with a completed task.** `wait` returns `ended` when
   the completion lock closes, which happens even if the console is still open
   and even if the agent never called `finish`. `ended` means “the session is
   gone”, not “the work is done”.
4. **Cancellation is process death.** Today the only way to cancel a queued or
   running delegation is to close its window; the parent's `wait` timeout does
   not cancel anything. `notifications/cancelled` only stops an MCP waiter.
5. Auto-close is a **post-exit** decision; it should never be a mid-run reaction
   to the `finish` event.

## 4. Automatic closing of finished delegated consoles

### 4.1 Why the window stays open now

`run_here` receives `pause=True` only for the window child
(`delegate.py:757-761`; the marker is `AGENT_SYNC_DELEGATE_WINDOW`,
`delegate.py:46-47,735-736`). The `finally` block always prints the Enter prompt
and reads a line (`delegate.py:542-545`). The documented reason is to keep
errors readable; the README states the window “stays open until Enter after
Claude exits” (`README.md:67`). The process is detached, and no PID or window
handle is persisted, so the parent cannot close it later.

### 4.2 Criteria for a safe close

Introduce an **opt-in** policy (default off) with a pure decision, evaluated
only after claude exits and only in a real Windows console:

| Condition | Action |
| --- | --- |
| not a window child (POSIX, plain `--here`, piped invocation) | never auto-close; keep today's behavior |
| claude exit code ≠ 0 | keep the window open; print the exit code; wait for Enter |
| exit code = 0, no matching `delegation:<id>` report | keep the window open; say “no report was recorded”; wait for Enter |
| exit code = 0 and matching report | print “Report received. Closing in N seconds; press Enter to keep this window open.”; on timeout close, on Enter keep the window open (then the normal Enter-to-close) |
| report lookup fails (missing/locked/newer DB, etc.) | treat as “no report”; keep open and print why |
| no AgentSync project (no delegation id; `prepare` sets `delegation=None`, `delegate.py:711-715`) | keep the window open; auto-close is not report-gated and this mode stays manual |

Defaults: dwell `N = 30 s` (configurable, `0` allowed for tests), opt-in via
`delegate --close-on-finish` (and optionally a user-level env for MCP launches).
The dwell is the “review time”; a report is still a claim, so the dwell is not
verification.

Implementation notes:

- The check must run **after** `_run_claude` returns, not when the report event
  appears, so the agent's final message is visible.
- Reuse the reference-matching rule from `completion.wait` rather than adding a
  second definition of “finished” (new helper, e.g.
  `completion.report_event(sync, delegation, since=0)`).
- Open the database read-only (`AgentSync.open_readonly`, `core.py:191-199`)
  after checking the schema; if it cannot be opened, keep the window open.
  The scan is local and token-free. For a long history, pass the launch
  revision as `since` (optional; TASK-012 R3 also proposes returning it).
- The dwell can be implemented with a daemon thread reading stdin and
  `join(N)`, or with `msvcrt.kbhit`/`getwch` on Windows. A daemon `readline`
  thread is simpler, cross-platform in code, and testable with a fake stdin;
  gate it on `WINDOW_ENV` + `sys.stdin.isatty()`.
- **Do not** force-close another process's console with `WM_CLOSE` or a job
  object in phase 1. Natural console closure happens when the last attached
  process exits. If claude leaves an orphan attached, the window will persist;
  that is preferable to killing a process tree that may still be doing work.
- **Do not** apply this on POSIX. The user's terminal belongs to the user; the
  process must never close it.
- Preserve the exit code and all output. Auto-close changes only the final
  wait-for-Enter; it must not swallow an error or make the wrapper return early
  while claude's children still write.

### 4.3 Acceptance checks

1. Default (flag absent): the window still waits for Enter; the existing
   `test_new_window_gives_claude_a_real_console` behavior is unchanged.
2. Opt-in + exit 0 + matching report: the wrapper returns after the dwell; the
   parent `wait` still returns `finished` with the same event; the slot was
   already released before the dwell.
3. Opt-in + non-zero exit (even with a report): the window waits for Enter.
4. Opt-in + exit 0 + no report: the window waits; `wait` observes `ended`
   (the lock is already released) while the window remains open.
5. Report for another delegation or a second report with `since`: ignored /
   handled by the same reference rule.
6. Database missing, locked, or schema newer: stays open, with a one-line
   reason; no traceback.
7. POSIX: flag has no effect; never close the invoking terminal.
8. Enter during the dwell keeps the window open; a second Enter closes it.
9. Unit-test the pure decision table and the helper; add one subprocess
   `--here` test with a fake report and a short dwell. A real-console timing
   test is optional and inherently flaky.

### 4.4 Tradeoffs

- Opt-in avoids surprising users who want to read a failure.
- The report gate means a task whose agent forgot `finish` never auto-closes;
  that is the safe choice, but it does mean `finish` becomes part of the close
  contract. The prompt already requires it (`delegate.py:61-65`) and
  `Bash(agent-sync finish *)` is pre-approved (`delegate.py:66-67`).
- A report can be a failed-task report; auto-close still closes. The dwell and
  “a report is not proof” text mitigate, but do not remove, that risk.
- Windows-only; POSIX users must close their own terminal (they already do).
- If claude or a child keeps the console attached, natural closure may not
  happen; do not force it.

## 5. A fair queue at the provider limit

### 5.1 What the current algorithm guarantees

`_take_slot` (`locks.py:29-55`) gives:

- mutual exclusion through a `gate` lock;
- live counting by probing every `*.slot` lock, so a lowered limit is honored
  (`test_sessions.py:60-69`) and a killed holder frees capacity
  (`test_sessions.py:51-58`);
- no ordering: every waiter sleeps 2 s and races for the gate and the first
  free slot. D26 says “Order is not guaranteed” (`Architecture.md:85`);
- no identity, no queue position, no ETA, no cancellation API, no slot
  attribution. The only observable is a held delegation lock labelled “may be
  queued” (`hub.py:76-81`), and `README.md:267` defers queue positions.

Starvation is possible in principle (a waiter can repeatedly lose the race),
and a burst of arrivals can let a later arrival take a freed slot before an
earlier waiter wakes. A live-but-hung oldest waiter would also block a strict
FIFO queue forever; that is a policy choice, not something a ticket can fix.

### 5.2 Requirements for the design

| Requirement | Design |
| --- | --- |
| identity | each waiter records `main:<run id>`, `delegation:<12 hex>`, or `here:<pid>`; the main session's UUID can change on `/clear`/`/resume` (`main_session.py:64-70`), so prefer a stable per-process run id for the ticket |
| ordering | FIFO by ticket creation under the gate; no reliance on filesystem timestamps or wall clocks |
| cancellation | closing the window/process releases the ticket lock; the next gate holder deletes the dead ticket. Optional marker-based cancel is deferred; `wait` timeout must not cancel. |
| crash recovery | OS file locks: a dead waiter's ticket is unlocked; admission cleans unlocked tickets. Slots and the gate already survive kills. |
| visibility | a read-only inspect of holders (slot + owner sidecar) and waiters (tickets, position, age); no writes from the hub; bounded probes like `WEB_LOCK_PROBE_LIMIT` |
| Windows/POSIX | same file primitives and `try_lock`; tolerate `PermissionError` when unlinking an open ticket on Windows; never unlink a live (locked) ticket; write identity before locking a zero-length ticket if the platform is unreliable there (the hub has a size-0 guard, `hub.py:343-359`) |

### 5.3 Proposed ticket algorithm

Directory layout (user-level, per provider, same hash as today,
`delegate.py:471-473`):

```
~/.agent-sync/slots/<provider-hash>/
  gate                      # existing admission mutex
  0.slot 1.slot ...         # existing locked slot files
  owners/<n>.owner          # optional sidecar: identity of the holder
  queue/<seq>.wait          # FIFO tickets, locked by their owner
```

Waiter algorithm:

1. Under `gate`, create the next ticket (`seq` from the queue listing or a
   counter; all creation is serialised by the gate), write the identity, lock
   the ticket, release the gate. Keep the ticket open/locked while waiting.
2. Loop: take the gate; delete every unlocked ticket (dead owners); if this
   ticket is the oldest live one, try `_take_slot` (refactored to run while the
   gate is already held); if a slot is obtained, delete this ticket and release
   the gate; otherwise release the gate and sleep.
3. Use the existing slot handle as the authority; closing it releases the
   slot. Do not rely on the ticket alone for capacity.
4. On cancellation (KeyboardInterrupt or normal exit), unlink the ticket in a
   `finally` (best effort). A crash leaves an unlocked ticket, which step 2
   removes.

Why this is fair: a new arrival cannot take a freed slot while an older live
ticket exists, because admission and “am I oldest?” are decided under the same
gate. The oldest live waiter admits itself on its next poll (up to `poll`
latency). This is FIFO, not a guarantee against a live-but-hung head.

Compatibility: keep slot files as the source of truth, so a stale waiter from
an older AgentSync version that still calls the old `_take_slot` can bypass the
ticket order. Fairness is therefore best-effort during a mixed-version
transition. State that in the release notes.

Cancellation semantics to document:

- closing a queued window = cancel; the parent's `wait` then reports `ended`
  once the delegation lock is released;
- `notifications/cancelled`/MCP timeout affects only the waiter;
- an optional queue marker or `agent-sync` cancel command is future work, and a
  read-only hub must not write one (D29).

Visibility:

- `delegate --list` already loads providers and shows the limit; add
  “in use” and “waiting” counts from a read-only probe. This is user-level and
  needs no project database.
- The terminal/web hub can show a bounded per-provider queue section and
  owner labels. Those are live observations independent of the event revision,
  consistent with D29 and PLAN-002 C2. Adding web-contract fields must be
  coordinated with the TASK-011D contract tests.
- Hub probes must never create a ticket or delete a dead one; cleanup stays in
  the admission path.

Windows/POSIX differences:

| Concern | Windows | POSIX |
| --- | --- | --- |
| lock primitive | `msvcrt.locking`, 1 byte; mandatory between cooperating processes | `flock`; advisory |
| deleting an open ticket | fails with a sharing violation; only delete unlocked (closed) tickets, and catch `OSError` | unlink of an open file is allowed; still only delete unlocked tickets for correctness |
| zero-length lock | the hub already guards size 0 (`hub.py:343-359`); write identity before locking to avoid ambiguity | flock works on an empty file |
| console | per-window tab/console; auto-close can be opt-in | user-owned terminal; never close it |
| process death | OS closes handles | OS closes descriptors |

### 5.4 Acceptance checks

1. With limit 1, start A, B, C in that order; kill A; B gets the slot before C
   (record admission order, not just peak concurrency).
2. Kill a waiter while queued; its ticket disappears within one poll and C
   proceeds; no stale ticket blocks the queue.
3. Simulate a crash between ticket creation and lock (an unlocked ticket
   created under the gate); admission removes it.
4. Lower the limit from 3 to 1 while three sessions run; new waiters wait until
   two end (the existing counting test must still pass).
5. Two providers do not block each other; `null` still means no slot and no
   ticket.
6. Repeated cancelled runs leave no unbounded `queue/` growth.
7. Identity and positions are visible; a read-only inspect creates nothing,
   deletes nothing, and respects a probe bound.
8. Windows: no `PermissionError` escapes; POSIX: the same tests pass under
   `flock`.
9. Mixed versions: an old slot-only waiter can bypass the queue; document it as
   a transition limitation rather than a correctness claim.

### 5.5 Tradeoffs

- More files and gate work per admission; every poll re-lists the queue. Bound
  the directory scan and clean up often.
- A hung oldest waiter stalls everyone behind it. There is no safe automatic
  expiry (that would break “wait until a slot is free”); visibility lets a
  human close it.
- A FIFO guarantee requires a D26 wording update (or an explicit decision that
  `D26`'s “order is not guaranteed” permits a stronger guarantee). The
  implementation task should not change the architecture silently.
- The queue is per user home. If two shells resolve different `~` values
  (e.g. Git Bash `HOME` vs Explorer `USERPROFILE`), they use different slot
  directories and can exceed the provider limit. This risk already exists for
  the current slot design (`delegate._home()`); document it.
- No security boundary: a hostile local process can ignore the locks. This is
  the same trust model as D8.

## 6. The same-provider capacity deadlock (D24/D26)

### 6.1 Mechanism

- D24: delegation starts a full interactive Claude Code session against another
  provider; delegated sessions cannot delegate (`delegate.py:647-652`); a main
  session may be on any provider (`Architecture.md:68`).
- D26: `max_sessions` limits sessions per provider **including main sessions**
  (`Architecture.md:85`); the shipped qwencloud limit is 3
  (`data/providers.json:4`).
- A main session on qwencloud acquires its slot around the whole claude process
  (`main_session.py:207-213`). It keeps that slot while Claude runs, while
  Claude calls `agent-sync delegate`, and while Claude later blocks in
  `agent-sync wait ID`.
- The delegated child on qwencloud must acquire another qwencloud slot
  (`delegate.py:459-473,761`). It queues in its console.
- With `max_sessions = 1`, the child can never start: the parent holds the only
  slot and will not release it while waiting. With three slots held by three
  main sessions that each wait on a qwencloud child, the same deadlock occurs.
  With fewer waiting parents, it is head-of-line blocking/starvation rather
  than a permanent deadlock, but still opaque: the parent sees `timeout`, the
  child says “waiting”, and the hub says “may be queued” indefinitely.

Why D24's no-nesting rule does not save us: it only checks
`AGENT_SYNC_DELEGATED`, which main sessions do not set
(`delegate.py:279-284,647-652`). The only same-provider parent/child path is
main→delegated. MCP `delegate` calls are issued by a non-session stdio server
(§2), so they do not add a parent slot; Claude Code in-session subagents also
add no AgentSync slot.

`wait` is not the culprit: it holds no slot and is read-only
(`completion.py:190-214`). The parent's slot is held by the `agent-sync start`
process; a child `wait` command cannot release it, and there is no IPC to do so.
Making `wait` release the parent's slot would require a signal from Claude and
would risk over-admitting while Claude is still generating.

### 6.2 Options, in order of risk

1. **Operational (no code):** run the main session on the native `claude`
   provider (no `max_sessions` entry, so `_session_slot` is a no-op,
   `delegate.py:461-463`) and delegate to qwencloud; or use a top-level
   coordinator (user shell, Codex MCP) that holds no slot; or raise the limit
   within the provider plan. Document this in README/guide.
2. **Fail fast (small code):** when `delegate` is invoked from a main session
   (`AGENT_SYNC_MAIN` is inherited by Claude's tools) whose provider equals the
   target provider, and no slot is immediately obtainable, raise a
   `DelegationError` before opening a window, with the suggestion list. The
   child should apply the same check as a race guard. To know the target
   provider without guessing, add the provider name to `MAIN_ENV` (today it
   holds model/settings/project, `main_session.py:206`).
   - Condition: caller is a main session on provider P, target is P, and
     `used >= limit` (no immediate slot). A conservative rule can be refined
     with slot attribution: refuse only if every holder is a main session (no
     delegated session can free capacity on its own).
   - `--allow-queue` (opt-in) should preserve the old waiting behavior for
     users who know sibling sessions will end.
   - This is a liveness guard, not a fairness feature. It does not change D26.
3. **Reserved capacity (medium):** reserve one slot for delegated children:
   main sessions may occupy at most `limit - 1`; if `limit = 1`, a main session
   on that provider cannot delegate (or cannot start a main session at all).
   This requires a D26 amendment and a policy for `null`.
4. **Separate limits (architecture, medium/large):** add
   `max_delegated_sessions`/`max_main_sessions`, or exclude main sessions from
   the provider limit. This gives clear capacity semantics and removes the
   deadlock, but changes the meaning of the existing user-facing
   `max_sessions` and needs a migration/validation story.
5. **Parent releases its slot while waiting (large):** a cooperating
   `main_session` process would have to observe a “waiting” signal from Claude
   and release/reacquire its slot. This is complex, racy (Claude may still be
   generating), and not recommended for the near term.

### 6.3 Acceptance checks

- Simulated main session (`AGENT_SYNC_MAIN` with provider P), limit 1, own slot
  held → `delegate` fails within a second with an actionable message and no
  window/Popen call.
- Same setup with `--allow-queue` → the child queues exactly as today.
- Cross-provider parent → proceeds normally; free slot → proceeds normally.
- MCP `delegate` from the same setup returns an `isError` result with the same
  message, not a hang.
- The failure path leaves no window open without a readable pause (see §4).
- A true three-parent/three-slot scenario is documented as deadlock; a
  multi-process test is optional and slow.

## 7. In-session subagents vs nested AgentSync delegations; bounded fan-out

| Dimension | Claude Code in-session subagent | AgentSync delegation |
| --- | --- | --- |
| process/session | inside the parent Claude process; same provider/profile | separate interactive Claude process and console |
| AgentSync slot | none; not counted by `_take_slot` | one provider slot per session |
| lifecycle | parent owns it; no `finish`/`wait`/delegation ID | own delegation id, `finish`, `wait`, hub lock state |
| isolation | shared context/parent; less independent | separate context and failure domain |
| nested rule | allowed inside a delegated or main session (D24 guards only `agent-sync delegate`) | refused from a delegated session (`AGENT_SYNC_DELEGATED`) |
| report | none unless the subagent calls AgentSync via Bash | `task_completed` claim linked to the delegation |
| capacity | no AgentSync slot, but its API calls still count against the provider at the HTTP level | slot-limited locally |

Important caveat: `max_sessions` counts **sessions**, not concurrent model
requests. In-session subagents are capacity-safe from AgentSync's point of view,
but the provider may still throttle if many subagents generate requests inside
one counted session. AgentSync cannot observe or limit that; the local limit is
a proxy, not a full provider-concurrency guard.

Bounded top-level fan-out:

- **Recommended safe pattern:** a coordinator that holds no AgentSync slot
  (user terminal, Codex MCP, or a script) starts at most `max_sessions`
  top-level delegations; the FIFO queue orders them. There is no parent slot to
  deadlock. This is the natural way to parallelize independent tasks.
- **Main-session coordinator:** either run the parent on a provider with no
  limit (native `claude`), delegate to a different provider, or bound children
  to the remaining capacity and fail fast when none remains. A fire-and-forget
  main session still holds its slot, so “bounded” must be user-wide, not just
  per parent.
- **One delegated batch task using in-session subagents:** one slot and one
  report, good for parallel exploration inside a single well-specified task;
  less isolation, shared context, and no per-subagent reports.
- **Do not** re-enable nested AgentSync delegation as a capacity workaround.
  It multiplies slots and the deadlock risk; D24 deliberately refuses it.

Longer-term architecture directions (all require approval and are not applied
here):

- amend D26 to state FIFO admission and to split or reserve capacity by class;
- record the provider name in `MAIN_ENV` and document that same-provider
  nesting is unsupported at the limit;
- add a user-level `agent-sync` queue/status view and queue positions in the
  hub;
- keep the no-network, stdlib, Windows/POSIX constraints; no scheduler daemon
  or preemption of running sessions.

## 8. Phased design (file-level changes, acceptance, tradeoffs)

### Phase 1 — Separate the report and make closure opt-in

Files:

- `src/agent_sync/completion.py`: add a focused `report_event(sync, delegation,
  *, since=0)` (or `has_report`) using the same reference match as `wait`;
  no change to `wait` semantics.
- `src/agent_sync/delegate.py`: thread a `close_on_finish` policy (and dwell)
  through `Plan`, `here_command`, `run`, `run_here`; add a pure
  `close_action(exit_code, has_report, opted_in, is_window)`; in the `finally`
  at 542-545, keep the current pause on error/no-report and run the dwell only
  on the eligible path.
- `src/agent_sync/cli.py`: `--close-on-finish` / optional
  `--close-after SECONDS` on `delegate`; guide text (`cli.py:128-135`).
- `src/agent_sync/mcp_server.py` (optional, phase 1b): an optional boolean
  `close_on_finish` argument. `_check_arguments` (`mcp_server.py:192-213`)
  currently has no boolean branch, so this needs a small extension; keep the
  three-tool list unchanged. Defer if D28/schema churn is undesirable.
- `README.md`: the window paragraph (`README.md:59-70`); state that closure is
  opt-in, Windows-only, report-gated, and never happens on errors.

Acceptance: §4.3. Tradeoffs: §4.4; the main residual risk is hiding a
failed-task report (dwell only), and the flag is per-delegation rather than a
global default.

### Phase 2 — FIFO ticket queue with identity, cleanup and visibility

Files:

- `src/agent_sync/locks.py`: refactor `_take_slot` to run while the gate is
  held; add ticket creation/locking/cleanup and a FIFO admission loop in
  `slot()`; add a read-only `inspect_slots(directory, limit)` (holders, owners,
  waiters/positions); keep the existing `slot(directory, limit, on_wait, poll)`
  signature compatible and add keyword-only `identity`.
- `src/agent_sync/delegate.py`: `_session_slot` passes
  `delegation:<id>` (or `here:<pid>`) and keeps the existing user message;
  use a shared provider-directory helper.
- `src/agent_sync/main_session.py`: pass a stable `main:<run id>` identity
  (note `/clear` can change the Claude session id; prefer the start-process id
  or add a run id to `MAIN_ENV`).
- `src/agent_sync/hub.py` (and the web overview if in scope): a bounded,
  read-only provider-queue section with live positions/owners; no writes, no
  new ticket/slot creation; keep the existing “may be queued” honesty label.
- `Docs/Architecture.md` D26: **follow-up, not edited here** — record FIFO and
  the identity/visibility contract if the project decides to guarantee order.

Acceptance: §5.4. Tradeoffs: §5.5; the main residual risks are a hung head,
mixed-version bypass, and extra poll I/O.

### Phase 3 — Same-provider fail-fast

Files:

- `src/agent_sync/main_session.py`: add the provider name to `MAIN_ENV`
  (`main_session.py:206`).
- `src/agent_sync/delegate.py`: in `prepare`/`run` (before `launch`), detect a
  main-session caller (`AGENT_SYNC_MAIN`), same provider, no immediately free
  slot; raise an actionable `DelegationError` unless `--allow-queue`. The child
  `--here` path applies the same guard as a race check. Reuse the phase-2
  `inspect_slots`/owner data to avoid false positives where possible.
- `src/agent_sync/cli.py`: `--allow-queue` and guide text.
- `README.md`: the session-limit section (`README.md:170-183`) with the safe
  patterns (native parent, top-level coordinator, raise the limit).
- `Docs/Architecture.md` D24/D26: follow-up note that same-provider
  main→delegated nesting at capacity is unsupported.

Acceptance: §6.3. Tradeoffs: a conservative refusal can reject a delegation
that would have started after an unrelated session ended; the override keeps
the old behavior; no change to the provider plan.

### Phase 4 — Architecture decision (approval required)

- Choose between a reserved child slot and split limits (D26 amendment); define
  behavior for `null`, mixed main/delegated load, and per-user `~` resolution.
- Decide whether FIFO is a guarantee or an implementation detail.
- Decide whether queue positions/attribution become part of the hub contract
  (D29) and which surface (terminal, web, `delegate --list`).
- Do not add a daemon, network, preemption, or PID-based liveness; keep the OS
  lock as the crash-recovery primitive.

## 9. Assumptions

- `finish` is called before the delegated process exits (the prompt says “as
  your very last step”, `delegate.py:61-65`). If it is not, auto-close simply
  does not trigger.
- A matching `delegation:<id>` reference identifies the report; IDs are 12
  lowercase hex and generated per delegation (`completion.py:33-39`). The hidden
  `--delegation` override could reuse an ID, but the normal flow does not.
- The new console's wrapper is the only long-lived process attached to the
  console on the success path; natural closure follows when it exits. If claude
  leaves an orphan attached, the window persists.
- `AGENT_SYNC_MAIN` is inherited by Claude's Bash tool inside a main session
  (the hook code relies on the same inheritance, `main_session.py:64-70`), so a
  deadlock guard can identify the caller.
- Provider concurrency is approximated by local session slots; the provider may
  impose its own limits, and in-session subagents are not counted.
- All cooperating processes share the same user home/slot directory.
- The architecture is authoritative; any D26 change is a follow-up requiring
  approval, not part of this analysis.

## 10. Limitations and unresolved issues

- No real Windows console, Windows Terminal tab, provider session or model was
  run. The natural-close behavior, `msvcrt`/thread dwell behavior, and
  Windows Terminal's tab lifetime need a manual validation pass.
- The deadlock is reasoned from the source and the shipped limit; no
  multi-session reproduction was run (it would require real sessions and time).
- FIFO ordering cannot be enforced against an older AgentSync process that
  still uses the old `_take_slot`; mixed-version fairness is best-effort.
- A live-but-hung oldest waiter blocks the FIFO queue; no safe automatic
  expiry was found. Closing the window is the cancellation path.
- The hub is read-only (D29), so it cannot cancel or reorder; any cancellation
  marker would need a non-hub writer and a new command/contract.
- A report is a claim (D25). Auto-close can close on a report that says the
  task failed; the dwell and the “review the handoff and changes” text do not
  verify anything.
- The report lookup scans events (no reference index). It is local and small
  in normal use, but a long project history makes it O(history); passing the
  launch revision would bound it.
- The parent's exit code is claude/cmd's code (`delegate.py:492-501`); a model
  failure can still exit 0. Exit code is a necessary but not sufficient gate.
- `max_sessions` counts sessions, not API requests; it does not prevent the
  provider from throttling concurrent subagents or tool-driven requests.
- Different `~` resolution between Git Bash and Windows GUI can split the slot
  directories and exceed the intended provider limit. This is pre-existing.
- The working tree contained concurrent TASK-011D edits to `hub.py`,
  `hub_web.py`, `app.js`, `test_hub_web.py` and `README.md`; my citations to
  those files are as of this review and their line numbers may move. I did not
  touch them, and the focused suites I ran cover the lifecycle modules, not the
  web hub.
- No full-suite run was made (analysis-only scope; concurrent edits make it
  noisy). The focused results are in §11.

## 11. Tests run (actual)

Focused suites, on the working tree described above:

```text
$ python -m pytest tests/test_sessions.py tests/test_completion.py -q
42 passed, 2 skipped in 8.00s

$ python -m pytest tests/test_delegate.py tests/test_hub.py -q
189 passed, 3 skipped in 25.93s

$ python -m pytest tests/test_mcp.py -q
90 passed in 13.88s
```

Total: 321 passed, 5 skipped. No test was added or changed. The skipped tests
are platform-conditional (`not_started` on non-Windows, the real-console test
on non-Windows, and the POSIX outer test on Windows).

## 12. Files changed

- `Docs/Handoffs/TASK-013-agent-lifecycle-and-scheduling.md` (this file).

No code, tests, configuration, architecture, skill copies, README or packaged
assets were changed. No `agent-sync publish`, no delegation, no other agent and
no network or LLM call was made by the tool during this review. `agent-sync
finish` is run as the final step to report this handoff.