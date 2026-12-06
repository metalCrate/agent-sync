# TASK-006: Built-in delegation

Model: qwen4-max

## Objective
Let AgentSync launch external coding agents by itself, needing only Python, Claude Code and an API key.

## Relevant files
`CLAUDE.md`, `Docs/Architecture.md` (D12, D20 and D24 are binding), `src/agent_sync/{cli,installer,paths}.py`. For reference, read-only: `C:\Users\PC\.claude\tools\{Open-QwenAgent,Start-QwenAgent}.ps1`, `C:\Users\PC\.claude\tools\trust_qwen_folder.py`, `C:\Users\PC\.claude\skills\delegate-qwen\SKILL.md`.

## Allowed modifications
- Create `src/agent_sync/delegate.py`, `src/agent_sync/data/{providers.json,delegate_skill.md}`, `tests/test_delegate.py`, `README.md`, `Docs/Handoffs/TASK-006.md`.
- Extend `cli.py`, `errors.py`, and `GUIDE_TEXT`.

## Prohibited modifications
- Everything under `~/.claude*`. The user keeps those scripts for work outside AgentSync.
- `Docs/Architecture.md`, `pyproject.toml`, other modules, existing tests.
- Do not start `claude`, call a model, or read or print a real API key. Tests use a fake `claude`, a fake home and fake keys. No runtime dependencies, no git commits.

## Specification

### Providers
```json
{
  "schema_version": 1,
  "default_model": "deepseek-v4.1-flash-1017",
  "providers": {
    "qwencloud": {
      "base_url": "https://token-plan.maas.qwencloudapi.com/apps/anthropic",
      "key_env": "QWENCLOUD_API_KEY",
      "profile": "~/.claude-qwen",
      "models": {"<model>": "<role>"}
    }
  }
}
```
- Ship the three models with their roles from the existing skill. `~/.agent-sync/providers.json` has the same format; its providers replace shipped ones of the same name, and its `default_model` wins. A model offered by two providers is an error.
- Validate strictly and name the field. `base_url` must be `https`, or `http` for localhost. `profile` must not be `~/.claude`.
- The key comes from the environment, then on Windows from the user's environment in the registry.

### CLI
```text
agent-sync delegate --list
agent-sync delegate --task FILE [--model M] [--project DIR] [--here]
agent-sync skill install [--force]
agent-sync skill uninstall
```
- `--project` defaults to the AgentSync root, otherwise the current directory. The task must be an existing file inside the project. `--list` shows models, roles, the default and whether each key is set, never its value.
- Check everything before opening a window: model, task, key, `claude`.
- Without `--here`, Windows opens a new console running the same command with `--here`, and returns at once, stating that completion is not verified. That window stays open until Enter is pressed after Claude exits. It must be a real terminal even when the caller's stdin and stdout are pipes; attach `CONIN$` and `CONOUT$` if necessary. On other systems, print the `--here` command for the user to run.
- **Environment of `claude`:** remove every `ANTHROPIC_*`, `CLAUDE*` and `AGENT_SYNC_*` variable except `CLAUDE_CODE_GIT_BASH_PATH`, because inherited tokens, headers and session IDs must not reach another provider. Then set what `Start-QwenAgent.ps1` sets, plus `AGENT_SYNC_DELEGATED=1`. If that variable is already set, `delegate` refuses to run.
- **Finding `claude`:** use PATH, but never an executable inside the project or the current directory. If it is a `.cmd` or `.bat` file, reject task paths containing any of `"%&|<>^!`.
- **Prompt:** one line with the meaning of the existing one, naming the task by its relative path. Pass `--model`. Add no permission flags.
- **Folder trust:** same rule and file handling as `trust_qwen_folder.py`. Failure is a note, not an error.

### Skill
`skill install` writes `.claude/skills/agent-sync-delegate/SKILL.md` in the project. Keep the approval flow, task requirements, security rules and responsibility of the existing skill, but use `agent-sync delegate`, and refer to `--list` instead of repeating the models. The skill name is `agent-sync-delegate`, so that it does not shadow `delegate-qwen`. If the file exists with other content, fail unless `--force`. `uninstall` removes only an unmodified file, and directories it leaves empty.

### README
At most one page: purpose, requirements, installation, hooks, key setup (without putting a key into a file or the shell history), delegation, and adding a provider.

## Acceptance criteria and required tests
1. Every provider rule; user overrides; a `providers.json` in the project or in `.agent-sync/` has no effect.
2. A fake `claude` records its arguments and environment: correct values, no inherited `ANTHROPIC_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_CUSTOM_HEADERS` or `AGENT_SYNC_SESSION`.
3. The key never appears in arguments, output or any created file.
4. A missing key, unknown model, outside or missing task, missing `claude`, and nested delegation all fail before a window opens.
5. A planted `claude` in the project or current directory is never run.
6. On Windows, a real new console started by a caller with piped stdin and stdout gives the fake `claude` a terminal (`isatty`). Close the window automatically in the test.
7. Paths with spaces and non-ASCII characters; the `.cmd` character check.
8. Folder trust: exact folder only, and the main profile is never modified.
9. Skill install, repeat, modified file, `--force`, uninstall. The shipped data files load from the installed package.

`python -m pytest` passes in full.

## Handoff
`Docs/Handoffs/TASK-006.md`: files changed, exact test command and its real output summary, every deviation however small, limitations, open questions. Report failures as failures.
