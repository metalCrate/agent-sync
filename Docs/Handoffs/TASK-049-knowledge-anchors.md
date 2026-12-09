# TASK-049 handoff: content-hash evidence anchors and anchor_changed (KNOWLEDGE-001 Phase 3, D37)

Date: 2026-12-09. Agent: qwen-t2 (external, delegated). Status: **complete**, all acceptance criteria verified.

## What was implemented

1. **`src/agent_sync/db.py`** — `SCHEMA_VERSION = 5`; new `_M5` migration appended to `MIGRATIONS`:
   - `CREATE TABLE knowledge_anchors (knowledge_id TEXT NOT NULL, revision INTEGER NOT NULL, path TEXT NOT NULL, digest TEXT NOT NULL, recorded_at_event INTEGER NOT NULL, PRIMARY KEY (knowledge_id, revision, path))`
   - `CREATE INDEX knowledge_anchors_id_rev ON knowledge_anchors(knowledge_id, revision)`
   - Runs inside the existing per-migration `BEGIN IMMEDIATE` transaction, so M1–M4 databases upgrade atomically (rollback test proves a failing M5 leaves version 4 with no partial table).
2. **`src/agent_sync/models.py`** — `"anchor_changed"` appended to `KNOWLEDGE_REVIEW_REASONS`.
3. **`src/agent_sync/knowledge.py`**
   - `put_knowledge(..., root: Path | None = None)`: after inserting the new revision (same transaction), when `root` is set and `files` is non-empty, each cited file's digest is computed with `scanner.file_state(root, rel_path, config)` and inserted as `(knowledge_id, new_revision, rel_path, state.digest, event_id)`. Missing/non-regular files (`None`) and unreadable files (`OSError`) are skipped cleanly; anchoring never fails the write (D14). Paths stay in the normalized D11 project-relative `/` form.
   - `_Derived(conn, currents, root=None)`: loads anchors of all **current** revisions in one query (join against `MAX(revision)` per id, mirroring `_CURRENT_SQL`). Each anchored file is re-hashed; a differing digest **or a deleted file** (`file_state` returns `None`) collects the path; `record()` appends `{"reason": "anchor_changed", "paths": sorted(changed_paths)}` after the D18 event flags. Unreadable files (`OSError` other than missing) are skipped, keeping the last state (D14). A missing `knowledge_anchors` table (pre-M5 database opened read-only) is caught (`sqlite3.OperationalError`, "no such table") and treated as "no anchors". **No database write happens anywhere in `_Derived`.**
   - Digest config: `_anchor_scan_config(root)` uses `detection.load_scan_config(root)` so anchors share the project's `max_hash_bytes` threshold with detection claims; a missing/invalid config falls back to `ScanConfig()` defaults so anchoring never fails a write or read.
   - `root` keyword added to `get_knowledge`, `list_knowledge`, `search_knowledge`, `list_conflicts`, `_record`; `put_knowledge` passes `root` to its result reads too (verify-on-read semantics, including the lost-response retry path). Confirmation (identical content at the current revision) writes a new revision, which re-anchors to current digests and clears `anchor_changed`.
4. **`src/agent_sync/core.py`** — `root=self.root` passed into `knowledge.put_knowledge`, `get_knowledge`, `list_knowledge`, `search_knowledge`, `list_conflicts`. `snapshot_data` flows through `self.list_knowledge()`, so snapshots carry the flag with no further change. Public core signatures are unchanged; CLI/MCP/hub callers needed no edits (none were touched).

## Changed files

- `src/agent_sync/db.py`, `src/agent_sync/models.py`, `src/agent_sync/knowledge.py`, `src/agent_sync/core.py`
- `tests/test_db.py`, `tests/test_knowledge.py`, `tests/test_core.py`
- `Docs/Handoffs/TASK-049-knowledge-anchors.md` (this file)

No other files were modified. No commits were made. Published events: 109 (implementation), 115 (tests).

## Tests (actual results)

Required command: `python -m pytest -n 0 tests/test_db.py tests/test_knowledge.py tests/test_core.py`
→ **328 passed** in ~67 s (Windows 11, Python 3.13).

