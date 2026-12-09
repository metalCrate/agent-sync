# REVIEW-FIX-001 Adversarial review of the review-finding fixes

Expected handoff: Docs/Handoffs/REVIEW-FIX-001-adversarial.md

## Objective

Be adversarial. Try to break, bypass or find regressions in these uncommitted
fixes (see `git diff` for the listed files only; ignore unrelated changes in
the same files, e.g. the PermissionRequest/prompts work, `hooks.py`,
`hub_web.py`, `prompts.*`):

1. `src/agent_sync/delegate.py`: `build_claude_env` now strips credential-looking
   environment variables (`_is_secret_name`, `_SECRET_NAME_RE`, `_SECRET_PREFIXES`)
   for non-native providers, keeping only the route's own `key_env`. Look for
   secret names that still leak (e.g. unusual spellings, lowercase, Windows
   case-insensitivity), harmless needed variables that are wrongly stripped
   (e.g. `AUTHORITY`, `SSH_*`, `GOOGLE_*`, `PATH`, proxy variables), and the
   `main_session.py` caller.
2. `src/agent_sync/hub.py` `_backfill_reports` plus `_web_entry` "database" key,
   and `src/agent_sync/data/web/app.js` skip-link handler: correctness, error
   handling, per-poll cost with many delegations, stale data, review lookup.
3. `src/agent_sync/cli.py` (`wait --timeout` validation, `publish --details/--system`
   with FILE), `src/agent_sync/completion.py` `_HANDOFF_DECL_RE`.
4. `src/agent_sync/installer.py` install/uninstall opt-out ordering and
   `_remove_ours`: failure paths, rollback correctness, Windows locked files.
5. The new tests: do they actually fail without the fix?

Report each finding as: file:line, concrete failing input or scenario,
severity, and whether you reproduced it. Reproduce with read-only commands
where possible; drop anything you cannot substantiate.

## Relevant files

- the files listed above, `tests/test_delegate.py`, `tests/test_hub_web.py`,
  `tests/test_installer.py`, `tests/test_fix001_cli_completion_edges.py`

## Architectural constraints

- `Docs/Architecture.md` is authoritative.

## Allowed modifications

- `Docs/Handoffs/REVIEW-FIX-001-adversarial.md` only (read-only review).

## Prohibited modifications

- Every other file. Do not fix anything, do not commit or delegate further.

## Acceptance criteria

1. The handoff lists substantiated findings ordered by severity, or states
   that none were found per numbered area above.

## Required tests

- None required; you may run `python -m pytest` on the named test files.

## Stop conditions

- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/REVIEW-FIX-001-adversarial.md`.
