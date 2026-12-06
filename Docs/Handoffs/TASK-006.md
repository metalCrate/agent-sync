# TASK-006 handoff: Built-in delegation

Task: `Docs/Tasks/TASK-006-delegation.md`
Date: 2026-12-06
Status: **Complete.** `python -m pytest` passes in full: **693 passed, 10 skipped**
(562 pre-existing + 131 new; 7 pre-existing skips + 3 new platform-conditional
skips). No real `claude` was started, no model called, no real API key read or
printed, nothing under `~/.claude*` modified, no git commits.

## Files changed

Created:
- `src/agent_sync/delegate.py` — providers (load/validate/merge), key lookup
  (env, then Windows registry), claude environment construction, PATH search
  with project/cwd exclusion, task resolution, `.cmd` character check,
  one-line prompt, folder trust copy, new-console launch, `--here` runner,
  `--list`, skill install/uninstall.
- `src/agent_sync/data/providers.json` — shipped qwencloud provider with the
  three models and their exact roles from the current `delegate-qwen` skill;
  default `deepseek-v4.1-flash-1017`.
- `src/agent_sync/data/delegate_skill.md` — the `agent-sync-delegate` skill:
  approval flow, task requirements, security rules and responsibility kept
  from the existing skill; launches via `agent-sync delegate`; models/roles
  come from `--list` instead of a copied list.
- `tests/test_delegate.py` — 134 tests (131 run on Windows, 3 skipped).
- `README.md` — one page: purpose, requirements, installation, hooks, key
  setup without files/history, delegation, adding a provider.
- `Docs/Handoffs/TASK-006.md` — this file.

Extended (allowed):
- `src/agent_sync/cli.py` — `delegate` parser (`--list/--task/--model/
  --project/--here`, `--json` via the common parent) and `skill install
  [--force]` / `skill uninstall`; dispatch for both before `AgentSync.open()`
  (no database needed); `GUIDE_TEXT` section 5 with the four new commands
  (the existing guide test parses every guide line — still green).
- `src/agent_sync/errors.py` — added `DelegationError(AgentSyncError)` (exit 1).

Nothing else was modified. `Docs/Architecture.md`, `pyproject.toml`, other
modules, existing tests and everything under `~/.claude*` are untouched.

## Test commands and real output

```
python -m pytest tests/test_delegate.py -q
131 passed, 3 skipped in 11.24s

python -m pytest -q
693 passed, 10 skipped in 224.49s (0:03:44)
```

New-test skips on this Windows machine (all platform-conditional):
- `TestFindClaude::test_non_executable_skipped` — POSIX executable bit.
- `TestTaskResolution::test_symlink_escape_rejected` — symlink creation not
  permitted on this account (containment uses `resolve()`, so the guard is
  still in force; the plain outside-project case is tested).
- `TestPosixOuter::test_prints_here_command_without_running` — POSIX branch.

Acceptance coverage (all exercised with a fake home, fake `claude` — a
`.cmd` wrapper around a Python recorder on Windows, a shell script on POSIX —
and fake keys; the recorder hashes token values so no key plaintext is ever
written):
1. Every provider rule (24 invalid-field cases naming the field, http-on-
   localhost allowed, BOM tolerated, invalid JSON names the file); user
   overrides replace by name and default wins; duplicate model across
   providers errors; `providers.json` in the project and in `.agent-sync/`
   has no effect (in-process and via CLI `--list`).
2. Fake `claude` records argv and environment: `--model`, one-line prompt with
   the relative task path, no permission flags; `ANTHROPIC_BASE_URL`,
   `CLAUDE_CONFIG_DIR`, the five model variables, `AGENT_SYNC_DELEGATED=1`
   correct; inherited `ANTHROPIC_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`,
   `ANTHROPIC_CUSTOM_HEADERS`, `AGENT_SYNC_SESSION` (and `CLAUDECODE`,
   `CLAUDE_CODE_SSE_PORT`, `AGENT_SYNC_DB`, inherited `ANTHROPIC_AUTH_TOKEN`)
   absent; `CLAUDE_CODE_GIT_BASH_PATH` preserved.
3. Key never in argv, stdout/stderr, the recorder file, or any file under the
   project or fake home (byte scan).
4. Missing key, unknown model, outside/missing task, missing `claude`, missing
   `--project` dir and nested delegation all fail before any window opens
   (recorder file never created); key/model/nested tested on both the `--here`
   and the window-launch path.
5. Planted `claude` in the project, in a project subdirectory, in the current
   directory, and via an empty PATH entry is never run; PATH with only a
   planted executable fails.
6. Windows: caller with piped stdin/stdout, `CREATE_NEW_CONSOLE` child, fake
   `claude` reports `isatty == [True, True, True]` on all three streams. The
   test pins the child pid, injects Enter via `AttachConsole` +
   `WriteConsoleInputW` and waits for the window process to exit — the window
   closes automatically. Human output states "Completion has not yet been
   verified."
7. Paths with spaces and non-ASCII (`my project`, `pröject 测试`,
   `täsk 测试.md`, `home dir`, `bin dir`) through the real `.cmd` launcher;
   every character of `"%&|<>^!` rejected via CLI (for `"|<>`, illegal in
   Windows filenames, the check provably fires before the existence check)
   and in unit tests; safe Unicode names accepted.
