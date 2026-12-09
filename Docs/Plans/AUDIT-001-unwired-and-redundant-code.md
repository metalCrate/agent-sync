# AUDIT-001: Action plan for the independent audit

Status: plan only. Nothing here is implemented. Each finding was checked against the working tree on 2026-12-09, which includes uncommitted TASK-044 (`prompts.py`, D32) and PLAN-004 work. Architecture.md stays authoritative; none of these actions change it except item 8 (already done by TASK-044).

Legend: Effort S (under an hour), M (a few hours), L (a day or more). Risk is the chance of breaking shipped behaviour.

## Summary

| # | Finding | Verdict | Action | Effort | Risk |
|---|---------|---------|--------|--------|------|
| 1 | `knowledge_graph.py` unwired | Confirmed | Wire to CLI (decided by B, 2026-12-09) | M | Low |
| 2 | `metrics.py` / `usage.py` unwired | Partly intentional | Wire `usage` into hub (D31), `metrics` into CLI | M | Low |
| 3 | `session_counts()` unused | Confirmed | Delete (or fold into hub header) | S | Low |
| 4 | `fit_lines()` unused | Confirmed | Delete with its test | S | Low |
| 5 | Codex/agy runners, 9 of 11 routes off | Intentional | Leave; PLAN-004 owns agy, add reason to `glm-review` | S | Low |
| 6 | Context eval: production excludes 0 negative controls | Confirmed, not a defect (ranking-only by design) | Relabel the eval and fix stale docs; leave `context.py` | S | Low |
| 7 | Architecture doc stops at D31 | Stale | Already resolved: D32 now present | none | none |
| 8 | Duplicated helpers | Confirmed, but overstated | Consolidate two, leave the rest | M | Low-Medium |
| 9 | `SKILL.md` copy of `codex_skill.md` | Confirmed, intentional | Leave; add a drift test | S | Low |
| 10 | Lone `Docs/Plans/` directory | Confirmed, cosmetic | Adopt as the convention for plans | S | None |

## 1. `knowledge_graph.py` (500 lines)

Confirmed. No module in `src/` imports it; only `tests/test_knowledge_graph.py` does. TASK-032 deliberately built it as a derived, read-only layer and forbade touching `cli.py`/`context.py`, so wiring was always a follow-up, and no follow-up task exists.

Decision (B, 2026-12-09): wire it to the CLI. Plan for a follow-up task, not yet started:
- Add a read-only `agent-sync graph` subcommand with `impact <file>`, `system <name>` and `supersession <record-id>`, each over the existing `file_impact`, `system_impact` and `supersession_chain`, JSON output by default.
- Allowed files for that task: `cli.py` (subcommand only), new CLI tests, plus a short Architecture note if a D-number is wanted. `knowledge_graph.py` stays unchanged except for fixes the CLI exposes.
- Build the graph on demand from the existing DB; store nothing, per TASK-032. Degrade to a clear message on an empty project.
- `cli.py` has uncommitted edits from other threads, so start after they commit.
Effort: M. Risk: low (additive, read-only).

## 2. `metrics.py` (826) and `usage.py` (361)

Partly intentional. TASK-043 states "the hub display is a later task" and D31 says the hub "may show these totals". `usage.py` therefore has a documented, approved consumer that does not exist yet. Today `hub.py` / `hub_web.py` do not reference usage at all. `metrics.py` is used by `evals/delegation_outcomes/runner.py`, so it is not dead, just not exposed.

Overlap: another thread is fixing the hub token display. This plan must not duplicate it. Action here is to confirm that thread lands the D31 hub display using `usage.session_usage`, and then `usage.py` is wired. Do nothing in this plan for `usage`.

For `metrics.py`: add one read-only `agent-sync metrics` CLI subcommand (or `hub` panel) over `compute_metrics`, after the hub token work merges. If not wanted, keep as eval-only and say so in a module docstring.
Effort: M for the CLI. Risk: low. Depends on: the hub token-display thread.

## 3. `AgentSync.session_counts()` (`core.py:567`)

Confirmed unused in production; `sessions_page()` replaced it for the hub. Only `test_hub_web.py:168` calls it. TASK-011A's handoff lists it as part of the hub backend.

Recommendation: delete the method and trim that test. Alternative: keep it if the hub header wants a cheap totals query without paging. Pick delete unless the token-display thread needs it. `core.py` currently has uncommitted edits from other threads, so do this after they commit.
Effort: S. Risk: low.

## 4. `context.fit_lines()` (`context.py:367`)

Confirmed unused in production; `_take()` is what the builder calls. Referenced only by `test_context.py:551` and a historical handoff (TASK-005), not by Architecture.md.

Recommendation: delete `fit_lines` and `test_fit_lines`. Check `_take` has equivalent tests first so coverage does not drop.
Effort: S. Risk: low.

## 5. Half-wired runners and disabled routes

Intentional, with one real nit. Verified: `RUNNERS = ("claude","codex","agy")`; `delegate.py:1305` and `:1430` fail closed for non-claude runners; 9 of 11 routes are `available: false`. Seven carry an explicit "not yet wired" reason, two (`opus-t3`, `sonnet-t2`) carry a subscription reason.

