# TASK-017 handoff — fair provider slot admission

Status: **complete.** Implemented the first scheduling slice of TASK-013 inside
`locks.py`: ticket-based oldest-first admission among upgraded (ticketed)
waiters, stale-ticket recovery after process death, and cancellation cleanup.
The `slot()` API and the provider-global capacity lock behavior are preserved.

- Task: `Docs/Tasks/TASK-017-provider-admission-queue.md`
- Design basis: `Docs/Handoffs/TASK-013-agent-lifecycle-and-scheduling.md` §5
  (FIFO ticket algorithm), `Docs/Architecture.md` D24/D26.
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, pytest 7.4.3.
- Scope kept: only the three allowed files were written. No CLI, delegate,
  completion, hub, README or architecture edit; no commit, no
  `agent-sync publish`, no delegation, no network or LLM call by the tool.
  All earlier working-tree edits (TASK-011C/011D/012/013/014/015/016 files,
  including concurrent in-flight edits to `delegate.py`, `completion.py`,
  `cli.py`, `mcp_server.py`, `test_delegate.py`, `test_completion.py`,
  `test_mcp.py`, `codex_skill.md`) were left untouched.

## 1. Files changed

| File | Change |
| --- | --- |
| `src/agent_sync/locks.py` | Gate context manager; `_take_slot` split into a gate-taking wrapper and `_take_slot_locked` (unchanged slot scan); ticket create/lock/drop, dead-ticket reaping, FIFO admission; `slot()` gains keyword-only `identity=None`. `try_lock` unchanged. |
| `tests/test_provider_queue.py` | New: 13 tests (threads + real subprocesses) covering ordering, capacity, cleanup, metadata and cross-process handoff/crash. |
| `Docs/Handoffs/TASK-017-provider-admission-queue.md` | This handoff. |

## 2. Design

Directory layout (unchanged location, `~/.agent-sync/slots/<provider-hash>/`):

```
gate                # existing admission mutex, now a context manager
0.slot 1.slot ...   # existing locked slot files, still the capacity authority
queue/<seq>.wait    # FIFO tickets, created under the gate, locked by the owner
```

Algorithm (`slot()`):

1. First attempt, under the gate: reap dead tickets; if no live ticket exists,
   run the existing slot scan. A free slot with an empty queue is taken
   immediately and **no ticket or `queue/` directory is created** (fast path
   identical to before).
2. If no slot was obtained, create the next ticket under the same gate hold:
   `seq = max(existing ticket seq) + 1`, write the label, lock the file, keep
   the handle open for the whole wait. Release the gate, call `on_wait()` once.
3. Poll loop (unchanged `poll`, default 2 s): under the gate, reap dead
   tickets, and only if this ticket is the **oldest live** one, run the slot
   scan. On success, close+unlink the ticket under the gate, release the gate,
   and hold the slot handle for the block exactly as before.
4. `finally`: on any exception (including `KeyboardInterrupt`) close and
   best-effort unlink the ticket. A killed process leaves the ticket file
   unlocked; the next admission pass reaps it.

Race safety: ticket creation, "am I oldest?", dead-ticket reaping and the slot
handoff all happen under the **existing provider gate**, so a new arrival can
never take a freed slot ahead of an older live ticketed waiter, and two
waiters can never both claim the same handoff. The slot file lock remains the
capacity authority; tickets only order admission.

Ticket format: byte 0 is a space held by the owner's lock; the label follows
(`" <label>\n"`). Windows byte-range locks are mandatory, so a reader skips
byte 0 to read the label of a live ticket (a plain `read_text` on a locked
ticket raises `PermissionError` on Windows — observed in test development).
A zero-length ticket is always a crash between create and write, never a live
owner (the label is written before locking), and is reaped without probing —
this also mirrors the hub's size-0 guard, since `try_lock` on empty files is
unreliable on Windows.

Metadata hygiene: the label is the caller's `identity` if given, else
`pid:<pid>:<8 hex>`. No project paths, task paths or credentials are written.
`delegate.py`/`main_session.py` were not edited (out of scope), so today every
ticket carries the default pid label; passing `delegation:<id>` / `main:<run
id>` is a one-line follow-up in those callers.

Windows/POSIX: only the existing `try_lock` primitives are used (`msvcrt` /
`flock`). Unlink failures (`PermissionError` while a probe holds a file open
on Windows, races with a cancelling owner) are caught; the unlocked ticket is
reaped by a later pass. A probe whose file vanished is skipped
(`FileNotFoundError`); probes open `r+b` so they never recreate a ticket.
Cancellation unlinks outside the gate, which is safe because only the owner
drops its own ticket and every reader tolerates a missing file.

## 3. Guarantees and non-guarantees

- **Guaranteed:** among waiters running this code, admission is oldest-first
  by ticket creation order; a dead or cancelled waiter's ticket is removed by
  the next admission pass and never blocks the queue; capacity counting,
  lowered-limit honoring and kill-recovery of slots are unchanged.
- **Not guaranteed (D26 unchanged):** a process running an *older* AgentSync
  still calls the old gate-only scan and can bypass ticket order. No blanket
  ordering claim is made for mixed-version clients; this is a transition
  limitation, as TASK-013 §5.3 recommended.
- A live-but-hung oldest waiter still blocks the queue behind it (policy
  choice, TASK-013 §5.5). Closing its console / Ctrl+C is the cancellation
  path; the waiting launcher remains the owner of its request.
- Seq numbers restart at 0 once the queue drains; ordering is only claimed
  among *live* tickets, and creation is serialized by the gate, so reuse is
  safe.
