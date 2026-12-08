# TASK-029 Handoff — Unattended Handoff Write, Task Schema, Mode-Aware Prompt

Delegation: this session (TASK-029). Scope: P0.4, P1.1, P1.2, L4.
Result: **implemented and tested; one live smoke test flagged as unverified**
(see Stop conditions below). No commits, no further delegation, no prohibited
file touched.

## What was implemented

### P0.4 — Scoped handoff writes in unattended mode (`delegate.py`)
- New `task_handoff_scope(project, task_rel)` parses the task's canonical
  `Expected handoff:` declaration via `completion._declared_handoff` (the
  existing fence-aware, BOM-safe parser; reused because `completion.py` is
  prohibited) and validates it: resolved inside the project (symlinks
  resolved, `..` and absolute-outside rejected), not an existing directory,
  and free of gitignore metacharacters (`* ? [ ] ! # \`), control characters
  and trailing whitespace, so the rule can never widen beyond the exact file.
  Returns `(relative POSIX path, problem)`; the file need not exist yet.
- In `run_here`, unattended launches with a validated declaration append
  `,Edit(<rel>),Write(<rel>)` to the existing `--allowedTools` value
  (`FINISH_TOOLS`). Interactive launches are unchanged (writes still prompt).
  No wildcard, no other file, no `bypassPermissions` anywhere.
- `prepare` cmd-checks the handoff path (`check_cmd_task_path` gained a
  `kind=` label so the error says "handoff path … rename the handoff file")
  before a window opens, since the path reaches the prompt in both modes and
  the rule string in unattended mode through `cmd.exe` for a `.cmd` claude.

### P1.1 + L4 — Task template, launch warnings, skill reconciliation
- New `Docs/Tasks/TEMPLATE.md`: Title, top-level `Expected handoff:`,
  Objective, Relevant files, Architectural constraints, Allowed/Prohibited
  modifications, Acceptance criteria, Required tests, Stop conditions. The
  `Review of: <12-hex id>` example is inside a code fence so a copied
  template never triggers the report-injection path by accident
  (verified with `hooks._review_declaration` in a test). Guidance covers
  read-only tasks (only the handoff writable) and the finish command.
- New `task_schema_warnings(project, task_rel)`: non-blocking warnings for a
  missing `Expected handoff:` declaration, missing `## Allowed modifications`
  or `## Acceptance criteria` headings (fence-aware, case-insensitive,
  heading-prefix match), or an unsafe/out-of-project declaration. Printed by
  `prepare` **to stderr** so `delegate --json` stdout and the MCP protocol
  stream stay pure (MCP also redirects stdout to stderr via `_claim_stdio`).
  Warnings appear in both the outer terminal and the `--here` child console
  (prepare runs in both processes) — intentional, non-blocking.
- `delegate_skill.md`, `codex_skill.md` and the installed
  `.agents/skills/agent-sync-delegate/SKILL.md`: "Do not launch unattended or
  scheduled agents" replaced with D24's explicit opt-in rule (one shared
  paragraph, identical in all three); task-requirements sections now
  reference the template, the exact top-level declaration lines, and the
  warning behavior. The `.agents` copy is byte-identical to the shipped
  `codex_skill.md` (it had drifted to an older wait-policy revision; it is
  now re-synced, so `skill install --agent codex` is a no-op again).

### P1.2 — Mode-aware prompt with definition of done (`delegate.py`)
- `PROMPT_TEMPLATE` is now five shared clauses (single-line): identity;
  "Read the task specification at: {task} and the project files it names"
  (replaces the vague documentation clause); scope + no-recursive-delegation
  + no-unrelated-systems; record results in the declared handoff; **"Before
  finishing, check each acceptance criterion and run the required tests;
  report actual pass/fail or why not."**
- `build_prompt` adds exactly one mode clause (six total): interactive keeps
  "Ask before exceeding the approved scope."; unattended uses "No user is
  available: if a permission is denied or you would exceed the approved
  scope, stop and report what is blocked via agent-sync finish; do not wait
  for approval." Without a delegation (no finish pre-approval) the unattended
  clause drops the finish mention and just says stop.
- When tracked and a handoff is declared, both modes append: "The task's
  handoff file is <rel>; write your report there and agent-sync finish links
  it automatically." `FINISH_PROMPT` itself is unchanged. The ≤6-clause
  constraint is applied to template + mode clause; the finish/handoff
  sentences remain a separate appended instruction as before.

## Changed files
- `src/agent_sync/delegate.py` (prompt, `build_prompt`, `handoff_prompt`,
  `task_handoff_scope`, `task_schema_warnings`, `run_here` rules, `prepare`
  warnings + cmd check, `check_cmd_task_path` kind label, docstrings)
- `src/agent_sync/data/delegate_skill.md`
- `src/agent_sync/data/codex_skill.md`
- `.agents/skills/agent-sync-delegate/SKILL.md` (re-synced to shipped codex skill)
- `Docs/Tasks/TEMPLATE.md` (new)
- `tests/test_delegate.py` (2 existing prompt assertions updated; ~40 new
  tests: handoff-scope validation, schema warnings, mode-aware prompt content,
  scoped pre-approval argv/CLI, skill/template sync)
