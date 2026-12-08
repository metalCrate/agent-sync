# TASK-034 Review Batch 2 Additions (TASK-030, TASK-031, TASK-032)

Expected handoff: Docs/Handoffs/TASK-034-review-batch2.md

## Objective
Perform an independent code and architecture review of the Batch 2 additions and handoffs (`TASK-030`, `TASK-031`, `TASK-032`) against their task specifications and `Docs/Architecture.md`.

## Relevant files
- `Docs/Tasks/TASK-030-context-card-and-selection.md` and `Docs/Handoffs/TASK-030-context-card-and-selection.md`
- `Docs/Tasks/TASK-031-offline-metrics-and-evals.md` and `Docs/Handoffs/TASK-031-offline-metrics-and-evals.md`
- `Docs/Tasks/TASK-032-derived-knowledge-graph.md` and `Docs/Handoffs/TASK-032-derived-knowledge-graph.md`
- `src/agent_sync/context.py`, `src/agent_sync/hooks.py`, `src/agent_sync/core.py`
- `src/agent_sync/metrics.py`, `evals/`
- `src/agent_sync/knowledge_graph.py`
- `tests/test_context.py`, `tests/test_hooks.py`, `tests/test_metrics.py`, `tests/test_knowledge_graph.py`

## Architectural constraints
- `Docs/Architecture.md` is authoritative (D6, D7, D16–D18, D20–D23, D25).
- Python 3.11+ stdlib only; no outbound network/LLM calls; no new DB tables; read-only metrics/graph; 9,000-char / 300-char snapshot bounds.

## Allowed modifications
- Only `Docs/Handoffs/TASK-034-review-batch2.md`.

## Prohibited modifications
- Do not modify source, tests, config, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
- Verify each task's acceptance criteria and check for correctness bugs, context-budget/line-cap leaks, `notified` cursor/accounting edge cases, read-only SQLite safety, graph cycle/multi-worktree issues, and test gaps.
- Report findings ordered by severity (`Critical`, `High`, `Medium`, `Low`, or `Clean`) with exact file paths, symbol names, and line numbers in `Docs/Handoffs/TASK-034-review-batch2.md`.

## Required tests
- Static inspection (plus `python -m pytest tests/test_context.py tests/test_hooks.py tests/test_metrics.py tests/test_knowledge_graph.py` if permitted; record if denied).

## Stop conditions
- If `Write`/`Edit` to the handoff is denied, stop and report the full review in your final response.
- End by running `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-034-review-batch2.md`.
