# PLAN-003 Local web hub

Expected handoff: Docs/Handoffs/PLAN-003-local-web-hub.md

## Objective

Act as the primary planning agent. Design a local-browser interface for
AgentSync's currently dense text hub. Plan a practical dashboard for active
work, a searchable history of tasks and agent sessions, and a view of who
launched or originated from whom when the available evidence supports it.

## Repository sources and constraints

Read AGENTS.md, Docs/Architecture.md, README.md, existing hub tasks/handoffs
and prior UI drafts. Check the current working tree, including hub.py,
core.py, db.py, completion.py, delegate.py, main_session.py, hooks.py,
mcp_server.py, review.py, and relevant tests for critical claims. The current
uncommitted completion evidence, review, and context features count as the
implementation under review. Work locally. No research on the public web,
implementation, commits or further agent launches.

Preserve offline, standard-library runtime, Windows/POSIX, read-only hub
semantics, existing CLI/JSON consumers, project registry and database/worktree
identity. A web runtime may serve bundled plain HTML/CSS/JavaScript via a
loopback HTTP server. Compare launch/routing options and choose one. Cover
safe local serving, responsiveness, accessibility, empty/loading/error
states, and how to keep tables and timelines fast as history grows.

Identify what can already be joined reliably, what historical records are
missing, and what must be persisted for future lineage. Treat parent
delegation, main-session clear/resume/fork, task-producing session, and
in-session helpers as distinct relationships. Avoid guessing from timestamps,
model names, or shared worktrees. Define fallback labels and an incremental
instrumentation plan with explicit event timing, durable IDs and legacy
compatibility. Explain the behavior if no originating session was supplied.

## Deliverable

Write only Docs/Handoffs/PLAN-003-local-web-hub.md. Include an executive
decision, example user flows or layout, audit of current evidence with
file/function names, architecture and data/API contracts, three or four
implementation milestones, concrete acceptance tests, risks, and open
decisions. Aim for roughly 1,500 to 2,500 words. Read it back after saving.
End the conversation with "PLAN-003 handoff written". This is an AgentSync
main session, so no delegation finish command is expected.
