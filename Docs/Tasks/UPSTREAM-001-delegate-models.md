# UPSTREAM-001: Three-model setup for the delegate-qwen skill

Model: qwen4-max

This task changes the user's installed delegation tooling, not AgentSync. Ignore the AgentSync architecture.

## Objective
Make the `delegate-qwen` skill and its Windows launchers use exactly these QwenCloud models:

| Model | Role |
| --- | --- |
| `deepseek-v4.1-flash-1017` | Default: bounded fixes, regression tests, routine refactoring, repository exploration |
| `qwen4-max` | Difficult, well-specified implementation that spans multiple files |
| `glm-5.4` | Independent review, a second diagnosis, or a fresh attempt when the first model stalls |

## Relevant files and allowed modifications
1. `C:\Users\PC\.claude\skills\delegate-qwen\SKILL.md`
   - Replace the "Available models" list with the three models and roles above. Remove `deepseek-v4-pro-0813` everywhere.
   - Update step 2 of "Delegation procedure" to select by these roles, with `deepseek-v4.1-flash-1017` as the default.
   - Tell Claude to always pass the selected model explicitly with `-Model`.
2. `C:\Users\PC\.claude\tools\Open-QwenAgent.ps1` and `C:\Users\PC\.claude\tools\Start-QwenAgent.ps1`
   - Change only the default value of `$Model` to `deepseek-v4.1-flash-1017`.
3. Create `Docs/Handoffs/UPSTREAM-001.md` in this project.

## Constraints
- Edit in place with small, targeted edits. Keep each file's encoding and line endings.
- Explicit `-Model` arguments must keep working: no `ValidateSet` or other new restrictions.

## Prohibited modifications
- Any other file, including everything else under `C:\Users\PC\.claude` and `C:\Users\PC\.claude-qwen`.
- The authentication setup, provider URL and environment variable handling in `Start-QwenAgent.ps1`.
- The skill's frontmatter, approval flow, task and handoff requirements, security rules, and Claude's responsibility for integration.
- Do not run either launcher, call a model, or read or print the value of any API key.
- No git commits.

## Acceptance criteria and required tests
1. The distinct model IDs in `SKILL.md` are exactly the three above.
2. Both scripts parse without errors in Windows PowerShell 5.1, using `[System.Management.Automation.Language.Parser]::ParseFile` (this does not run them).
3. The parsed default of the `Model` parameter is `deepseek-v4.1-flash-1017` in both scripts.
4. `Open-QwenAgent.ps1` still forwards `-Model` to `Start-QwenAgent.ps1`.

## Handoff
`Docs/Handoffs/UPSTREAM-001.md`: changed files with the changed lines before and after, the exact verification commands and their real output, and any deviation. Report failures as failures.
