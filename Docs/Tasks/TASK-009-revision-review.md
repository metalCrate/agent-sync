# TASK-009 revision review

Expected handoff: Docs/Handoffs/TASK-009-revision-review.md

## Objective and allowed modifications

Implement revision-bound local review data and packet assembly in new src/agent_sync/review.py and tests/test_review.py only. The integrator will wire the CLI and hub; expose and document a small Python API. Input: project root, delegation ID, a specific git base and target commit (resolve to full object IDs without a shell), and recorded completion event. Build a review packet with task path, optional handoff from references entry handoff:<relative path>, changed paths from the exact base-to-target Git diff, base and target commits, and reported verification. Require local Git, validate reference/path inputs, attach no working-tree diff to a committed revision, and make current target vs reviewed target explicit. Add record_review using existing append-only AgentSync events: implement via type note if supported (inspect models), references review:<delegation id>, reviewed-base:<SHA>, reviewed-head:<SHA>, and review-outcome:<pass|needs_changes|blocked>; summary required. If note is unavailable, choose an existing sensible generic event type and report it. Link to completion event ID in another reference completion-event:<id>. Do not reuse task_completed (wait would misclassify it). No subprocess shell, no checks execution or workflow launches. Test Git temp repo with two commits, legacy completion, malformed or missing IDs, and review record does not satisfy wait; use an explicit read API for reviews if small. Keep CLI independent for integrator.

## Constraints and acceptance

Read AGENTS.md and Docs/Architecture.md first. Standard library only at runtime, Windows and POSIX, local/offline, no provider calls in implementation. Preserve existing callers and stored records. Stay inside the named files and your handoff. Do not edit the task, architecture, sibling worktrees, user config, or Git history. Do not delegate. Run focused pytest on your change.

Write Docs/Handoffs/TASK-009-revision-review.md with the files changed, public interface, concrete behavior, tests and actual results, and remaining limitations or integration notes. Inspect your diff and read back the handoff. Then call agent-sync finish "TASK-009 implementation ready for review" from your assigned worktree.
