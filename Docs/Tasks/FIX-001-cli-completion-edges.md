# FIX-001 CLI and completion edge-case fixes

Expected handoff: Docs/Handoffs/FIX-001-cli-completion-edges.md

## Objective

Fix three small, reviewed bugs, each with a regression test:

1. `agent-sync wait --timeout nan` (or `inf`) never times out because
   `elapsed >= timeout` is False for NaN/inf (`src/agent_sync/cli.py` near
   line 1313 passes `args.timeout * 60` to `completion.wait`). Reject non-finite
   and non-positive values with a `UsageError` (the same style as the other
   argument checks in cli.py; the MCP path in `mcp_server.py` `_check_arguments`
   already rejects them). Keep the documented 4-hour cap behaviour.
2. `agent-sync publish FILE --details X` / `--system X` silently ignores the
   flags (cli.py near line 1248: the condition `args.type is not None or
   args.summary is not None or args.files` omits `args.details` and
   `args.system`). When a FILE is given together with `--details` or
   `--system`, raise the same `UsageError` the other flag combinations raise.
3. `_HANDOFF_DECL_RE` in `src/agent_sync/completion.py` captures a single space
   for a line `Expected handoff: ` (trailing space, nothing else), which makes
   `finish` raise "not an existing regular file". An empty declaration must be
   treated as no declaration (return None), not a one-space path.

## Relevant files

- `src/agent_sync/cli.py`, `src/agent_sync/completion.py`
- existing tests for cli and completion under `tests/`

## Architectural constraints

- `Docs/Architecture.md` is authoritative. Python 3.11+, stdlib only; must work
  on Windows and POSIX.

## Allowed modifications

- `src/agent_sync/cli.py`, `src/agent_sync/completion.py`
- one new or existing test file under `tests/` (add tests only; do not edit
  unrelated tests)
- `Docs/Handoffs/FIX-001-cli-completion-edges.md`

## Prohibited modifications

- Every other file, especially `src/agent_sync/delegate.py`, `hub.py`,
  `hub_web.py`, `installer.py` and anything under `src/agent_sync/data/`.
- Do not commit or delegate further.

## Acceptance criteria

1. `wait X --timeout nan`, `inf`, `0` and `-1` each exit nonzero with an
   `error:` line; a normal value still works.
2. `publish ev.json --details x` and `--system x` exit nonzero with an
   `error:` line; `publish ev.json` alone still works.
3. A task file containing `Expected handoff: ` (trailing space only) is treated
   as having no declared handoff.
4. New regression tests cover all three; the full affected test files pass.

## Required tests

- `python -m pytest tests/ -q -k "cli or completion or wait or publish"`

## Stop conditions

- If a fix needs a file outside the allowed list, stop and describe it in the
  handoff.
- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/FIX-001-cli-completion-edges.md`.
