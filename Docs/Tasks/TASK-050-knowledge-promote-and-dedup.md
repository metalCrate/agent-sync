# TASK-050 Handoff-to-draft knowledge promotion and dedup (KNOWLEDGE-001 Phase 2)

Expected handoff: Docs/Handoffs/TASK-050-knowledge-promote-and-dedup.md

## Objective

Implement Phase 2 of `Docs/Plans/KNOWLEDGE-001-knowledge-database.md` (Architecture D36): deterministic extraction of candidate knowledge records from handoff files, fingerprint deduplication against existing active records, similar-record surfacing via `knowledge_index`, and CLI command `agent-sync knowledge promote`.

1. **New module `src/agent_sync/knowledge_promote.py`:**
   - `normalize_statement(text: str) -> str` and `statement_fingerprint(text: str) -> str`: lowercase, collapse whitespace, strip surrounding punctuation, SHA-256 hex digest.
   - `extract_candidates(handoff_path: Path, root: Path, *, max_drafts: int = 10) -> list[dict]`:
     - Reads `handoff_path` as `utf-8-sig` (D12); validates it is inside `root` and produces a project-relative POSIX path (`evidence_path`).
     - Deterministically parses items under `## Knowledge to record` (case-insensitive H2 heading, ignoring fenced code blocks). Supports bullet items (`- ...` or `* ...`) with optional inline prefixes like `[decision]`, `[fact]`, `[constraint]`, `[architecture]`, `[convention]` or `id: ...` / `category: ...` / `files: ...` sub-bullets; generates a deterministic valid slug ID (`<handoff-stem-slug>.<index>` or normalized key) if no explicit ID is given.
     - Caps output at `max_drafts` (reporting `truncated` count if more existed). No LLM calls.
   - `propose_promotions(sync: AgentSync, root: Path, handoff_path: Path, *, max_drafts: int = 10) -> dict`:
     - Strictly read-only (works with `AgentSync.open_readonly`).
     - Compares each candidate's `statement_fingerprint` against all active records in `sync.list_knowledge(include_inactive=False)` -> sets `duplicate_of` if an exact normalized match exists.
     - Uses `knowledge_index.search_index(sync, root, candidate["statement"], limit=3, kind="record")` (read-only) to attach `similar` existing record IDs/scores for human review.
     - Returns `{"handoff": rel_path, "candidates": [...], "duplicates": N, "actionable": M, "truncated": K}`.
   - `apply_promotions(sync: AgentSync, root: Path, handoff_path: Path, *, max_drafts: int = 10, session_id: str | None = None, author_kind: str = "unknown") -> dict`:
     - Calls `propose_promotions`; skips duplicates (`duplicate_of is not None`) and skips any candidate whose `id` already exists with status `accepted` or `superseded`/`invalidated` (never overwrites accepted records, D10).
     - Writes each actionable candidate via `sync.put_knowledge(...)` with `status="proposed"`, `evidence=[handoff_rel]`, `expected_revision=0`.
     - Idempotent: running `--apply` twice on the same handoff creates 0 new records the second time.
2. **CLI wiring in `src/agent_sync/cli.py`:**
   - Add `agent-sync knowledge promote PATH [--apply] [--max N] [--json]`:
     - Without `--apply`: dry run via `AgentSync.open_readonly` + `propose_promotions` (writes nothing to DB).
     - With `--apply`: writes non-duplicate drafts via `AgentSync.open` + `apply_promotions`.
   - Update `GUIDE` in `cli.py` to document `agent-sync knowledge promote`.

## Relevant files

- `Docs/Architecture.md` (D10, D11, D12, D16, D34, D36)
- `Docs/Plans/KNOWLEDGE-001-knowledge-database.md` (§4 Phase 2)
- `Docs/Tasks/TEMPLATE.md`
- `src/agent_sync/knowledge_index.py` (read-only)
- `src/agent_sync/cli.py`
- `tests/test_cli.py`

## Architectural constraints

- `Docs/Architecture.md` D10, D11, D12, D16, D36.
- Python 3.11+ stdlib only at runtime; Windows (paths with spaces, PowerShell UTF-8 BOMs) and POSIX compatible.
- Never auto-accept records (`status` is always `"proposed"`); never touch existing `accepted` records; dry-run never writes.
- Do not touch `db.py`, `models.py`, `knowledge.py`, `core.py`, `completion.py`, `hub.py`, `installer.py`, `main_session.py`, or `Docs/Architecture.md` (other agents are working in parallel).

## Allowed modifications

- `src/agent_sync/knowledge_promote.py` (new)
- `src/agent_sync/cli.py`
- `tests/test_knowledge_promote.py` (new)
- `tests/test_cli.py`
- `Docs/Handoffs/TASK-050-knowledge-promote-and-dedup.md`

## Prohibited modifications

- All other files. Do not commit or delegate further.

## Acceptance criteria

1. `propose_promotions` extracts candidates from `## Knowledge to record` (ignoring code fences, BOM-safe), flags exact normalized duplicates, attaches similar records, and never writes to the database.
2. `apply_promotions` writes only non-duplicate candidates as `status="proposed"` with the handoff in `evidence`, never modifies accepted records, respects `max_drafts`, and is idempotent on re-run.
3. `agent-sync knowledge promote PATH` runs dry-run by default and writes only with `--apply`; `--json` outputs clean structured JSON.
4. All tests in `tests/test_knowledge_promote.py` and `tests/test_cli.py` pass.

## Required tests

- `python -m pytest -n 0 tests/test_knowledge_promote.py tests/test_cli.py`

## Stop conditions

- If a handoff has no `## Knowledge to record` section, return 0 candidates cleanly (not an error).
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-050-knowledge-promote-and-dedup.md`.
