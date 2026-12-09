# TASK-048 Read-only MCP knowledge/context tools, skills sync, retrieval eval baseline, and unified roadmap

Expected handoff: Docs/Handoffs/TASK-048-mcp-knowledge-evals-roadmap.md

## Objective

Implement four disjoint, high-leverage improvements from `KNOWLEDGE-001`, `AUDIT-002`, `SEARCH-010`, and `SEARCH-011`:
1. **Read-only MCP tools in `src/agent_sync/mcp_server.py` (Architecture D35):**
   - Add three read-only tools (`readOnlyHint: True`, `openWorldHint: False`):
     - `knowledge_search(project, query, limit=10, all_docs=False)`: opens `AgentSync.open_readonly(project)`. If `agent_sync.knowledge_index` is importable, delegates to `knowledge_index.search_index` (which is read-only and falls back cleanly); otherwise falls back to `sync.search_knowledge(query)`. Never writes to `state.db` or `index.db`.
     - `knowledge_get(project, id)`: opens `AgentSync.open_readonly(project)` and returns the record (with review flags/disputes) or a clear not-found error.
     - `context(project)`: opens `AgentSync.open_readonly(project)` and returns the bounded D23 snapshot (using `context.build_snapshot` with `sync.snapshot()` + `.agent-sync/knowledge/*.md` files, read-only, no writes) so non-hook MCP clients like Codex can pull project context on demand.
   - Update `INSTRUCTIONS` in `mcp_server.py` briefly to mention `knowledge_search`, `knowledge_get`, and `context`.
2. **Skills update & sync (`src/agent_sync/data/delegate_skill.md`, `codex_skill.md`, `.agents/skills/agent-sync-delegate/SKILL.md`):**
   - Add a compact route-tier selection table (T1 bounded exploration/tests, T2 standard features, T3 review/refactor, T4 escalation) and qualify the `opus` review advice with "if available" (since `opus-t3` is disabled by default).
   - Add a brief "Project knowledge" note pointing to `knowledge_search` / `agent-sync knowledge search` before assuming, and keep `.agents/skills/agent-sync-delegate/SKILL.md` byte-identical to `src/agent_sync/data/codex_skill.md`.
3. **Phase 0 retrieval eval baseline (`evals/knowledge_retrieval/` + `evals/run_all.py`):**
   - Create a deterministic offline retrieval evaluation corpus (`evals/knowledge_retrieval/corpus.json`, `runner.py`, `__init__.py`) with 20 fixed questions whose ground-truth answers live in `Docs/Architecture.md`, `AGENTS.md`, `README.md`, and current project docs, scoring "correct doc in top 3" against plain substring search (and optionally `knowledge_index` when available). Wire it into `evals/run_all.py`.
4. **Unified, non-stale `Docs/Roadmap.md`:**
   - Rewrite `Docs/Roadmap.md` per `Docs/Plans/KNOWLEDGE-001-knowledge-database.md` §5 as one clean, non-contradictory roadmap with explicit status tags (`done`, `in progress`, `planned`, `deferred`, `dropped`) and current state (removing the stale `81f1ec6` header and the hub token contradiction, recording AUDIT-001 items as closed non-issues, and listing KNOWLEDGE-001 Phases 0–5, known bugs, and headless `agy`).

## Relevant files

- `Docs/Architecture.md` (D23, D28, D34, D35)
- `Docs/Plans/KNOWLEDGE-001-knowledge-database.md` (§4 Phase 0, §5)
- `Docs/Handoffs/AUDIT-002-agent-prompts.md`
- `src/agent_sync/mcp_server.py`, `tests/test_mcp.py`
- `src/agent_sync/data/delegate_skill.md`, `src/agent_sync/data/codex_skill.md`, `.agents/skills/agent-sync-delegate/SKILL.md`
- `evals/run_all.py`, `evals/context_selection/runner.py`
- `Docs/Roadmap.md`

## Architectural constraints

- `Docs/Architecture.md` D23, D28, D29, D34, D35.
- Python 3.11+ stdlib only at runtime; Windows (paths with spaces, UTF-8 BOMs, no BOM in `codex_skill.md`) and POSIX compatible.
- MCP read-only tools MUST NOT create, migrate, or write any database or file.
- Do not assume `knowledge_index.py` already exists (it is being built in parallel by another agent); guard any optional import with `try: ... except ImportError:` and fall back to `sync.search_knowledge`.
- Do not touch `delegate.py`, `context.py`, `hooks.py`, `cli.py`, `core.py`, `Docs/Architecture.md`, or `Docs/Tasks/TEMPLATE.md` (other agents are editing those in parallel).

## Allowed modifications

- `src/agent_sync/mcp_server.py`
- `tests/test_mcp.py`
- `src/agent_sync/data/delegate_skill.md`
- `src/agent_sync/data/codex_skill.md`
- `.agents/skills/agent-sync-delegate/SKILL.md`
- `evals/knowledge_retrieval/__init__.py` (new)
- `evals/knowledge_retrieval/corpus.json` (new)
- `evals/knowledge_retrieval/runner.py` (new)
- `evals/run_all.py`
- `Docs/Roadmap.md`
- `Docs/Handoffs/TASK-048-mcp-knowledge-evals-roadmap.md`

## Prohibited modifications

- All other files (especially `delegate.py`, `context.py`, `hooks.py`, `cli.py`, `knowledge_index.py`, `Docs/Architecture.md`, `Docs/Tasks/TEMPLATE.md`).
- Do not commit or delegate further.

## Acceptance criteria

1. `mcp_server.py` exposes `knowledge_search`, `knowledge_get`, and `context` with `readOnlyHint: True`, works on `AgentSync.open_readonly`, never creates/writes a DB, and passes all `tests/test_mcp.py` tests (including existing tests updated for the new tool count/names).
2. `delegate_skill.md` and `codex_skill.md` include the tier table, "opus if available", and knowledge search guidance; `.agents/skills/agent-sync-delegate/SKILL.md` is byte-identical to `codex_skill.md` without UTF-8 BOM.
3. `python -m evals.run_all` exits 0 and includes the new `knowledge_retrieval` baseline results with 20 fixed questions.
4. `Docs/Roadmap.md` is unified, non-stale, and free of contradictions.

## Required tests

- `python -m pytest -n 0 tests/test_mcp.py`
- `python -m evals.run_all`

## Stop conditions

- If any test outside `tests/test_mcp.py` (such as a skill-text assertion in `test_delegate.py`) might be affected, note it in the handoff rather than editing prohibited files.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-048-mcp-knowledge-evals-roadmap.md`.
