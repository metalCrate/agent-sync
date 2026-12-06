# TASK-003: Detect unpublished changes (M2b)

Model: qwen4-max

## Objective
Connect the scanner to the database, so that file changes nobody published become `external_change_detected` events.

## Relevant files
`CLAUDE.md`, `Docs/Architecture.md` (all decisions are binding), `src/agent_sync/{core,db,models,cli,scanner}.py`, proposal section 7.

## Allowed modifications
- Create `src/agent_sync/detection.py`, `tests/test_detection.py`, `Docs/Handoffs/TASK-003.md`.
- Extend `core.py`, `db.py`, `models.py`, `cli.py`, and their tests where the schema version matters.
- In `scanner.py`, only add a public `file_state(root, rel, config) -> FileState | None` that shares the existing hashing code. It returns None for a missing file and raises `OSError` for an unreadable one.

## Prohibited modifications
- Existing scanner behavior, migration 1, `Docs/Architecture.md`, `tests/test_scanner_review.py`, `pyproject.toml`.
- No hooks, knowledge records, background processes or runtime dependencies. No git commits.

## Specification

**Migration 2.**
- `baselines`: `worktree` primary key, `version` integer, `scanned_at_ns`, `snapshot` (zlib-compressed JSON).
- `claims`: `worktree`, `path`, `digest` (NULL means the file does not exist), `event_id`; primary key (`worktree`, `path`).
- `worktree` is `os.path.normcase` of the resolved project root, because worktrees have different files but share the database. `path` is compared through `os.path.normcase`.

**Claims.** A newly created event from a session or the user with `changed_files` claims those files: their current digests are stored in the same transaction as the event, replacing older claims. Compute digests before opening the transaction. Skip unreadable files. An idempotent retry claims nothing. `external` and `unknown` authors never claim.

**`AgentSync.detect_changes() -> DetectionResult`** with `.status` (`baseline_created`, `rebaselined`, `unchanged`, `changed`), `.event` (or None), `.changes` (unclaimed `ChangeSet`), `.unreadable`.
1. Load the baseline and scan with it as `previous`, outside any transaction.
2. No baseline: store it, no event. `IncompatibleSnapshots`: replace it, no event.
3. Otherwise `diff`. A changed path whose new digest equals its claim (or is deleted and claimed as NULL) is already published. The rest goes into **one** event with author kind `external`.
4. Store the event and the new baseline, and delete claims for processed paths, in one transaction. If the baseline `version` changed since step 1, roll back and start again, at most 3 attempts, then raise a domain error. One edit must never produce two events.
5. Always store the new `scanned_at_ns`; otherwise recently modified files would be rehashed on every run. Rewrite the snapshot blob only if files, unreadable paths, HEAD or branch differ. Every write increments `version`.

A change of HEAD or branch alone updates the baseline without an event.

**Event.** Summary: `3 files changed without a published event`. Never name or guess an author. `changed_files` lists at most 200 paths. `details` gives the added, modified, deleted and omitted counts, and the old and new HEAD and branch if they changed, since a checkout or pull explains many changes.

**Configuration.** Optional in `.agent-sync/config.json`: `"scan": {"exclude": [...], "max_hash_bytes": N}`. `exclude` adds to the defaults. Invalid values are domain errors that name the field. Decode as `utf-8-sig`.

**CLI.** `agent-sync detect [--json]`. `ScanError` exits with 1. `status` and `sync` do not scan.

## Acceptance criteria and required tests
Real files, git repositories and SQLite. Cover at least:
1. First run, no change, and added, modified and deleted files; a second run reports nothing.
2. A published edit yields no event. Editing the file again afterwards does. A claimed deletion yields none.
3. A mix of claimed and unclaimed changes reports only the unclaimed ones.
4. Several **processes** detecting the same edit produce exactly one event.
5. Two linked worktrees keep separate baselines and claims in one database.
6. A branch switch gives one event with HEAD details; a commit without content changes gives none.
7. A file edited while locked is reported after it is unlocked.
8. More than 200 files; changed scan configuration; invalid configuration.
9. A failure between event and baseline writes leaves neither.
10. A version 1 database with events upgrades without loss.
11. After a quiet period, an unchanged second run opens no project file for hashing.

`python -m pytest` passes in full.

## Handoff
`Docs/Handoffs/TASK-003.md`: files changed, exact test command and its real output summary, every deviation however small, limitations, open questions. Report failures as failures.
