# TASK-049 Content-hash evidence anchors and anchor_changed review flag (KNOWLEDGE-001 Phase 3)

Expected handoff: Docs/Handoffs/TASK-049-knowledge-anchors.md

## Objective

Implement Phase 3 of `Docs/Plans/KNOWLEDGE-001-knowledge-database.md` (Architecture D37): record content-hash digests for cited files when a knowledge revision is written, and derive an `anchor_changed` review flag on read when a readable anchored file's content differs from its recorded digest.

1. **`src/agent_sync/db.py`:**
   - Add migration `_M5` to `MIGRATIONS` (upgrading `user_version` from 4 to 5):
     - `CREATE TABLE knowledge_anchors (knowledge_id TEXT NOT NULL, revision INTEGER NOT NULL, path TEXT NOT NULL, digest TEXT NOT NULL, recorded_at_event INTEGER NOT NULL, PRIMARY KEY (knowledge_id, revision, path))`
     - `CREATE INDEX knowledge_anchors_id_rev ON knowledge_anchors(knowledge_id, revision)`
   - Ensure existing M1–M4 databases upgrade cleanly and atomically.
2. **`src/agent_sync/models.py`:**
   - Add `"anchor_changed"` to `KNOWLEDGE_REVIEW_REASONS`.
3. **`src/agent_sync/knowledge.py`:**
   - On `put_knowledge(..., root: Path | None = None)`: after inserting the new revision, if `root is not None` and `normalized["files"]` is non-empty, compute each readable file's digest using `scanner.file_state(root / rel_path)` (ignoring missing/unreadable files cleanly per D14, never failing the write) and insert `(knowledge_id, new_revision, rel_path, state.digest, event_id)` into `knowledge_anchors`.
   - On read (`_Derived(conn, currents, root=None)`): if `root is not None`, load the `knowledge_anchors` rows for each current `(knowledge_id, revision)` in one query. For each anchored `(path, digest)`, if `(root / path)` is readable via `scanner.file_state`, compare current digest to anchored digest. If any anchored file's digest differs (or the anchored file was deleted), append `{"reason": "anchor_changed", "paths": sorted(changed_paths)}` to `review_reasons`. If a file is unreadable (`OSError` other than missing, e.g. locked), skip it (D14).
   - Never write to the database during read (`_Derived` is strictly read-only, safe on `AgentSync.open_readonly` and on pre-M5 databases if `knowledge_anchors` table does not exist).
   - Confirming a record unchanged at its current revision writes a new revision, which re-anchors to the current file digests and clears `anchor_changed`.
4. **`src/agent_sync/core.py`:**
   - Pass `root=self.root` (when `self.root` is available) into `knowledge.put_knowledge`, `get_knowledge`, `list_knowledge`, `search_knowledge`, `conflicts`, and `snapshot`.

## Relevant files

- `Docs/Architecture.md` (D3, D11, D14, D16, D18, D37)
- `Docs/Plans/KNOWLEDGE-001-knowledge-database.md` (§4 Phase 3)
- `src/agent_sync/db.py`, `src/agent_sync/models.py`, `src/agent_sync/knowledge.py`, `src/agent_sync/core.py`, `src/agent_sync/scanner.py` (read-only)
- `tests/test_knowledge.py`, `tests/test_db.py`, `tests/test_core.py`

## Architectural constraints

- `Docs/Architecture.md` D3, D11, D14, D16, D18, D37.
- Python 3.11+ stdlib only at runtime; Windows (paths with spaces, locked files) and POSIX compatible.
- `open_readonly` MUST never write or migrate the database.
- Do not touch `cli.py`, `mcp_server.py`, `hub.py`, `completion.py`, `installer.py`, `main_session.py`, or `Docs/Architecture.md` (other agents are working in parallel).

## Allowed modifications

- `src/agent_sync/db.py`
- `src/agent_sync/models.py`
- `src/agent_sync/knowledge.py`
- `src/agent_sync/core.py`
- `tests/test_knowledge.py`
- `tests/test_db.py`
- `tests/test_core.py`
- `Docs/Handoffs/TASK-049-knowledge-anchors.md`

## Prohibited modifications

- All other files. Do not commit or delegate further.

## Acceptance criteria

1. Migration M5 creates `knowledge_anchors` cleanly; `SCHEMA_VERSION == 5`.
2. Writing a record with `files` stores digests in `knowledge_anchors`. Editing a cited file causes `anchor_changed` to appear in `review_reasons`; reverting the file clears `anchor_changed`; confirming the record re-anchors and clears `anchor_changed`.
3. Missing/deleted anchored files flag `anchor_changed`; unreadable files do not crash or false-flag (D14); `AgentSync.open_readonly` verifies anchors without writing.
4. Works with Windows paths containing spaces and large files (`stat:` digest).
5. All tests in `tests/test_db.py`, `tests/test_knowledge.py`, and `tests/test_core.py` pass.

## Required tests

- `python -m pytest -n 0 tests/test_db.py tests/test_knowledge.py tests/test_core.py`

## Stop conditions

- If any test outside allowed files hardcodes `SCHEMA_VERSION == 4`, note the exact file and test name in the handoff rather than editing prohibited files.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-049-knowledge-anchors.md`.