- Deferred per task: hub queue positions/visibility, persistent launch jobs,
  nested agents, marker-based cancel commands. No `inspect_slots` was added.

## 4. Tests (actual results)

New suite — `tests/test_provider_queue.py`, 13 tests:

- immediate slot creates no ticket; FIFO order a,b,c among three queued
  threads; a fast younger waiter cannot take a free slot while the oldest
  polls slowly; 12-thread contention never exceeds limit 3; lowered limit
  counts every holder; stale ticket (dead owner) and zero-length ticket
  (crash before write) are reaped without blocking; `KeyboardInterrupt` in
  `on_wait` and during the poll sleep both remove the ticket; 15 repeated
  cancellations leave the queue empty; ticket metadata is only the label
  (explicit and default pid form, no tmp path or key material); two provider
  directories do not block each other.
- Cross-process (real subprocesses, OS locks): limit 1, holder killed →
  waiters a,b,c admitted and recorded in exactly that order; a waiter killed
  while queued leaves one stale ticket, which the next admission reaps and
  the survivor proceeds.

Exact runs:

```text
$ python -m pytest tests/test_provider_queue.py -q
13 passed in 1.72s            # first clean run; repeats: 1.49s, 1.68s, 1.50s

$ python -m pytest tests/test_delegate.py -q
165 passed, 3 skipped in 17.61s

$ python -m pytest tests/test_sessions.py tests/test_completion.py tests/test_hub.py tests/test_delegate.py tests/test_mcp.py -q
# run 1: 9 failed, 349 passed, 5 skipped in 47.36s   (see below)
# run 2: 389 passed, 5 skipped in 55.70s
# run 3: 389 passed, 5 skipped in 50.32s

$ python -m pytest tests/test_sessions.py tests/test_hub.py -q   # twice
65 passed in 8.81s / 65 passed in 8.76s

$ python -m pytest -q          # full suite
1053 passed, 12 skipped in 210.33s (0:03:30)
```

The one-off 9 failures were all in `TestRunHereAutoClose`
(`test_delegate.py`) — the TASK-016 auto-close area, whose implementation and
tests were being edited by a concurrent agent during that run (`git status`
gained `cli.py`, `mcp_server.py`, `test_delegate.py`, `test_completion.py`,
`test_mcp.py`, `codex_skill.md` between my runs). Those tests call
`run_here(..., slot=None)` with a fake claude Popen and never enter
`locks.slot`; the same combined command passed cleanly twice afterwards and
the full suite passed. I could not reproduce the failure and did not touch
those files. Recorded here as an observed flake in concurrently edited code,
not a confirmed defect of this change.

The pre-existing lock tests (`test_sessions.py`: kill recovery, lowered
limit, 8-thread capacity; `test_hub.py` queued-label test) pass unchanged.

## 5. Limitations and unresolved issues

- **POSIX not exercised:** development and all runs were on Windows. The
  ticket logic is platform-neutral and the `flock` path in `try_lock` is
  unchanged; the size-0 guard and OSError-tolerant unlink are also correct
  under `flock` (unlink of an open file succeeds there). A POSIX run of
  `tests/test_provider_queue.py` is still recommended.
- **Mixed-version fairness** is best-effort only (§3); D26 was not edited and
  no architecture change is proposed here without approval.
- **Caller labels:** `delegate.py` and `main_session.py` still call `slot()`
  without `identity`, so tickets show `pid:<pid>:<hex>` rather than
  `delegation:<id>` / `main:<run id>`. Wiring those is a follow-up outside
  this task's allowed files.
- **Visibility:** no read-only inspect/hub surface was added (deferred by the
  task). The ticket format (skip byte 0) is documented above for that future
  reader; a hub probe must never create or delete tickets.
- **Hung head:** a live oldest waiter that never polls (e.g. suspended
  process) blocks the queue; there is no safe automatic expiry. Cancellation
  is process death or Ctrl+C, as designed.
- **Gate cost:** each poll re-lists `queue/` and probes every ticket; bounded
  by the number of waiters, but a very large queue adds I/O per admission.
- The pre-existing `~` resolution split (Git Bash vs Windows GUI) and the
  same-provider parent/child deadlock (TASK-013 §6) are unchanged and out of
  scope here.
- No `agent-sync publish` was run (the task forbids it); `agent-sync finish`
  is run as the final step to notify the delegating agent.

## 6. Acceptance mapping (TASK-013 §5.4)

1. FIFO after kill, cross-process: `test_cross_process_fifo_handoff` ✓
2. Killed waiter reaped, successor proceeds: `test_cross_process_crash_reaps_the_ticket` ✓
3. Crash between create and lock (size 0): `test_stale_tickets_do_not_block` ✓
4. Lowered limit: `test_lowered_limit_counts_every_holder` + existing `test_sessions.py` ✓
5. Provider independence: `test_different_providers_do_not_block_each_other` ✓ (`null` limit stays a caller-side no-op, unchanged)
6. No unbounded queue growth: `test_repeated_cancellations_do_not_grow_the_queue` ✓
7. Visibility: deferred by TASK-017; metadata content verified by `test_ticket_metadata_is_only_a_label` ✓ (partial)
8. Windows: no `PermissionError` escapes (tested); POSIX: not run here (§5)
9. Mixed versions: documented as a transition limitation, not tested as a guarantee ✓
## Integration follow-up

Ticket filenames combine the admission sequence with a unique suffix. This avoids a race where cleanup of a cancelled ticket can coincide with stale-ticket reaping and a new waiter taking the same sequence. A regression test verifies the replacement survives late cleanup. Admission still sorts first by sequence.

