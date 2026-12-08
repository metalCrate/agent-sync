# TASK-031 Offline Metrics and Evaluation Corpus (P2.1)

Expected handoff: Docs/Handoffs/TASK-031-offline-metrics-and-evals.md

## Objective
Build a read-only offline metrics module over existing AgentSync events/sessions and a small deterministic evaluation corpus to measure context selection and delegation outcomes.

## Relevant files
- `src/agent_sync/core.py`
- `src/agent_sync/models.py`
- `Docs/Handoffs/TASK-025-agentic-memory-rag-research.md`
- `Docs/Handoffs/TASK-014-roadmap-review.md`

## Architectural constraints
- `Docs/Architecture.md`: Python 3.11+ stdlib only, no outbound network/LLM calls, read-only queries only.
- Must work on Windows paths with spaces and POSIX.

## Allowed modifications
- `src/agent_sync/metrics.py` (new)
- `evals/` (new directory for offline eval fixtures & runner)
- `tests/test_metrics.py` (new)
- `Docs/Handoffs/TASK-031-offline-metrics-and-evals.md`

## Prohibited modifications
- Do not modify existing `src/agent_sync/*.py` modules (`cli.py`, `core.py`, `db.py`, etc.) or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
1. `metrics.py` computes deterministic, read-only delegation metrics from an `AgentSync` instance or readonly DB (completion counts, duration stats, verification status breakdown, honest `ended`/`timeout`/`unknown` states — no token/cost claims).
2. `evals/` provides an offline, deterministic context-selection eval fixture set (including global invariants, scoped records, negative/no-op controls) that runs without network or LLM calls.
3. Unit tests cover empty DBs, mixed outcomes, and Windows-style paths with spaces.

## Required tests
- `python -m pytest tests/test_metrics.py`

## Stop conditions
- If `AgentSync.open_readonly` lacks a needed query helper, implement read-only SQLite queries via `db.connect_readonly` or document the missing `core.py` method in the handoff.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-031-offline-metrics-and-evals.md`.
