# TASK-002: File scanner (M2a)

Model: deepseek-v4-pro-0813

## Objective
Implement a pure, standalone module that snapshots a project's files and compares two snapshots. It will later detect edits made outside agent sessions.

## Relevant files
`CLAUDE.md`, `Docs/Architecture.md` (D11 is binding). Proposal section 7 for background.

## Allowed modifications
Create: `src/agent_sync/scanner.py`, `tests/test_scanner.py`, `Docs/Handoffs/TASK-002.md`.

## Prohibited modifications
- Everything else, including `tests/conftest.py`: another agent is writing the core right now. Keep fixtures inside your test file.
- No imports from other `agent_sync` modules, no database, no events, no CLI, no guessing who made a change.
- The scanner never writes to the scanned project. No runtime dependencies. No commits in this project (temporary test repositories are fine).

## Specification
```python
class ScanError(Exception): ...
class IncompatibleSnapshots(ScanError): ...

@dataclass(frozen=True)
class ScanConfig:
    exclude: tuple[str, ...] = DEFAULT_EXCLUDE
    max_hash_bytes: int = 50_000_000

@dataclass(frozen=True)
class FileState:
    digest: str      # "sha256:<hex>", or "stat:<size>:<mtime_ns>" above max_hash_bytes
    size: int
    mtime_ns: int

@dataclass(frozen=True)
class Snapshot:
    mode: str                    # "git" or "walk"
    config_key: str              # hash of the effective excludes and max_hash_bytes
    scanned_at_ns: int           # taken before the first file is read
    head: str | None             # commit; None without git or before the first commit
    branch: str | None           # None when detached or without git
    files: dict[str, FileState]  # project-relative path with "/"
    unreadable: tuple[str, ...]  # sorted
    def to_dict(self) -> dict: ...
    @classmethod
    def from_dict(cls, data: dict) -> "Snapshot": ...

@dataclass(frozen=True)
class ChangeSet:                 # sorted tuples of paths
    added: tuple[str, ...]
    modified: tuple[str, ...]
    deleted: tuple[str, ...]

def scan(root: Path, config: ScanConfig = ScanConfig(), previous: Snapshot | None = None) -> Snapshot: ...
def diff(old: Snapshot, new: Snapshot) -> ChangeSet: ...
```

**Mode.** Git mode if `root` or a parent contains `.git` and git is installed; otherwise walk mode. In git mode any git failure or timeout (30 s) raises `ScanError`. Never fall back to walking, because that would report thousands of false changes.

**Git mode.** Run `git ls-files -z --cached --others --exclude-standard` in `root`, so a root inside a larger repository covers only itself. Decode paths with `os.fsdecode`. Skip listed files that no longer exist, submodules and nested repositories. Use `GIT_OPTIONAL_LOCKS=0`, so scanning never blocks the user's git.

**Excludes**, applied in both modes, case-insensitively, in exactly three forms: `/a/b/` is a directory anchored at the root; `name/` is a directory at any depth; a pattern without `/` is an `fnmatch` on the file name. Reject any other form with `ValueError`. Walk mode prunes excluded directories without entering them.
- `DEFAULT_EXCLUDE`: `/.agent-sync/runtime/`, `.git/`, `node_modules/`, `__pycache__/`, `.venv/`, `obj/`, `.vs/`
- If `ProjectSettings/ProjectVersion.txt` exists in the root (Unity), also add `/Library/`, `/Temp/`, `/Logs/`, `/UserSettings/`. They are anchored because `Assets/Scripts/Logs/` is real source.

**Reusing hashes.** With a `previous` snapshot of the same `config_key`, skip reading a file whose size and `mtime_ns` are unchanged, unless its `mtime_ns` is later than `previous.scanned_at_ns` minus 2 seconds. Such a file may have changed again within the timestamp resolution, so hash it.

**Unreadable files.** Unity and antivirus tools lock files. On an `OSError` while reading, list the path in `unreadable` and carry over its previous state if there is one. A file that vanishes during the scan is simply absent. `diff` ignores paths that are unreadable in either snapshot.

**Symlinks and junctions** are neither followed nor recorded.

**Diff.** Compare digests only; a changed mtime with the same content is not a change. Raise `IncompatibleSnapshots` if `mode` or `config_key` differ.

Read files in chunks, not whole.

## Acceptance criteria and required tests
Use `tmp_path` and real git repositories (set user name and email per repository). Cover at least:
1. Added, modified, deleted and touched-only files in both modes; ignored and untracked files in git mode.
2. Repository without commits, detached HEAD, root in a subdirectory of a repository, linked worktree.
3. Paths with spaces and non-ASCII characters.
4. All three exclude forms, invalid patterns, pruning, and Unity detection: `Library/` excluded, `Assets/Scripts/Logs/` included.
5. Hash reuse really skips reading, and a recent same-size edit with a restored mtime is still detected.
6. Unreadable files with and without previous state (monkeypatching the open call is fine), never reported as deleted.
7. The large-file digest, a JSON round trip of `to_dict`, and incompatible snapshots.
8. A corrupt repository raises `ScanError`.

Also time a first and a second scan of 5,000 small files, and report both in the handoff. Do not put timing assertions in the tests.

`python -m pytest tests/test_scanner.py` passes.

## Handoff
`Docs/Handoffs/TASK-002.md`: files changed, exact test command and its real output summary, timings, deviations, limitations, open questions. Report failures as failures.