8. Folder trust: exact folder only (parent trust does not cover the child),
   case/slash-insensitive match, main `.claude.json` byte-identical after
   every case, existing profile entries preserved, already-trusted target not
   rewritten, no temp files left; missing/corrupt main or missing target is a
   note and the launch still succeeds (unit + CLI).
9. Skill install, repeat (byte- and mtime-identical), modified file fails,
   `--force` replaces, uninstall removes only the unmodified file and the
   directories it leaves empty (keeps `settings.local.json` and foreign
   skills), modified uninstall refused, missing uninstall a no-op, outside a
   project exit 3. Shipped data loads from an installed package: the package
   tree is copied into a real venv's site-packages (no PYTHONPATH, no .pth)
   and `--list`, `skill install` and `delegate --here` all work from it.

## Deviations and decisions (however small)

1. **Window child stdio and marker.** The new-console child is launched with
   `stdin/stdout/stderr=DEVNULL` and one extra environment variable
   `AGENT_SYNC_DELEGATE_WINDOW=1`; its argv is exactly the same delegate
   command with `--here`. Reasons: inheriting the caller's pipes would keep
   them open until the window closes, so the caller would NOT return at once
   (a piped caller blocks on pipe EOF); inheriting a caller's terminal would
   point the child at the OLD console. The child attaches `CONIN$`/`CONOUT$`
   of its own new console, and only the marked child pauses for Enter. A
   plain `--here` with piped stdio and no console at all falls back to
   inherited stdio with a note on stderr (claude then sees pipes). The marker
   matches `AGENT_SYNC_*` and is stripped from claude's environment.
2. **Nested-delegation refusal scope.** `AGENT_SYNC_DELEGATED` refuses
   `delegate --task ...` (both paths). `delegate --list` is still allowed in a
   delegated session: it is read-only and opens no window. The spec sentence
   "delegate refuses to run" is read as refusing to launch.
3. **Strict validation choices** (the spec says "validate strictly"): unknown
   fields rejected at both levels; `providers` and `models` must be non-empty;
   model ids restricted to `[A-Za-z0-9][A-Za-z0-9._:/-]*` (they go onto a
   command line, including through `cmd.exe`); `key_env` must be a valid
   environment-variable name; `profile` must be absolute or `~`-based;
   `base_url` must not embed credentials; `schema_version` must be the integer
   1 (bool rejected). The `~/.claude` comparison is on resolved, normcased
   paths, so trailing slashes and absolute spellings are also rejected.
4. **Launch output includes the child pid** (human line and `--json`
   `"pid"`); `--json` also carries `"verified": false`. Added beyond the
   required "completion is not verified" statement; the tests use the pid to
   close the window. `--json` on `delegate` is an addition (the spec does not
   require it); `delegate --here --json` still prints the human banner.
5. **`.cmd`/`.bat` launch** uses `COMSPEC /c call "<claude>" --model M
   "<prompt>"` with standard argument quoting; the character check runs on the
   raw `--task` argument, the resolved absolute path and the relative path,
   before the existence check.
6. **Trust copy** uses `resolve()` where `trust_qwen_folder.py` uses
   `abspath()` (identical for non-symlink paths; the project path is already
   resolved). Rule and file handling otherwise the same: read main
   `~/.claude.json` (`utf-8-sig`), exact-folder normcase match, target must
   already exist, atomic `mkstemp` + `os.replace` in the target directory,
   `indent=2, ensure_ascii=False`. Failure is a printed note, never an error.
7. **Skill "unmodified" comparison** decodes `utf-8-sig` (D12), so a BOM-only
   change counts as unmodified; CRLF conversion or any text change counts as
   modified. Install writes UTF-8 without BOM, LF endings, atomically.
8. **Registry `REG_EXPAND_SZ`** values are expanded with `os.path.expandvars`
   (process-environment approximation of user-environment expansion).
9. **Installed-package test** copies the package into a venv's site-packages
   instead of building a wheel: `hatchling` is not installed and there is no
   network. With `packages = ["src/agent_sync"]`, hatchling's default wheel
   includes every file under the package directory, so `data/` ships; this
   was not verified by an actual wheel build.
10. **Console child errors are invisible**: its stderr is DEVNULL, so a
    failure between window creation and claude launch (e.g. the key removed
    in that instant) prints nothing and the window closes at once. The outer
    preflight checks everything first, so this is a rare race, but it is a
    real limitation of the detach design.

## Limitations

- No end-to-end run with real `claude`, a real provider or a real key
  (prohibited by the task). The `.cmd` path is verified against a fake
  `claude.cmd`; npm's real `claude.cmd` shim is a standard batch file and
  takes the same `call` invocation, but was not exercised.
- POSIX behavior (executable-bit search, printed `--here` command, shell
  fake claude) is implemented and unit-tested where possible, but the
  POSIX-only CLI tests skip on this Windows machine.
- The symlink-escape test skips here (no symlink privilege); containment is
  `resolve()`-based and the ordinary outside-project rejection is tested.
- The Enter pause reads one line from `CONIN$`; closing the window with the
  title-bar X terminates the child normally (console host behavior).
- `find_claude` excludes the project and cwd by resolved, normcased path
  containment; a PATH entry pointing into the project via a junction is
  excluded as well (resolution happens before the check).

## Open questions

- Should `--list` also refuse inside a delegated session (decision 2 above)?
  Current behavior: allowed, because it cannot launch anything.
- Should a future `--json` mode for `delegate --here` emit a machine-readable
  result after claude exits? Not required by the spec; not implemented.
