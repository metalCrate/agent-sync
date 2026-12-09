# PLAN-004 Plan: delegate to Antigravity (`agy`) headless

## Objective

Write an in-depth implementation PLAN (no code changes) for wiring the `agy`
runner into `agent-sync delegate`, so routes `hydrogen-t2`, `neon-t3` and
`neon-t4` in `src/agent_sync/data/providers.json` can become available.

Read first: AGENTS.md, Docs/Architecture.md (D24, D28, D29), Docs/Handoffs/
SESSION-2026-12-09-state.md, Docs/Handoffs/SEARCH-006-gemini-subscription.md,
and `src/agent_sync/delegate.py`, `hooks.py`, `mcp_server.py`, `main_session.py`
(how the `claude` runner launches, unattended/strict modes, `wait`, `finish`,
route validation, window launch on Windows and POSIX).

## Hard constraints the plan must respect

- Antigravity Additional Terms section 6: running the UNMODIFIED `agy` CLI headless
  (`agy -p`) as a tool or subagent from another harness is permitted. Using
  Antigravity OAuth tokens/credentials in third-party software, modifying or
  bypassing the runtime, and using `agy` as a raw model proxy for an external
  agent loop are prohibited. AgentSync must never read, copy, store or forward
  agy's credentials, never set ANTHROPIC_BASE_URL-style proxying to agy, and
  must treat agy as a separate agent with its own quota, context and tools.
- Earlier Google staff replies (Nov 2026) said orchestration under a consumer
  login was unsupported; the Dec 2026 terms revision permits it. The plan must
  include an explicit "terms check" gate and a user-visible notice, and say what
  to do if the position changes (fail closed, route stays unavailable).
- Standard library only; no outbound network or LLM calls in AgentSync (agy makes
  its own calls); Windows (paths with spaces, PowerShell 5.1, locked files) and POSIX.
- Unverified facts (agy hook tool names, whether an `allow` reply skips agy's
  own approval prompt, exact `agy` flags for headless, model selection, output
  format, exit codes, working-directory and permission flags, how to detect a
  logged-in state without touching credentials) must be listed as OPEN
  QUESTIONS with a verification procedure to run against a real agy install.
  Do not invent flags: mark any flag you cannot confirm from the repo or docs as
  "to verify".
- Delegated sessions cannot delegate; D24 route validation and fail-closed
  behaviour for unavailable routes must be preserved.

## Required contents of the plan

1. Goal, non-goals, and terms-compliance analysis.
2. Current state (what exists: routes, hooks install --client agy, mcp --client agy).
3. Design: runner abstraction in delegate.py, command construction, environment
   handling, prompt/task delivery, effort/model mapping, unattended vs strict vs
   interactive equivalents, `finish`/`wait` completion protocol for a runner that
   has no AgentSync hook guarantee, timeouts, concurrency limits, availability
   detection (`agy` on PATH, version check), and how routes flip to available.
4. Security and safety: no credential handling, containment, prompt-injection
   stance, secrets in logs.
5. Phased task breakdown (each phase: files, tests, acceptance criteria, a
   suggested route tier), including a first verification-only spike.
6. Test strategy without a real agy (fake `agy` executable fixture) plus a manual
   verification checklist for a real install.
7. Risks, open questions, and decisions needed from the owner.
8. Architecture changes proposed (as text only; do not edit Architecture.md).

## Allowed files and deliverable

Make no implementation changes. Create only `Docs/Plans/PLAN-004-agy-headless.md`
(plus the handoff below). Also write `Docs/Handoffs/PLAN-004-agy-headless.md`
(short: what you did, assumptions, anything you could not verify). English,
specific to this codebase (cite file names and function names you read). Read both files back after saving, then call
`agent-sync finish "agy plan drafted"` from the project directory.
