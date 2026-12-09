# TASK-054 handoff — Rewrite README.md

## Result

`README.md` rewritten (363 → 696 lines). It now leads with the two real
differentiators — the epistemic knowledge engine and security-scoped
third-party delegation — adds a "What's included" feature overview, a
Knowledge command section, a short "Sharing work between sessions" section,
and an honest "Supported today vs. planned" section linked to
`Docs/Roadmap.md`. All practical setup/usage sections from the old README
were preserved (installation, key setup, quick start, main session,
delegation + unattended/strict, completion evidence + review, web search,
Codex/MCP, session limit, hub, adding a provider), corrected where the code
has moved on.

## Changed files

- `README.md` — full rewrite (the only product file touched).
- `Docs/Handoffs/TASK-054-rewrite-readme.md` — this handoff.

No source, test, config or other doc files were modified. Nothing committed.
Published as event 135 (`implementation_changed`, file `README.md`).

## Verification performed (no tests required — documentation only)

Every command, flag, tool name, constant and decision cited was checked
against the code before writing:

- `src/agent_sync/cli.py` (parser, lines 230–754): all subcommands and flags
  used in the README — `init`, `hooks install/uninstall --client claude|agy`,
  `delegate --list/--task/--model/--route(--agent)/--effort/--project/--here/
  --unattended/--strict/--interactive/--source`, `start --model/--resume/
  --permission-mode (manual|acceptEdits|plan|auto)/--effort`, `wait ID
  --since --timeout` (default 240 minutes), `finish --handoff/--file/
  --verification-file/--blocked`, `progress --phase (exploring|implementing|
  testing|reporting|blocked)/--project`, `review packet/record --base --head
  --report --outcome (pass|needs_changes|blocked) --summary`, `knowledge
  list/get/search (--all-docs, default limit 10)/put (--expected-revision)/
  accept (--as-user required)/export/import (--as-user required)/promote
  (--apply, --max default 10, --json)`, `index --rebuild/--check`,
  `conflicts`, `publish/sync/acknowledge/detect/status`, `hub --project/
  --all/--watch/--json/--serve/--port/--no-open` + `projects add/list/remove`
  (`--serve` not combinable with `--watch/--json`; `--port` requires
  `--serve`), `skill install --agent claude|codex --force`, `mcp --config/
  --client codex|agy/--long-wait/--install/--uninstall`.
- `src/agent_sync/mcp_server.py`: six tools confirmed — `list_models`,
  `delegate` (destructive + open-world annotations), `wait`, and read-only
  `knowledge_search`, `knowledge_get`, `context` (D35). Long-wait numbers
  from cli help: 3540 s server / 3600 s client (59/60 min) vs 270 s / 300 s.
