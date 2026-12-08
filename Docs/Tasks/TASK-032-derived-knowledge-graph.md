# TASK-032 Derived Read-Only Knowledge-Record Graph (P2.4)

Expected handoff: Docs/Handoffs/TASK-032-derived-knowledge-graph.md

## Objective
Implement a pure, derived, read-only knowledge-record graph over existing AgentSync records and events (`contradicts`, `superseded_by`, `files`, `system`, `invalidates`, `changed_files`).

## Relevant files
- `src/agent_sync/knowledge.py`
- `src/agent_sync/models.py`
- `Docs/Handoffs/TASK-025-agentic-memory-rag-research.md`

## Architectural constraints
- `Docs/Architecture.md` D16, D17, D18.
- Python 3.11+ stdlib only; no new DB tables, no stored graph truth, no LLM calls, no code AST parsing.
- Multi-worktree relative paths must carry provenance and not assert false cross-worktree identity.

## Allowed modifications
- `src/agent_sync/knowledge_graph.py` (new)
- `tests/test_knowledge_graph.py` (new)
- `Docs/Handoffs/TASK-032-derived-knowledge-graph.md`

## Prohibited modifications
- Do not modify `db.py`, `knowledge.py`, `context.py`, `cli.py`, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
1. `knowledge_graph.py` builds a deterministic in-memory graph from records and events (contradiction pairs `A <-> B`, supersession chains `r1 -> r2 -> r3`, file/system impact queries).
2. Gracefully handles cycles, dangling/missing target IDs, and inactive (`superseded`/`invalidated`) records.
3. Outputs deterministic JSON-serializable structures and runs a 10,000-record synthetic benchmark in `< 100 ms` (verified in tests or benchmark test).

## Required tests
- `python -m pytest tests/test_knowledge_graph.py`

## Stop conditions
- Keep the module self-contained (~300-500 LOC) with no UI or CLI wiring (that will be integrated separately).
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-032-derived-knowledge-graph.md`.
