# TASK-026 Next Steps Plan for AgentSync

## Objective
Prepare a concrete, prioritized, phased plan for the next steps of AgentSync, synthesizing:
1. The current uncommitted working-tree state and `TASK-023` audit findings:
   - `python -m pytest -q` passed (`1117 passed, 13 skipped`).
   - Audit verdict: no Critical or High findings; 7 Low findings: `hub_web.py` `server_close` dict-iteration race (`L1`), `app.js` missing `hashchange` listener for `#t=` token (`L2`), `mcp_server.py` docstring overclaim (`L3`), stale "Do not launch unattended" in `codex_skill.md`/`delegate_skill.md` (`L4`), `Docs/Architecture.md` D26/D29 documentation gaps (`L5`), `hub.py` >256 eviction branch (`L6`), `completion.py` `report_event` full-history scan (`L7`).
   - Also observed during live runs: `pip install -e .` vs stale `site-packages` install caused `python -m agent_sync` without `PYTHONPATH=src` to hit an older version; and `--unattended` (`dontAsk`) denies file writes so `Expected handoff:` validation blocks `agent-sync finish` when a task declares a handoff file unless write access is granted or the handoff is optional/read-only.
2. Prompting & delegation-contract findings in `Docs/Handoffs/TASK-024-prompting-research.md`.
3. Agentic memory, knowledge graph, RAG, and embedding/decision-model findings in `Docs/Handoffs/TASK-025-agentic-memory-rag-research.md`.
4. Existing roadmap context in `Docs/Handoffs/TASK-014-roadmap-review.md` and `Docs/Architecture.md`.

## Relevant files (read-only)
- `Docs/Architecture.md`
- `Docs/Handoffs/TASK-024-prompting-research.md`
- `Docs/Handoffs/TASK-025-agentic-memory-rag-research.md`
- `Docs/Handoffs/TASK-014-roadmap-review.md`

## Constraints
- Read-only planning: do NOT modify files, run commits, or delegate further.
- Keep all recommendations consistent with `Docs/Architecture.md` (stdlib-only at runtime, no outbound network/LLM calls in AgentSync, Windows + POSIX, SQLite WAL).
- Organize the plan into clear phases (e.g., Phase 0: Commit & Hardening Cleanup; Phase 1: Delegation & Prompting Contract Fixes; Phase 2: Context Selection & Derived Knowledge Graph; Phase 3: Deferred/Conditional Items & Rejections), with concrete task titles, target files, acceptance criteria, and dependencies.
- Output the full plan directly in your final response (concise, structured, actionable).
