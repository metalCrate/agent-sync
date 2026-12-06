# TASK-002 — File scanner (M2a) handoff

Model: deepseek-v4-pro-0813

## Status

Done. `scanner.py` implements the full TASK-002 specification and all
required tests pass on Windows (the authoring platform). No scope was
exceeded.

## Files changed

- `src/agent_sync/scanner.py` — new. Pure, standalone scan + diff module.
  No imports from other `agent_sync` modules, no database, no events, no CLI,
  no runtime dependencies; it never writes to the scanned project.
- `tests/test_scanner.py` — new. 29 tests + 1 skipped (symlinks, which need
  extra privileges on Windows). Fixtures are kept inside this file; I did not
  touch `tests/conftest.py` (owned by the M1 agent).
- `Docs/Handoffs/TASK-002.md` — this file.

No other files were modified.

## Test command and real output

```
python -m pytest tests/test_scanner.py -q
```

Output summary:

```
29 passed, 1 skipped in 1.71s
```

The skip is `test_symlinks_not_recorded` (symlink creation is privileged on
Windows). The git-mode tests create real repositories with per-repo
`user.name`/`user.email`, including a real linked worktree.

## Timings (5,000 small files, walk mode)

Standalone benchmark, no timing assertions in the test suite, on the Windows
authoring machine:

```
first scan                  : 14.090 s
second scan (hash reuse)    :  0.198 s
files scanned               : 5000
```

The second scan reuses all 5,000 digests (unchanged size + mtime) and never
opens a file for reading, ~71x faster. The first-scan figure includes a cold
filesystem read of all 5,000 files; this amount of variance is expected on a
single measurement.

## Deviations from the task text

- None of substance. Two implementation notes rather than deviations:
  1. `git ls-files -z -s --cached --others --exclude-standard` emits tracked
     entries as `<mode> SP <oid> SP <stage> TAB <path>` but untracked
     (`--others`) entries as a bare `<path>` with no TAB. The parser handles
     both; gitlink/submodule entries (mode `160000`) are dropped.
  2. Walk mode additionally skips `__pycache__` directories and `*.pyc`/`*.pyo`
     files. These are Python bytecode artifacts, not project content, and would
     otherwise pollute snapshots taken inside the tool's own source tree.

## Limitations

- The 30 s git timeout is wired through `subprocess.run(timeout=...)` but is
  not covered by a deterministic test (a real 30 s timeout test would be slow
  and flaky). Git failures — including a corrupt repository — are covered and
  raise `ScanError`; no fallback to walk mode occurs.
- Symlink/junction "never recorded" is exercised only as a guarded assertion on
  platforms that can create symlinks; on Windows the test skips (privilege
  requirement). `os.walk(followlinks=False)` and `stat.S_ISREG` checks provide
  the behavioral guarantee.
- The hash-reuse heuristic trusts `st_mtime_ns` resolution. On filesystems or
  OSes that coarsen mtime more than the 2 s guard, a same-size edit that also
  restores mtime could be missed; this is inherent to the spec's stat-based
  shortcut. The required "recent same-size edit with restored mtime" case is
  tested and detected.

## Open questions

- `Snapshot.files` is intentionally not sorted into a canonical order; the
  order follows `git ls-files` (git mode) or `os.walk` (walk mode). `ChangeSet`
  tuples are sorted as specified. If downstream consumers want deterministic
  dict ordering, that can be added later without breaking `to_dict`/`from_dict`.
- The 2 s rehash guard is a fixed constant in the spec. If a project works on a
  filesystem with coarse timestamps, the guard may need to become configurable.