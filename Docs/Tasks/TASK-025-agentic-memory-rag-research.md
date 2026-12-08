# TASK-025 Empirical Evaluation of Knowledge Graphs, Agentic Data Structures, RAG, and Embedding/Decision Models

## Objective
Evaluate whether AgentSync would benefit from adding or evolving toward:
1. Knowledge / project graphs (AST/call/dependency graphs or knowledge-record graphs)
2. Other agentic data structures (repo maps, episodic/working/semantic memory tiers, structured state machines)
3. Local RAG / hybrid lexical+vector retrieval (BM25/FTS5 vs dense embeddings)
4. Embedding or decision/routing models (local or external)

Assess these against empirical evidence (e.g., SWE-bench, RepoBench, SWE-PolyBench, Aider RepoMap, GraphRAG, MemGPT/Letta, grep+AST vs dense RAG studies) AND AgentSync's strict architectural constraints (`Docs/Architecture.md`: Python 3.11+ stdlib only at runtime, no outbound network/LLM calls in AgentSync, SQLite WAL, multi-worktree local-first).

## Relevant files (read-only)
- `Docs/Architecture.md`
- `Docs/Handoffs/SEARCH-004-shared-context.md`
- `Docs/Handoffs/TASK-014-roadmap-review.md`
- `src/agent_sync/knowledge.py`
- `src/agent_sync/context.py`
- `src/agent_sync/db.py`
- `src/agent_sync/scanner.py`

## Constraints
- Read-only analysis: do NOT modify files, run commits, or delegate further.
- Ground recommendations in empirical evidence/benchmarks and explicitly account for AgentSync's stdlib-only / no-network / no-LLM runtime constraints.
- For each candidate (Knowledge/Project Graph, RepoMap/AST, FTS5/BM25, Dense RAG/Embeddings, Decision/Routing models), state: empirical evidence, fit with AgentSync's constraints, cost/complexity vs expected gain, and a clear Go / Defer / Reject verdict.
- Output the full structured report directly in your final response.
