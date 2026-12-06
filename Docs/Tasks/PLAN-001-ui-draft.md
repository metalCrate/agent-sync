# PLAN-001 AgentSync UI draft

## Objective

Design a general local AgentSync UI, with a main hub for active agents and tasks. Deliver a planning handoff only.

## Relevant files and constraints

Read `Docs/Architecture.md` (authoritative), `README.md`, and `src/agent_sync/{core,delegate,completion,main_session,locks,hooks,paths,cli}.py`. Inspect the associated tests if useful. Runtime remains Python 3.11+ standard library only, Windows and POSIX, with no network or LLM calls in AgentSync itself. No further delegation.

## Allowed modifications and handoff

Create only `Docs/Handoffs/PLAN-001-ui-draft.md`. Do not modify code, tests, configuration, architecture, or other files.

## Acceptance criteria and required checks

Recommend a UI surface and explain tradeoffs. Sketch hub, task detail, project activity and knowledge views, and describe an incremental rollout. Verify against code which agent and task states are observable today, where cross-project discovery and stable IDs are missing, and how to handle locks, stale sessions, worktrees, provider slots, and reports versus verified acceptance. Name concrete interfaces, files, traceable evidence, and milestone tests. Cross-check factual claims by reading source and cite file and function names. No runtime tests required for this plan. Publish completion with `agent-sync finish "UI draft ready"`.