- `Docs/Handoffs/TASK-029-unattended-handoff-and-task-schema.md` (this file)

No other file was modified. The pre-existing uncommitted working-tree
changes (Architecture.md, cli.py, completion.py, mcp_server.py, test_mcp.py,
etc.) were left untouched.

## Tests (actual results)
- Required: `python -m pytest tests/test_delegate.py tests/test_installer.py`
  → **282 passed, 8 skipped** (baseline before changes: 242 passed, 7 skipped).
- Full suite: `python -m pytest` → **1164 passed, 14 skipped** (Windows,
  Python 3.13). One intermediate failure, `test_mcp.py::TestSkill::
  test_codex_skill_content`, was fixed **within allowed files**: that test
  requires the Claude skill's Task-requirements/Security/Responsibility
  sections to appear verbatim in the codex skill, so the unattended-opt-in
  paragraph was unified across both skills instead of editing `test_mcp.py`.
- Skips are platform gates (POSIX-only tests on Windows, `.cmd` checks) plus
  two symlink-escape tests skipped because this Windows machine does not
  permit symlink creation; the escape rejection shares the tested
  `resolve()`/`relative_to` path with the `..` cases.

## Exact flag format (for the live `-p` smoke test)
Unattended argv tail, one `--allowedTools` value, comma-separated:

```
--allowedTools "Bash(agent-sync finish *),PowerShell(agent-sync finish *),Edit(Docs/Handoffs/<file>.md),Write(Docs/Handoffs/<file>.md)"
```

Documentation findings (official docs, retrieved 2026-12-08):
- https://code.claude.com/docs/en/permissions — file rules are matched as
  **`Edit(path)` for Edit, Write and NotebookEdit alike**; a `Write(path)`
  rule "is accepted but doesn't match" current versions. `Edit(<rel>)` is
  therefore the effective rule; `Write(<rel>)` is kept alongside only for
  older Claude Code versions (harmless inert rule today).
- Patterns are gitignore-style; `path` anchors at the current directory
  (claude runs with `cwd=project`), and CLI-flag rules anchor `/path` at the
  project root. A pattern containing slashes matches only at its anchored
  location. On Windows, paths are normalized to POSIX before matching, so
  the project-relative `/` form is used. Spaces and parentheses in paths are
  matched as spelled; the existing cmd-metacharacter gate covers `"%&|<>^!`.
- Allow rules apply through a symlink only when both the requested path and
  its target match, so a handoff symlinked outside the project stays denied.

## Limitations and unresolved issues
1. **Live smoke test not run (stop condition exercised).** The rule syntax is
   documented and the argv is unit/CLI-tested through a fake claude on
   Windows (including `.cmd` quoting, spaces and Unicode), but whether
   `dontAsk` + `--permission-prompts none` + this `--allowedTools` value
   actually pre-approves a real `Write` tool call to the exact handoff in
   `-p` mode on Windows is **unverified**. Suggested smoke: an unattended
   task declaring a handoff; confirm (a) the handoff write succeeds,
   (b) a write to any other path is denied, (c) `finish` links
   `handoff:<path>`, (d) a write to a file *inside a directory named like the
   handoff* is denied (gitignore patterns can match a directory prefix;
   launch rejects an existing directory but cannot prevent a mid-run mkdir —
   residual edge to check live).
2. `Write(<rel>)` compatibility with older Claude Code versions is assumed
   from the docs' "legacy" phrasing, not measured.
3. Schema warnings are heading/declaration presence checks only (warn, not
   block, per the task); they do not validate content quality, and a task
   quoting the template inside a fence cannot fake compliance.
4. `task_handoff_scope` calls the private `completion._declared_handoff`
   (same package) because `completion.py` was off-limits; if a public parser
   is ever exposed, switch to it.
5. The verbatim-section sync test in `test_mcp.py` constrains future skill
   edits: the three shared sections must stay word-identical between the two
   shipped skills (and the `.agents` copy must track `codex_skill.md`).
6. P1.1's optional `task check` CLI subcommand and MCP-side warning surfacing
   were listed in the TASK-026 plan but are outside this task's allowed
   files (`cli.py`, `mcp_server.py` prohibited); not implemented.

## Acceptance criteria mapping
1. P0.4: scoped `Edit`/`Write` pre-approval for the validated declared path
   only, alongside `finish` — implemented + tested (argv, CLI, invalid-path
   and interactive negatives). Live behavior flagged above.
2. P1.1 & L4: `Docs/Tasks/TEMPLATE.md` created; non-blocking stderr warnings
   for missing handoff/scope/acceptance; all three skill copies reconciled
   with D24's opt-in rule and re-synced — implemented + tested.
3. P1.2: mode-split clauses; unattended has no "ask" and stops-and-reports
   via `finish` on denial/scope limit; both modes check acceptance criteria,
   run required tests, and name/link the declared handoff; single-line,
   six clauses — implemented + tested.
