# TASK-008 completion evidence

Expected handoff: Docs/Handoffs/TASK-008-completion-evidence.md

## Objective and allowed modifications

Implement backward-compatible structured completion evidence. Own src/agent_sync/completion.py, the finish-specific portions of cli.py, hub.py, tests/test_completion.py and tests/test_hub.py. No database or event type changes. Add optional finish flags --handoff PATH, repeatable --file PATH, and --verification-file FILE containing a JSON verification object in the existing model (UTF-8/BOM support). A task may declare its default handoff on one canonical top-level line: Expected handoff: Docs/Handoffs/example.md (no Markdown markup). An explicit --handoff overrides that declaration. Require an actual readable regular project-local handoff if a path has been declared or supplied, use the canonical resolved project-relative POSIX path, and reject paths outside the project. Preserve the legacy finish event for tasks without a handoff declaration. With a handoff, add reference handoff:<relative path> while keeping the task path and delegation:<id>. Reuse changed_files and verification; keep tool results self-reported. Keep existing hub JSON compatible and show the handoff in hub text. Add focused tests for legacy, declaration, override, path escape and complete evidence. No changes to review or context code.

## Constraints and acceptance

Read AGENTS.md and Docs/Architecture.md first. Standard library only at runtime, Windows and POSIX, local/offline, no provider calls in implementation. Preserve existing callers and stored records. Stay inside the named files and your handoff. Do not edit the task, architecture, sibling worktrees, user config, or Git history. Do not delegate. Run focused pytest on your change.

Write Docs/Handoffs/TASK-008-completion-evidence.md with the files changed, public interface, concrete behavior, tests and actual results, and remaining limitations or integration notes. Inspect your diff and read back the handoff. Then call agent-sync finish "TASK-008 implementation ready for review" from your assigned worktree.
