# TASK-040 Handoff — BLOCKED by session permissions (no changes applied)

## Status: BLOCKED — implementation and tests could not be written or run

This session runs unattended in `dontAsk` mode with `--permission-prompts none`.
The only pre-approved tools are `Bash(agent-sync finish *)` and
`Edit/Write(Docs/Handoffs/TASK-040-auto-setup-longwait-and-root.md)` (the
declared handoff). Every action the task actually requires was denied:

| Attempted action | Result |
| --- | --- |
| `Edit src/agent_sync/installer.py` (the M1 fix) | DENIED |
| `python -m pytest tests/test_installer.py tests/test_cli.py tests/test_mcp.py` (the required command, verbatim) | DENIED |
| `python -m pytest tests/test_installer.py -q` | DENIED |
| `python -m pytest` (full suite) | DENIED |
| `pytest tests/test_installer.py -q` | DENIED |
| `python -c "..."` (env inspection) | DENIED |
| `Read`/`Glob` of the user profile settings (to inspect the allowlist) | DENIED |

Allowed and used: `Read`/`Glob`/`Grep` inside the project, `python --version`,
`git status --porcelain`, and this handoff write. Per the task's stop
condition ("if a permission is denied ... stop and report what is blocked via
agent-sync finish; do not wait for approval"), no source, test or config file
was modified, nothing was committed, and no further delegation was attempted.

**No acceptance criterion is met and no test was executed.** The analysis
below is complete and the fix is ready to apply; it is recorded here so the
work is not lost. It has NOT been applied and NOT been run — treat every code
block as a proposal verified by reading only.

## Analysis (read-only, completed)

Both findings from `Docs/Handoffs/TASK-038-review-auto-setup.md` were
confirmed against the current source:

- **M1** — `src/agent_sync/installer.py:480` calls `install()` (bound to
  `mcp_server.install_agy_config`) with no `long_wait`, so the default
  `False` replaces the whole `agent-sync` entry
  (`src/agent_sync/mcp_server.py:351`) and drops an
  `"env": {"AGENT_SYNC_MCP_MAX_WAIT": "3540"}` the user opted into. The miss
  is common: `mcp --install --long-wait` itself changes `mcp_config.json`'s
  mtime, and any later edit to a tracked file does the same.
- **M3** — `src/agent_sync/cli.py:1077` (non-`--list` `delegate`) and
  `cli.py:1083` (`start`) call `_startup_setup(delegate.resolve_project(...))`.
  `resolve_project` (`src/agent_sync/delegate.py:746-758`) falls back to cwd,
  so hooks and the setup cache are written into non-project folders even when
  the command then fails. `hub` (`cli.py:937-942`) already guards with
  `find_root()`.

Relevant facts verified by reading:

- `paths.find_root(start=None)` walks up from `start` (default cwd) to the
  first `.agent-sync/config.json`, stopping at a `.git` boundary; raises
  `NotInitializedError`. It accepts a starting directory, so the resolved
  `--project` directory can be passed directly.
- `cli.py` already imports `find_root` (line 22) and `NotInitializedError`
  (line 17); no new import is needed for M3.
- `mcp_server` exposes `WAIT_LIMIT_ENV = "AGENT_SYNC_MCP_MAX_WAIT"` (line 37),
  `LONG_MAX_WAIT = 3540` (line 42), `agy_mcp_config_path()` (289),
  `_read_agy_config()` (294) and `install_agy_config(*, long_wait=False)`
  (341). `_read_agy_config` returns `{}` for a missing/0-byte/whitespace file
  and raises `DelegationError` for malformed JSON or a non-object
  `mcpServers`; it does not catch `OSError` (a locked/unreadable file
  propagates). `mcp_server.py` is prohibited and was only read.
- The cache-hit path (`ensure_startup_setup` -> `_setup_cache_hit`) never
  imports `mcp_server`; the gemini branch of `_run_startup_setup` already
  lazily imports it on a miss. The M1 fix lives entirely inside that branch,
  so the hit path stays import-free and unchanged (satisfies the task's stop
  condition on the hit path).

## Ready-to-apply fix (PROPOSAL — not applied, not tested)

### M1 — `src/agent_sync/installer.py`

Add a helper immediately before `_run_startup_setup` (after `_setup_warn`):

```python
def _agy_long_wait_opted_in(mcp_server) -> bool:
    """True when the installed ``agent-sync`` entry already carries the
    wait-cap env (the user's ``mcp --install --long-wait`` opt-in).

    TASK-040 M1: startup preserves that opt-in instead of silently reverting
    it; only an explicit ``mcp --install`` without ``--long-wait`` removes the
    cap. Reads through the same helpers ``install_agy_config`` uses, so a
    malformed or unreadable config raises here into the caller's existing
    warning path rather than being mistaken for "no opt-in".
    """
    config = mcp_server._read_agy_config(mcp_server.agy_mcp_config_path())
    servers = config.get("mcpServers")
    entry = servers.get("agent-sync") if isinstance(servers, dict) else None
    env = entry.get("env") if isinstance(entry, dict) else None
    return isinstance(env, dict) and mcp_server.WAIT_LIMIT_ENV in env
```

Then in `_run_startup_setup`, inside the existing `try:` of the `~/.gemini`
branch, change the single line

```python
                path, changed = install()
```

to

```python
                path, changed = install(long_wait=_agy_long_wait_opted_in(mcp_server))
```

Why this satisfies criterion 1:

- The helper runs only on a miss, inside the gemini branch where
  `mcp_server` is already imported; the hit path is untouched.
- An existing entry with `AGENT_SYNC_MCP_MAX_WAIT` in `env` (any value) ->
  `long_wait=True`; otherwise `False`. Defensive `isinstance` checks handle
  a non-dict entry/env (install replaces the entry as before).
- A malformed/unreadable config raises in `_read_agy_config` *inside the
  existing `try/except Exception`*, producing the same
  `"Antigravity MCP config: ..."` stderr warning, `ok=False`, no cache write
  — the existing warning path, unchanged. The current test
  `test_malformed_gemini_config_warns_and_is_untouched` still applies.
- Explicit `agent-sync mcp --install` (no `--long-wait`) is dispatched in
  `cli.py:1126` with `long_wait=args.long_wait` and is NOT touched, so it
  still removes the cap.

### M3 — `src/agent_sync/cli.py`

Add a helper directly after `_startup_setup` (line ~660):

```python
def _startup_setup_if_project(root: Path) -> None:
    """TASK-040 M3: run startup setup only when *root* lies inside an
    AgentSync project (the same find_root() check hub uses). A plain folder
    gets no hooks and no setup cache, even when the command then fails."""
    try:
        project_root = find_root(root)
    except NotInitializedError:
        return
    _startup_setup(project_root)
```

Change the two call sites:

- `delegate` (line ~1077):
  `_startup_setup(delegate.resolve_project(args.project))` ->
  `_startup_setup_if_project(delegate.resolve_project(args.project))`
- `start` (line ~1083): same replacement.

Why this satisfies criterion 2:

- `find_root(resolved)` returns the project root when the resolved directory
  is (or is inside) an AgentSync project, and raises `NotInitializedError`
  in a plain folder -> setup is skipped, so no `.claude/settings.local.json`,
  `.agents/hooks.json` or `setup_cache.json` is created there.
- Passing the *resolved* directory (not bare cwd) preserves `--project`
  semantics: `delegate --project <other project>` still sets up that
  project, and a resolved subdirectory maps up to the real root. This is
  the "for the resolved directory" wording of the criterion.
- `resolve_project` still runs first, so a nonexistent `--project` raises
  `DelegationError` exactly as before (behavior unchanged).
- The existing in-process test `test_delegate_and_start_wiring` (chdir into
  an initialized `proj`) still records `[proj.resolve()]`, because
  `find_root(proj)` returns `proj`.

Optional doc touch (same allowed file): `GUIDE_TEXT` lines ~109-114 currently
imply `start`/`delegate` always set up. Reword to make clear they only do so
inside an AgentSync project, and note that startup preserves an existing
`--long-wait` opt-in. Keep every line that begins `agent-sync ` a valid
command (the guide parse test depends on it).

### New tests — `tests/test_installer.py` (criterion 3)

In `TestStartupSetup` (uses the existing `setup_proj`/`fake_home` fixtures,
which monkeypatch `check_importable` True and enable auto-setup):

```python
    def test_long_wait_survives_startup_miss(self, setup_proj, fake_home):
        from agent_sync import mcp_server

        (fake_home / ".gemini").mkdir()
        mcp_server.install_agy_config(long_wait=True)
        assert installer.ensure_startup_setup(setup_proj)["status"] == "setup"
        # Any tracked-file edit forces the next startup to miss (M1's trigger).
        path = installer.settings_path(setup_proj)
        os.utime(path, ns=(1_000_000_000, 1_000_000_000))
        result = installer.ensure_startup_setup(setup_proj)
        assert result["status"] == "setup"
        config = fake_home / ".gemini" / "config" / "mcp_config.json"
        entry = json.loads(config.read_text(encoding="utf-8"))["mcpServers"]["agent-sync"]
        assert entry["env"] == {
            mcp_server.WAIT_LIMIT_ENV: str(mcp_server.LONG_MAX_WAIT)
        }
        # The preserved opt-in is cached: the next startup is a hit.
        assert installer.ensure_startup_setup(setup_proj)["status"] == "cache_hit"

    def test_startup_without_opt_in_stays_capless(self, setup_proj, fake_home):
        from agent_sync import mcp_server

        (fake_home / ".gemini").mkdir()
        mcp_server.install_agy_config()  # no env
        installer.ensure_startup_setup(setup_proj)
        os.utime(installer.settings_path(setup_proj), ns=(1_000_000_000, 1_000_000_000))
        assert installer.ensure_startup_setup(setup_proj)["status"] == "setup"
        config = fake_home / ".gemini" / "config" / "mcp_config.json"
        entry = json.loads(config.read_text(encoding="utf-8"))["mcpServers"]["agent-sync"]
        assert "env" not in entry

    def test_wait_cap_detection_shapes(self, setup_proj, fake_home):
        from agent_sync import mcp_server

        config = fake_home / ".gemini" / "config" / "mcp_config.json"
        config.parent.mkdir(parents=True)
        env = mcp_server.WAIT_LIMIT_ENV
        cases = [
            ({}, False),
            ({"mcpServers": {}}, False),
            ({"mcpServers": {"agent-sync": {"command": "x"}}}, False),
            ({"mcpServers": {"agent-sync": {"env": {}}}}, False),
            ({"mcpServers": {"agent-sync": {"env": {"OTHER": "1"}}}}, False),
            ({"mcpServers": {"agent-sync": {"env": {env: "3540"}}}}, True),
            ({"mcpServers": {"agent-sync": {"env": {env: "1800"}}}}, True),
            ({"mcpServers": {"agent-sync": "not-a-dict"}}, False),
            ({"mcpServers": {"agent-sync": {"env": "not-a-dict"}}}, False),
        ]
        for doc, expected in cases:
            config.write_text(json.dumps(doc), encoding="utf-8")
            assert installer._agy_long_wait_opted_in(mcp_server) is expected
```

In `TestMcpInstallCli` (pins the unchanged explicit-install behavior, second
half of criterion 1):

```python
    def test_explicit_install_without_long_wait_removes_the_cap(self, mcp_cli, mcp_home):
        assert mcp_cli("--install", "--long-wait").returncode == 0
        path = self.config_path(mcp_home)
        assert "env" in json.loads(path.read_text(encoding="utf-8"))["mcpServers"]["agent-sync"]
        assert mcp_cli("--install").returncode == 0
        assert "env" not in json.loads(path.read_text(encoding="utf-8"))["mcpServers"]["agent-sync"]
```

In `TestStartupCliWiring` — M3, both in-process and real subprocess:

```python
    def test_delegate_and_start_skip_setup_in_plain_folder(self, tmp_path, monkeypatch):
        from agent_sync import delegate, main_session

        calls = []
        monkeypatch.setattr(
            installer, "ensure_startup_setup",
            lambda root: calls.append(Path(root)) or {"status": "disabled"},
        )
        monkeypatch.setattr(delegate, "run", lambda args: 0)
        monkeypatch.setattr(main_session, "start", lambda *a, **k: 0)
        bare = tmp_path / "bare"
        bare.mkdir()
        monkeypatch.chdir(bare)
        assert cli_module.main(["delegate", "--task", "X.md"]) == 0
        assert cli_module.main(["start"]) == 0
        assert calls == []  # no project -> no setup call at all

    def test_delegate_project_flag_targets_that_project(self, proj, tmp_path, monkeypatch):
        from agent_sync import delegate

        calls = []
        monkeypatch.setattr(
            installer, "ensure_startup_setup",
            lambda root: calls.append(Path(root)) or {"status": "disabled"},
        )
        monkeypatch.setattr(delegate, "run", lambda args: 0)
        bare = tmp_path / "bare"
        bare.mkdir()
        monkeypatch.chdir(bare)
        assert cli_module.main(
            ["delegate", "--task", "X.md", "--project", str(proj)]
        ) == 0
        assert calls == [proj.resolve()]

    def test_start_and_delegate_leave_no_files_in_plain_folder(
        self, tmp_path, venv_cli, auto_env
    ):
        bare = tmp_path / "bare"
        (bare / ".git").mkdir(parents=True)  # bound the find_root walk
        for argv in (
            ["start", "--model", "no-such-model-xyz"],
            ["delegate", "--task", "missing-task-file.md"],
        ):
            proc = venv_cli(argv, bare, env=auto_env)
            assert proc.returncode != 0
            assert not (bare / ".claude" / "settings.local.json").exists()
            assert not (bare / ".agents" / "hooks.json").exists()
            assert not (bare / ".agent-sync" / "runtime" / "setup_cache.json").exists()
```

Note on the subprocess test: `start --model no-such-model-xyz` fails in
`main_session.start` at `delegate._provider_of` (unknown model) and
`delegate --task missing-task-file.md` fails in `prepare`/`resolve_task`;
both exit nonzero before any launch, matching TASK-038's reproduction. If
the ambient environment sets `AGENT_SYNC_DELEGATED`, `_refuse_nested` fails
them even earlier — still nonzero, still no files. The `auto_env` fixture
(fake home + `AGENT_SYNC_AUTO_SETUP=1`) keeps the real `~/.gemini` untouched.

## Acceptance criteria — actual status

1. **M1 long-wait preserved on a startup miss** — NOT MET. The
   `installer.py` edit was denied; no change applied.
2. **M3 setup only inside a project for start/delegate** — NOT MET. The
   `cli.py` edit was denied (not attempted after the installer denial
   confirmed the pattern); no change applied.
3. **New tests** — NOT MET. `tests/test_installer.py` is not writable in this
   session; the test code above is a proposal only.
4. **All existing tests in the required files still pass** — NOT VERIFIED.
   pytest could not be run (every invocation denied). No baseline was
   captured.

## Required tests — actual results

`python -m pytest tests/test_installer.py tests/test_cli.py tests/test_mcp.py`
was **not run**: denied by the session's `dontAsk` permission mode. No test
result (pass or fail) can be reported. `python --version` succeeded
(Python 3.13.2); `git status --porcelain` confirmed the working tree was left
exactly as found (the pre-existing dirty files from earlier tasks are
untouched; this handoff is the only new file).

## Limitations and unresolved issues

- The fix above is verified by reading only. It has not been executed, so
  subtle issues (e.g. the exact warning text on a malformed config, the
  `find_root` walk in a real subprocess, cache-hit timing) remain unconfirmed.
- The block is environmental, not a defect in the task or the code: this
  delegated session was launched without pre-approval for Edit/Write on the
  three allowed source/test files or for Bash pytest. Earlier tasks
  (TASK-037/038) ran tests, so their sessions had broader permissions.
- M2 and M4 from TASK-038 are out of scope here and were not addressed.

## Recommended next step for the delegating agent

Re-delegate TASK-040 with `--allowedTools` (or user-profile rules) that
pre-approve `Edit`/`Write` on `src/agent_sync/installer.py`,
`src/agent_sync/cli.py`, `tests/test_installer.py` and
`Bash(python -m pytest *)`, then apply the proposal above and run the
required tests. Alternatively apply the three-file change directly and run
`python -m pytest tests/test_installer.py tests/test_cli.py tests/test_mcp.py`.

## Applied and verified (2026-12-08, main session)

The user chose to have the proposal applied directly. M1, M3 and the seven
proposed tests are in, in the three allowed files. Two differences from the
proposal: the two in-process plain-folder tests also create `.git`, to bound
the `find_root` walk, and the optional guide text was updated.

- `tests/test_hooks.py tests/test_installer.py tests/test_cli.py
  tests/test_mcp.py`: 329 passed, 3 skipped.
- Full suite with `AGENT_SYNC_ROUTE` unset, TASK-039 and TASK-040 applied:
  1343 passed, 14 skipped.

TASK-038's M4 (uninstall undone by startup) was fixed afterwards in a separate
change; see `setup_opt_out.json` in `Docs/Architecture.md` D28.