New tests:
- `test_db.py`: `test_m5_creates_knowledge_anchors` (columns, NOT NULL, composite PK order, index, version 5), `test_m4_database_with_data_upgrades_to_m5` (data survives), `test_failing_m5_leaves_version_4_untouched` (atomic rollback).
- `test_knowledge.py` `TestAnchors` (14 tests): digests stored with revision/path/event id; edit flags + revert clears (get/list/search); confirmation re-anchors (r1 keeps old digest, r2 holds new); deleted file flags; missing-at-write never anchors; **real Windows byte-range lock** (`msvcrt`, POSIX patched-open fallback, same pattern as `test_detection.py`) proves unreadable files neither fail the write nor false-flag on read, and an anchored file that becomes locked keeps its last state; `open_readonly` verifies anchors with byte-identical database file and unchanged `user_version`; pre-M5 read-only database reads without the table; root and file names with spaces (backslash input normalized to `/`); `stat:` digest via `max_hash_bytes: 1` config **and** a real 50,000,001-byte file under the default threshold; flag order `disputed → invalidated_by_event → files_changed → anchor_changed` with sorted multi-path list; conflicts carry the flag; import does not re-anchor; flags never change the record.
- `test_core.py`: `TestKnowledgeAnchors::test_snapshot_data_includes_anchor_changed`.

Updated existing test (allowed file): `TestReviewFlags::test_files_changed_from_external_change` now expects `files_changed` **and** `anchor_changed` — the cited file exists at write time, so the edit legitimately breaks the anchor too (acceptance criterion 2).

Collateral check: full suite `python -m pytest -q` (parallel default) → **1707 passed, 17 skipped, 3 failed**; all three failures are wall-clock benchmarks (`test_installer.py::TestStartupSetup::test_cache_hit_is_fast_and_inert`, `test_hooks.py::test_hook_timings_with_5000_files`, `test_knowledge_graph.py::TestBenchmark::test_10k_records_build_under_100ms`) and **all three pass with `-n 0`** (verified). This is the documented parallel-load caveat (README.md lines 42–44), unrelated to this change. `tests/test_knowledge_review.py`, `test_mcp.py`, `test_context.py`, hub and detection tests all pass unchanged.

## Acceptance criteria check

1. **M5 clean, `SCHEMA_VERSION == 5`** — ✅ (creation, upgrade-with-data and rollback tests).
2. **Digests stored; edit flags; revert clears; confirmation re-anchors and clears** — ✅ (`test_write_stores_digests`, `test_edit_flags_and_revert_clears`, `test_confirmation_reanchors`).
3. **Missing/deleted flags; unreadable no crash/no false flag (D14); `open_readonly` verifies without writing** — ✅ (deleted/missing tests, real-lock test, read-only byte-comparison test, pre-M5 read-only test).
4. **Windows paths with spaces; large files (`stat:`)** — ✅ (ran on Windows; "my project"/"docs/with space.md" test; config-threshold and real >50 MB file tests).
5. **All tests in the three required files pass** — ✅ 328/328.

Stop-condition check: **no test outside the allowed files hardcodes `SCHEMA_VERSION == 4`** (grep over `tests/` and `src/`); all consumers use `db.SCHEMA_VERSION` dynamically, so no prohibited file needed editing.

## Limitations and design notes

- **Import does not anchor.** `import_knowledge` preserves historical content; hashing current files at import time would misrepresent the evidence. Imported records have no anchors until their next `put_knowledge` (test documents this). The task scoped anchoring to `put_knowledge` only.
- **`stat:` digests include `mtime_ns`.** Reverting a large file's *content* does not clear `anchor_changed` because the mtime differs — inherent to the scanner's `stat:` rule (detection behaves the same). Revert-clears is guaranteed for `sha256:` anchors.
- **Config threshold changes can flag.** Anchors use the project scan config at write and read; changing `scan.max_hash_bytes` in between can switch digest kinds and flag a record. Same threshold rule as detection claims; invalid/missing config falls back to defaults instead of failing.
- **Read cost.** Every knowledge read re-hashes all anchored files of current revisions (one anchor query, then per-file `file_state`). Bounded by the number of cited files; large files use `stat:` (no content read). No caching — acceptable at current store size, worth revisiting if reads get hot.
- **Formatting-only edits flag** (accepted by the plan; normalization deferred).
- **Worktrees:** anchor paths are project-relative (D11) and verified against the reading instance's `root`, so a shared database (D2) verifies each worktree against its own files; no cross-worktree identity is claimed. Not explicitly multi-worktree tested (not in the task's acceptance list).
- **Plan/card divergence:** `Docs/Plans/KNOWLEDGE-001` §4 Phase 3 says "Migration M6", but the task card mandates M5 / `SCHEMA_VERSION == 5` (Phase 1's FTS5 index shipped as a separate derived `index.db` in TASK-047, leaving M5 free). The task card was followed; Architecture.md was not touched.

## Unresolved issues

- None blocking. Hub/MCP/completion schema gates compare against `db.SCHEMA_VERSION` dynamically, so existing version-4 databases are reported as "run a normal agent-sync command" until a writable open migrates them — expected D3 behavior, no code change needed in those (prohibited) files.
- The three wall-clock benchmark tests remain flaky under parallel load (pre-existing, documented in README).