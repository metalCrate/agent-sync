# PLAN-002 AgentSync UI review and revision

## Objective

Review Qwen4's `Docs/Handoffs/PLAN-001-ui-draft.md` against the repository and produce a revised UI plan with a main hub for active agents and their tasks.

## Relevant files and constraints

Read the draft if available. If Qwen4 is still drafting, independently review the proposed direction: a local read-only desktop hub, explicit project roots, lifecycle signals for managed runs, and separate report and verification status. Verify against `Docs/Architecture.md`, `README.md`, and actual code and tests under `src/agent_sync/` and `tests/`. Architecture is binding. Respect Python 3.11+ standard library only, offline operation, Windows and POSIX, and no further delegation.

## Allowed modifications and handoff

Create only `Docs/Handoffs/PLAN-002-ui-review.md`. Do not modify the draft, implementation, tests, configuration, architecture, or other files.

## Acceptance criteria and required checks

Identify concrete corrections and explain their impact. Return a revised, prioritized plan covering scope, user flows, UI technology, inventory, state derivation and uncertainty, data/API changes, platform edge cases, milestones, and acceptance tests. Check source and cite functions for claims about what the hub can observe, including unmanaged agents, queued and running sessions, worktrees, and separation of task report from verification. No runtime tests required for this plan. Publish completion with `agent-sync finish "UI revision ready"`.