Confirmed nit: `glm-review` has `available: false` with no `unavailable_reason`. Fix by adding the reason (or enabling it if it should be live) and optionally making the catalog loader require a reason whenever `available` is false.

Overlap: PLAN-004 owns wiring `agy`. Do not touch runner dispatch here. Codex runner wiring has no plan; leave until someone asks for it.
Effort: S for the reason field. Risk: low.

## 6. Context eval gap: 0 vs. 7 negative controls excluded

Confirmed: `evals.run_all` passes, but production `build_snapshot` excludes 0 negative controls while the reference selector excludes 3 or more per case. The eval runner's docstring says scoped-exclusion expectations are "reported against production but not" failed, so this is a known, reported gap rather than a regression. It is also the only item that might be a real behaviour defect: scoped-out records may be leaking into agents' context cards.

Investigation result (read-only, Haiku subagent; not a defect): scope is derived at selection time from a record's `files`/`system` versus cwd and recent edits (`context.py:437-495`), and is used only for ranking (`context.py:591,600`), never filtering. TASK-030 requires ranking (global, then scoped, then recency) and never says exclude; its handoff calls global-first an intentional design. The reference selector runs each case at a 60-500 character budget while production always gets the 9,000-character total, so the reference's "exclusions" are mostly budget cuts. The eval docstring and `evals/README.md` are stale in saying scope selection has not landed.

Recommendation: relabel the eval, do not change `context.py`. Compare ranking, not exclusion: assert each negative control ranks below every relevant record, or run both selectors at the same budget. Fix the stale docstring and README. Effort S (1-2 hours, `runner.py` and README). Risk: low, report-only. If B wants out-of-scope records hidden from agents, that is a separate product decision and task, with `test_context.py` rewrites.

## 7. Architecture doc drift (D32)

Resolved. `Docs/Architecture.md` now contains D32 (agent prompts from the hub) alongside D31, from the TASK-044 work. The audit was run before that edit landed. Nothing to do except make sure the D32 edit is committed with the prompts code.

## 8. Duplicated helpers

Confirmed, but the list overstates the problem.

| Helper | Verdict | Action |
|--------|---------|--------|
| `_atomic_write` (installer, prompts), `_atomic_write_text` (delegate), `_atomic_write_json` (mcp_server) | Real: four temp-file-and-replace implementations, each needing Windows locked-file handling | Consolidate into one `fsutil.atomic_write_text` with the retry-on-`PermissionError` behaviour, and re-point all four |
| `_run_git` (review, scanner) | Real, identical signature | Consolidate into one shared module |
| `_home()` (delegate, prompts) plus inline `expanduser("~")` | Mostly real; tests monkeypatch `HOME`/`USERPROFILE`, so one helper helps | Consolidate into the shared module |
| `_string_list` (knowledge_graph, models) | Different signatures (one takes `field_name`); the graph copy disappears if item 1 is deleted | Leave |

Constraints: AGENTS.md requires stdlib only and Windows safety, so the shared helper must keep the existing semantics exactly. Existing tests on each variant must keep passing unchanged. `delegate.py`, `installer.py`, `hooks.py` and `prompts.py` all have uncommitted edits by other threads, so do this after they commit, as one refactor-only task with no behaviour change. Highest value: atomic write. Do the git helper and home helper in the same pass, or skip them.
Effort: M. Risk: low to medium (Windows file replace is the sharp edge).

## 9. Skill file copies

Confirmed and intentional. `.agents/skills/agent-sync-delegate/SKILL.md` is byte-identical to `data/codex_skill.md` (verified with `cmp`). It is the project's own installed copy produced by `agent-sync install` (see `cli.py` around line 174), and `delegate_skill.md` is the separate Claude variant, so these are not redundant sources.

Recommendation: leave. Add a small test that fails if the committed `.agents` copy differs from the packaged `codex_skill.md`, so drift is caught instead of audited. `.agents/hooks.json` is currently untracked; decide separately whether to commit it.
Effort: S. Risk: none.

## 10. `Docs/Plans/` directory

Confirmed, cosmetic. Plans 001-003 live in `Docs/Tasks/`; PLAN-004 has a task file in `Docs/Tasks/` and its real plan in `Docs/Plans/`. That split is sensible: `Tasks/` holds the assignment, `Plans/` holds the long-form plan.

Recommendation: keep `Docs/Plans/` as the home for long plans (this file lives there), and add one line to `Docs/Tasks/TEMPLATE.md` saying so. Do not move PLAN-001 to 003; history is cheap to leave.
Effort: S. Risk: none.

## Suggested order

1. Now, no conflicts: items 5 (reason field), 9 (drift test), 10 (note).
2. After the hub-token and TASK-044 threads commit: items 3, 4, then 2.
3. Item 1 is decided (wire; do after `cli.py` settles). Item 6 is investigated: fix the eval only (small, no `context.py` change).
4. Last, one refactor-only task: item 8.
