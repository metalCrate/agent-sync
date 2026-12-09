# Session handoff: 2026-12-09 state

Written by the coordinating Claude session at the owner's request. Every delegated agent had finished, so none had to be stopped. TASK-044 was not written or delegated.

## Done

### Reviews and fixes (commit `dc3fef6`)
- Reviewed RESEARCH-001, the TASK-035 to TASK-038 handoffs and Gemini's tiered-route plan.
- TASK-039: `AGENT_SYNC_ROUTE` no longer leaks into the hook tests. TASK-040: the startup setup respects the agy long-wait opt-in and finds the project root. The delegated runs could not edit source, so I applied both fixes myself.
- Cause: unattended runs used `dontAsk`, which allows only `finish` and the handoff write. Every earlier run that edited source was interactive.
- Launches now pass the route ID and the route's effort to Claude. The effort was dropped before, and the route ID was lost when several routes share one model.
- `hooks --uninstall` and `mcp --uninstall` now stick (`setup_opt_out.json`), and the next explicit install clears the opt-out.
- Unattended runs use `--permission-mode auto --permission-prompts none`, so agents edit and test, and their windows still close. `--strict`, MCP `strict` or `AGENT_SYNC_STRICT=1` keeps `dontAsk` for reviews and research. `bypassPermissions` is never used. Architecture D24 and D28 are updated.
- Smoke test: flash-t1 and qwen-t2 each fixed a planted bug in auto mode with no denials, and their windows closed within 4 to 6 seconds.
- `glm-review` is switched off (`available: false`). The owner asked that GLM not be used.

### Delegated, reviewed and committed (commit `606fe0d`)
| Task | Route | Delegation | Result |
| --- | --- | --- | --- |
| TASK-041 hub keeps rows open | flash-t1 | 1cddbc8ba34a | Rows keyed by (project, section, record ID), at most 500 remembered; focus and scroll restored; unchanged data skips the rebuild |
| TASK-042 source label and task_started | qwen-t2 | 838095911727 | `delegate --source` and an MCP `source` argument (one line, at most 80 characters, provider key values refused); one low-priority `task_started` after slot acquisition, never injected by hooks |
| TASK-043 transcript tokens | qwen-t2 | 3b5ce4002b93 | `usage.py` sums usage from local transcripts, deduplicated by message ID, bounded and cached; `compute_metrics(usage_reader=...)` adds an opt-in `usage` section |

- I reviewed each diff against its task card and found nothing wrong.
- I added Architecture D30 (delegation start and source) and D31 (approximate token usage).
- Full suite: 1432 passed, 15 skipped.

## Unfinished

1. TASK-044 (no card yet): the hub shows each delegation's source label, elapsed time since `task_started` and approximate tokens. It touches `hub.py` and `data/web/app.js`, plus tests, and builds on TASK-041 to TASK-043. The hub must call `UsageReader` on demand within D29/D31 bounds, and a session without a transcript shows nothing, not 0.
2. Blocked runs are logged as `task_completed`: a run that could not do its task still reports completion. Consider a `blocked` outcome, or a verification status the hub and `wait` can show.
3. `agent-sync start --model flash-t1` passes the route name to Claude as a model name. It should resolve routes the way `delegate` does.
4. Setup-cache keying: git worktrees of one repository overwrite each other's `setup_cache.json` entries. Key the cache by worktree root.
5. Antigravity is unverified: the hook tool names, and whether an `allow` reply skips Antigravity's own approval prompt. Check them against a real agy install.
6. Independent reviews with a non-GLM route: TASK-035 (route catalog and multi-CLI sync) and TASK-038, whose only review came from GLM.
7. TASK-043 notes: the symlink-escape test skips on Windows (no symlink privilege). An in-place rewrite that keeps the first 256 bytes reads as an append. Subagent tokens count toward the parent session.

## State
- Branch `main`, pushed to origin.
- `.agents/hooks.json` is local runtime config and is intentionally not committed.
