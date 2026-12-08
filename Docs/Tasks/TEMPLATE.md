# TASK-XXX <short title>

Expected handoff: Docs/Handoffs/TASK-XXX-short-title.md

<!--
Copy this file to Docs/Tasks/TASK-XXX-short-title.md and replace every
placeholder. Keep the "Expected handoff:" line top-level (column 0, no
Markdown markup, outside code fences): it is the canonical declaration that
`agent-sync finish` links and that unattended launch pre-approves for writing.
Every task declares a handoff, including research and review tasks. A
read-only task is one whose Allowed modifications list contains only the
handoff file. `delegate` warns (it does not block) when the handoff
declaration, the scope or the acceptance criteria are missing.

For a review task, also add a top-level line naming the delegation under
review, with its 12-hex id, so the prior report is injected as context:

```text
Review of: 0123456789ab
```
-->

## Objective

<What changes, and why. One short paragraph; the task must be self-contained.>

## Relevant files

- `src/...`
- `tests/...`

## Architectural constraints

- `Docs/Architecture.md` <decision ids, e.g. D24, D25>.
- Python 3.11+ stdlib only at runtime; Windows (paths with spaces, cmd.exe
  metacharacters, PowerShell BOMs, locked files) and POSIX compatible.

## Allowed modifications

- <exact project-relative files the agent may write; always include the
  declared handoff file>

## Prohibited modifications

- <files and systems the agent must not touch>
- Do not commit or delegate further.

## Acceptance criteria

1. <Observable, checkable outcomes. The agent checks each one before
   finishing and reports actual pass/fail.>

## Required tests

- `python -m pytest tests/<file>.py`

## Stop conditions

- <When to stop and report instead of continuing, e.g. an unverifiable
  external behavior: implement the bounded part, document it, flag it.>
- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-XXX-short-title.md`.
