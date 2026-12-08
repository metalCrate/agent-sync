# TASK-009 handoff: Revision-bound review data and packet assembly

Task: `Docs/Tasks/TASK-009-revision-review.md`
Date: 2026-12-07
Status: **Complete.** Implementation and tests only; the CLI and hub were not
touched (the integrator wires them). The implementation executes no checks,
launches no workflows or sessions, and makes no network or provider calls.
No git commits, no changes outside the allowed files.

## Files changed

Created:
- `src/agent_sync/review.py`: review packets, `record_review`, `list_reviews`,
  `ReviewPacket` / `ReviewRecord` dataclasses, `ReviewError`.
- `tests/test_review.py`: 21 tests (real git temp repo + database-only tests).
- `Docs/Handoffs/TASK-009-revision-review.md`: this file.

No existing file was modified. `Docs/Tasks/TASK-009-revision-review.md` was
already untracked in the worktree before this task started; it was not edited.

## Public Python API

```python
from agent_sync.review import (
    build_review_packet, record_review, list_reviews,
    ReviewPacket, ReviewRecord, ReviewError,
    REVIEW_EVENT_TYPE, REVIEW_OUTCOMES,
)

build_review_packet(
    sync: AgentSync, delegation: str, *,
    base: str, target: str,                 # any git revision syntax
    completion_event: Event | int,          # the task_completed report, or its id
) -> ReviewPacket

record_review(
    sync: AgentSync, delegation: str, *,
    base: str, target: str,                 # FULL object ids (packet.base/target)
    outcome: str,                           # "pass" | "needs_changes" | "blocked"
    summary: str,                           # required, non-blank, <= 500 chars
    completion_event_id: int,               # must exist, be task_completed, same delegation
    session_id: str | None = None,
    author_kind: str = "unknown",           # D8 rules of publish_event
    idempotency_key: str | None = None,     # D5 retry semantics
) -> PublishResult

list_reviews(sync: AgentSync, delegation: str | None = None) -> list[ReviewRecord]
```

- `ReviewPacket` fields: `delegation`, `task`, `handoff` (None when absent),
  `base`, `target` (full object ids), `changed_paths` (sorted, '/' form),
  `verification` (`models.Verification | None`, as reported), `completion_event_id`,
  `current_target` (HEAD of `sync.root`, None on an unborn branch),
  `target_is_current` (bool). `to_json()` is JSON-serializable for CLI/hub output.
- `ReviewRecord` fields: `event` (the stored `Event`), `delegation`, `base`,
  `target`, `outcome`, `completion_event_id`; `to_json()` includes the event JSON.
- Errors: bad input raises `ValidationError` naming the field; git missing,
  failing, or not knowing a revision raises `ReviewError(AgentSyncError)`, which
  the CLI's existing generic handler already maps to exit 1.
- `build_review_packet` and `list_reviews` only read: they work on
  `AgentSync.open_readonly` instances (hub). `record_review` writes through the
  normal `publish_event` path and needs no git.

## Concrete behavior

**Event type.** `models.EVENT_TYPES` has no `note` type (inspected), so reviews
use the generic, non-reserved **`finding_reported`** (`REVIEW_EVENT_TYPE`).
`task_completed` is never reused: `completion.wait` matches on that type plus a
`delegation:` reference, and review events carry neither, so a review can never
satisfy a wait (D25). References written, in order:

```
review:<delegation id>
reviewed-base:<full base object id>
reviewed-head:<full target object id>
review-outcome:<pass|needs_changes|blocked>
completion-event:<event id of the task_completed report>
```

**Packet assembly.** The completion event must be a `task_completed` report
referencing `delegation:<id>`. The task path is its first reference without a
metadata scheme (`delegation:`, `handoff:`, `review:`, `reviewed-base:`,
`reviewed-head:`, `review-outcome:`, `completion-event:`) — the form
`completion.finish` writes. The handoff is the first `handoff:<relative path>`
entry, optional. Both paths are validated with `models._normalize_changed_path`
(project-relative, no absolute/drive/'..' paths, normalized to '/' per D11);
existence on disk is not required. `verification` is copied from the report —
reported, not re-verified.

**Git.** Required locally (`shutil.which`); invoked as an argument list, never
a shell, with `GIT_OPTIONAL_LOCKS=0`, `CREATE_NO_WINDOW` on Windows, a 30 s
timeout and `os.fsdecode` output handling (scanner conventions). `base` and
`target` resolve via `git rev-parse --verify --quiet <rev>^{commit}` to full
40- or 64-char lowercase object ids (tags peeled; leading `-` and control
characters rejected to avoid option injection). Changed paths come from
`git diff --name-only --no-renames -z <base> <target> --`: the exact
commit-to-commit diff, never the working tree; `--no-renames` lists both sides
of a rename (delete + add) so the path set is complete; `-z` keeps paths with
spaces or non-ASCII bytes verbatim. No ancestry between base and target is
required. `current_target` is the HEAD of `sync.root` at build time and
`target_is_current` compares it with the reviewed target, making a stale review
explicit. In a linked worktree the object store is shared but HEAD is the
worktree's own.

