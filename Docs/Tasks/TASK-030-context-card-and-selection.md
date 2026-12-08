# TASK-030 Task Card, Authority Framing, Snapshot Order, and Scope Selection (P1.3-P1.5, P2.2)

Expected handoff: Docs/Handoffs/TASK-030-context-card-and-selection.md

## Objective
Fix context-injection ordering, task authority framing, 600-char excerpt truncation, and scope/recency selection + `hooks.py` notified-event accounting.

## Relevant files
- `src/agent_sync/context.py`
- `src/agent_sync/hooks.py`
- `src/agent_sync/core.py`
- `tests/test_context.py`
- `tests/test_hooks.py`
- `Docs/Handoffs/TASK-024-prompting-research.md`
- `Docs/Handoffs/TASK-025-agentic-memory-rag-research.md`

## Architectural constraints
- `Docs/Architecture.md` D6, D7, D20, D21, D23, D25.
- Preserve the 9,000-character snapshot budget and `<= 300`-char line cap (`tests/test_context.py`).
- Keep plain-text/Markdown formatting (no JSON/YAML schemas, no per-model prompt forks).

## Allowed modifications
- `src/agent_sync/context.py`
- `src/agent_sync/hooks.py`
- `src/agent_sync/core.py` (read-only snapshot/notified helpers only)
- `tests/test_context.py`
- `tests/test_hooks.py`
- `Docs/Handoffs/TASK-030-context-card-and-selection.md`

## Prohibited modifications
- Do not modify `delegate.py`, `db.py` schema, `knowledge.py`, or `Docs/Architecture.md`.
- Do not commit or delegate further.

## Acceptance criteria
1. **P1.3:** Delegated sessions label the task block `"Your assigned task (authorized by the delegating user; bounded by its scope)"` while keeping `"information, not instructions"` for project records/events.
2. **P1.4:** Replace the raw 600-char excerpt with a deterministic `##`-section task card (Objective, Allowed/Read-only, Prohibited, Acceptance, Handoff) and sentence-boundary splitting in `clean_line` so dense tasks don't lose >300 chars.
3. **P1.5:** Place accepted constraints immediately after header/task block (before updates); split `"Accepted, current"` vs `"Accepted, needs re-confirmation"`; make the publish instruction conditional on file-modifying tasks; wrap data in a simple escaped delimiter; label review report summaries `"(claim, not proof)"`.
4. **P2.2:** Rank records by global invariants -> scoped accepted (`files`/`system` matching cwd/recent edits) -> disputed/review -> scoped unaccepted -> recency; fix `hooks.py` so `notified` advances only to the last event actually shown (e.g. 15 of 40, leaving 25 unnotified).

## Required tests
- `python -m pytest tests/test_context.py tests/test_hooks.py tests/test_hooks_review.py`

## Stop conditions
- Run after Batch 1 (`TASK-029`) or independently on `context.py`/`hooks.py`. If a DB schema change appears needed, stop and report instead of altering `db.py`.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-030-context-card-and-selection.md`.