- `src/agent_sync/delegate.py`: secret scrubbing (`_SECRET_NAME_RE`,
  `_SECRET_PREFIXES` incl. `AWS_`, `GITHUB_`, `OPENAI_`, `QWEN`, …; only the
  route's own `key_env` passes), `find_claude` PATH-only/binary-hijack guard,
  symlink-resolving task/handoff containment, `CMD_UNSAFE = '"%&|<>^!'`
  metacharacter guard, `_HANDOFF_UNSAFE` exact-path pre-approval,
  `--permission-mode auto|dontAsk` + `--permission-prompts none`,
  `FINISH_TOOLS` pre-approving `finish` and `progress`, `extract_task_title`
  (Title: → H1 → stem, ≤80 chars, key-value refusal), `RUNNERS`/`TIERS`,
  `_resolve_route` + `_require_route_available` fail-closed behavior.
- `src/agent_sync/data/providers.json` + live `agent-sync delegate --list`:
  active routes `flash-t1` (`deepseek-v4.1-flash-1017`, T1, default) and
  `qwen-t2` (`qwen4-max`, T2); `glm-review`/`opus-t3`/`sonnet-t2` disabled;
  `agy`/`codex` routes `available: false`; qwencloud limit 3.
- `src/agent_sync/knowledge.py`: D10 user-only acceptance/protected statuses,
  cross-session verification rules (lines 240–275), `anchor_changed` derived
  flag (D37).
- `src/agent_sync/knowledge_index.py` (D34): `index.db` beside `state.db`,
  SHA-256 incremental digests, FTS5/BM25 with accepted-record (2.0) and
  authoritative-doc (1.5) boosts, substring fallback, read-only callers never
  write it; doc scope `AGENTS.md`, `README.md`, `Docs/**/*.md`,
  `.agent-sync/knowledge/*.md`.
- `src/agent_sync/knowledge_promote.py` (D36): dry-run default, create-only
  `--apply` as `proposed` with handoff evidence, idempotent, dedup + similar
  surfacing.
- `src/agent_sync/hooks.py` + `installer.py`: fail-open exit 0, hooks.log
  <1 MB with no prompts/commands/contents, 10,000-char context budget,
  PostToolUse edit tracking, PermissionRequest relay hook, both clients.
- `src/agent_sync/hub_web.py` + `hub.py` + `live.py` + `prompts.py`:
  loopback-only, token-in-fragment + header, Host/Origin allowlist, CSP,
  `mode=ro`, routes `/api/overview|history|transcript|prompts` (+ the single
  POST answer), title/milestone/live_progress web rows, bounded refresh
  (`WEB_LOCK_PROBE_LIMIT = 64`, `*2 = 128` dir entries, `ACTIVITY_LIMIT = 10`,
  `STALE_AFTER_SECONDS = 7200`), transcript tail 256 KiB / ≤40 messages,
  heartbeat-gated fail-open prompt relay, "Needs you" heading in
  `data/web/index.html`.
- `pyproject.toml`: `requires-python >=3.11`, dev extra pytest + pytest-xdist,
  `addopts = "-n auto"`.
- Ran `agent-sync --version` (prints version + imported package dir, as the
  README describes) and `agent-sync delegate --list` (read-only) to confirm
  the listing output and route availability text.
- Referenced docs exist: `Docs/Architecture.md`, `Docs/Roadmap.md`,
  `Docs/Handoffs/HUB-001.md`.

## Acceptance criteria check

1. **PASS** — Opening bullets and "What's included" cover the epistemic
   engine (append-only revisions, D10 user-only acceptance + cross-session
   verification, D37 anchors/`anchor_changed`, D34 FTS5 index, D36 promotion),
   security-scoped delegation (scrubbing, guards, tiers, auto/strict, titles,
   progress/finish/review), Claude + Antigravity hooks, all six MCP tools,
   and the web hub including the D32 "Needs you" relay and deterministic live
   progress (phase, turns, edits, last tool), milestones, tokens, Messages.
2. **PASS** — All setup, editable-install/site-packages warning, key-setup
   (SecureString / `read -rs`), Windows/POSIX and CLI examples verified
   against `cli.py` and `mcp_server.py` as listed above.
3. **PASS** — "Supported today vs. planned" states `claude` routes active,
   `agy`/`codex` headless runners planned (`available: false`, fail closed),
   disabled-by-default routes, deferred Phases 4–5 and graph CLI, and links
   `Docs/Roadmap.md` (also for known bugs).
4. **PASS** — `README.md` read back in full after saving.

## Corrections made to old README claims

- The task objective names the model `deepseek-v4.1-flash`; the shipped model
  ID is `deepseek-v4.1-flash-1017` (`data/providers.json`, confirmed via
  `delegate --list`). The README uses the real ID and route IDs.
- Old claim "A main session may delegate to any model, including your normal
  Claude (opus or sonnet)" is now qualified: those routes ship
  `available: false` and fail closed until enabled in
  `~/.agent-sync/providers.json` (`_require_route_available`).
- Secret scrubbing is described as pattern-based with the known
  `SSH_AUTH_SOCK` gap pointed at `Docs/Roadmap.md` (known bugs), instead of
  implying complete scrubbing.
- D32 relay described as typically for `--interactive` delegated runs, since
  unattended runs never prompt (hook is installed for all delegated
  sessions; `prompts.py` gates on `AGENT_SYNC_DELEGATION` + fresh heartbeat).

## Tests

None required (documentation only). No test suite was run; no code changed.

## Limitations / unresolved issues

- None blocking. The README intentionally does not document every flag of
  every command (the `agent-sync guide` remains the full agent reference);
  it covers everything the task objective lists plus the preserved practical
  sections.
- The `SSH_AUTH_SOCK`/`GPG_AGENT_INFO` scrub gap and the single-record
  `get_knowledge` scaling issue remain open product bugs (Roadmap, planned);
  this task only documents them honestly, it does not fix them.