**Recording.** `record_review` validates the delegation id
(`completion.check_id`, 12 hex), the outcome enum, full lowercase object ids for
base/target, and that `completion_event_id` names an existing `task_completed`
event of the same delegation. The event has no `changed_files`, so it creates no
claims and settles no tracked edits (D15/D22 untouched). Authorship follows
`publish_event` (D8); an optional idempotency key gives D5 retry semantics
(same key + same content returns the existing event; different content raises
`ConflictError`).

**Reading.** `list_reviews` parses the references of `finding_reported` events,
oldest first, optionally filtered by delegation. Events without a complete,
well-formed review reference set are skipped, so unrelated findings never
appear. It is purely reference-based: the linked completion event is not re-read.

## Tests and actual results

Windows 11, Python 3.13.9, real git. The git fixture is a temp repo in a
directory named `re po` (space) with two commits, including a non-ASCII path
(`docs/Änderung ü.txt`); AgentSync is initialized afterwards so `.agent-sync`
stays untracked working-tree content.

```
python -m pytest tests/test_review.py -q
21 passed in 11.42s

python -m pytest tests/test_completion.py tests/test_core.py -q   (sanity)
92 passed in 22.74s

python -m pytest -q                                               (full suite)
876 passed, 10 skipped in 447.54s (0:07:27)
```

No separate baseline run was made: subtracting the 21 new tests (all passing)
from the full run leaves 855 passed, 10 skipped for the existing suite, with
zero failures — no existing test changed behavior.

Coverage: two-commit packet with short-SHA/`HEAD` resolution and legacy
completion (no handoff, no verification); handoff + reported verification;
working-tree edits and untracked files stay out of the packet; current vs
reviewed target after a third commit; empty diff when base == target; git
required (patched `shutil.which`); unknown and malformed revisions; malformed
delegation ids; completion-event checks (wrong type, other delegation, missing
or malformed ids, no task reference, unsafe task/handoff paths); packet on a
read-only instance; `to_json` round-trips; record references/outcomes/validation
(including summary bounds and wrong-delegation completion links); author rules
(user, session); idempotency; recording without git; **a review record does not
satisfy `completion.wait`** (wait past the report returns `ended`, and wait from
0 still returns the completion, not the review); `list_reviews` ordering,
filtering, malformed/unrelated-event skipping, read-only instance.

## Deviations and interpretations

- `note` is unavailable, so `finding_reported` was chosen as the existing
  sensible generic type, as the task directs; this is reported here and in the
  module docstring.
- The completion link is strict: `record_review` requires the linked event to
  exist, be `task_completed`, and reference the same delegation. A review
  therefore cannot be recorded for a delegation that never reported (see open
  questions).
- `record_review` takes full object ids only (no git resolution there); callers
  pass `packet.base` / `packet.target`.
- Task-path extraction excludes all metadata schemes listed above — a superset
  of the hub's "first non-`delegation:` reference" rule, so a completion event
  that already carries review-style references still parses.
- Rename handling is `--no-renames` (delete + add), chosen so the changed-path
  set is complete and deterministic.

## Limitations and integration notes

- CLI and hub are untouched. Suggested wiring: a packet view prints
  `packet.to_json()`; a record command calls `record_review` with the packet's
  resolved ids; the hub can show the latest review per delegation with
  `list_reviews(sync, id)[-1:]`. `ReviewError` needs no new CLI error mapping
  (it is an `AgentSyncError`).
- `current_target` is worktree-local HEAD; two worktrees reviewing the same
  commits can disagree about `target_is_current`. That is intentional.
- SHA-256 repositories (64-hex ids) are accepted by validation but were not
  exercised by tests (SHA-1 only).
- POSIX was not exercised; the git invocations follow the scanner's
  cross-platform conventions (argument list, `os.fsdecode`, creationflags).
- A review is a claim, not proof (D25 spirit): nothing here executes checks or
  re-runs verification.
- Git resolution accepts any revision syntax git understands (`HEAD`, short
  SHAs, tags, `HEAD~1`); only leading `-` and control characters are rejected.

## Open questions

1. Should a `blocked` review be recordable when no completion event exists
   (e.g. the delegated window died without reporting)? The current strict link
   forbids it; relaxing it would allow dangling `completion-event:` references.
2. Should `list_reviews` verify that the linked completion event still exists?
   It currently trusts the references (cheap, read-only); events are
   append-only, so a stored link cannot be broken by normal operation.
