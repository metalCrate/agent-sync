# RESEARCH-001 Can AgentSync Estimate Tokens per Second per Model and Agent Type?

Expected handoff: Docs/Handoffs/RESEARCH-001-token-rate-estimation.md

## Objective
Investigate, read-only, whether the existing logging, events, sessions and
architecture can estimate output or total tokens per second across multiple
runs, grouped by model and by agent type (main, delegated, reviewer).
Answer yes/no/partly for each measurement, and name the exact missing pieces.

## Relevant files
- Docs/Architecture.md (D9-D12, D24-D28 and anything on logs or events)
- src/agent_sync/hooks.py (what SessionStart, Stop, PostToolUse record)
- src/agent_sync/db.py, src/agent_sync/core.py (event and session storage)
- src/agent_sync/delegate.py, src/agent_sync/main_session.py (model, route, timing)
- src/agent_sync/metrics.py (existing offline metrics)
- src/agent_sync/completion.py (task reports)
- Claude Code hook payloads: check the tests/ fixtures for any usage or token fields

## Questions to answer
1. Which durations are recorded: session start/end, delegation launch/finish, per-turn timing? Give file:line.
2. Which token counts are available to AgentSync at all? If Claude Code hooks do not pass usage, say so and cite the fixture or schema used.
3. Which fields identify model and agent type on each record, and are they reliable (e.g. SessionStart without model)?
4. Could ~3 runs per model/agent type give a rate: list the minimal new fields and where to store them, respecting no-network and no-key rules.
5. Recommend the smallest change that would make the estimate reliable, without implementing it.

## Allowed modifications
- Docs/Handoffs/RESEARCH-001-token-rate-estimation.md only.

## Prohibited modifications
- No source, test, config, or Architecture changes. Do not commit. Do not delegate.
- Do not read secret values or key files.

## Acceptance criteria
- Each question answered with file:line evidence or an explicit "not found".
- A short verdict table: measurement, available, source, gap.

## Required tests
- None. Read-only research.

## Stop conditions
- Stop if a needed source file is missing; record it in the handoff.
