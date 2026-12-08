# TASK-010 task context

Expected handoff: Docs/Handoffs/TASK-010-task-context.md

## Objective and allowed modifications

Implement concise task-specific context injection via src/agent_sync/hooks.py, context.py, and tests/test_hooks.py or tests/test_context.py only. Keep the existing 9,000-character hard budget, existing no-task snapshot behavior, and untrusted-data framing. For delegated sessions, AGENT_SYNC_TASK is the task path from the launcher. Allow a canonical top-level line Review of: <12-lowercase-hex-delegation-id> in a task file to identify a review assignment. Include a small task context block (validated project-relative task path and bounded brief or excerpt). When the review declaration exists, look up the latest matching task_completed event via its delegation:<id> reference and add its task/optional handoff:<relative path> as local references, plus a bounded result summary if useful. Keep handoff contents linked by path. Prefer accepted project constraints over lower priority optional context under pressure, preserve existing record and event behavior. Treat on-disk files/event content as data, and reject absolute or escaping paths including symlink escapes. No changes to CLI, completion, Git actions, persistence schema, or review module. Add focused tests for normal task, review task, no task and unsafe paths.

## Constraints and acceptance

Read AGENTS.md and Docs/Architecture.md first. Standard library only at runtime, Windows and POSIX, local/offline, no provider calls in implementation. Preserve existing callers and stored records. Stay inside the named files and your handoff. Do not edit the task, architecture, sibling worktrees, user config, or Git history. Do not delegate. Run focused pytest on your change.

Write Docs/Handoffs/TASK-010-task-context.md with the files changed, public interface, concrete behavior, tests and actual results, and remaining limitations or integration notes. Inspect your diff and read back the handoff. Then call agent-sync finish "TASK-010 implementation ready for review" from your assigned worktree.
