# SEARCH-001 Locate the implementation plan document

## Objective

Search the repository (read-only) to determine whether the project has an implementation plan in a Markdown (`.md`) file, and report where it is.

## Relevant files and constraints

This is a read-only exploration task. Do not delegate further and do not change source, tests, configuration, or any existing project files. Candidate places to look include `Docs/` (e.g. `Docs/Architecture.md`, `Docs/Tasks/PLAN-*.md`), the repository root (e.g. `AgentSync_Project_Proposal.md`), and any other `.md` files anywhere in the repo. Distinguish a full implementation plan from task-level plans, proposals, or architecture descriptions, and say which file(s), if any, constitute the project implementation plan.

## Allowed modifications and expected handoff

Create only `Docs/Handoffs/SEARCH-001.md` as the handoff. It must state: whether an implementation plan `.md` exists (yes/no), the path(s) of the file(s) found, a one- or two-sentence summary of each candidate's scope, and which one (if any) is the overall project implementation plan.

## Required check and acceptance criteria

Base every claim on files actually read or searched; list the search commands or globs used in the handoff. Then run `agent-sync finish "<one-line answer>"`.
