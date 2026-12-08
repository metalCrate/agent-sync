All inputs are read and verified. The working tree already contains the TASK-015 wait policy, TASK-016/018 console close, TASK-017 provider queue, and TASK-020/022 unattended work (15 modified files, +2384/−215, plus `tests/test_provider_queue.py`); notably, **the TASK-023 handoff file was never written** — its verdict survives only inside TASK-026's objective, a live instance of the unattended handoff-denial problem. The plan follows.

---

# AgentSync — Next Steps Plan (TASK-026)

**Baseline:** `5adca7b` + uncommitted tree; `python -m pytest -q` → **1117 passed, 13 skipped**; TASK-023 audit: no Critical/High, 7 Low (L1–L7). All recommendations below preserve Architecture.md: stdlib-only runtime, no network/LLM calls, Windows + POSIX, SQLite WAL/append-only, D24–D29.

**Strategic thesis (from TASK-024/025):** the highest-value work is closing the delegation report contract and improving deterministic context selection over AgentSync's own small store — not adding a second code-understanding stack, embeddings, or learned routing.

## Phase 0 — Commit & Hardening Cleanup (do first; integrator-owned)

**P0.1 Land the uncommitted working tree.**
- Files: all 15 modified + `tests/test_provider_queue.py` + `Docs/Tasks|Handoffs` additions.
- Action: re-run full suite + web-hub browser smoke (fragment token, 401/200, refresh); commit in logical groups: ① hub hardening (`hub.py`, `hub_web.py`, `app.js`, `test_hub_web.py`), ② MCP wait policy (`mcp_server.py`, `codex_skill.md`, `test_mcp.py`), ③ slots/queue/lifecycle (`locks.py`, `cli.py`, `test_provider_queue.py`), ④ unattended delegation (`delegate.py`, `completion.py`, `test_delegate.py`, `test_completion.py`), ⑤ docs/handoffs. Decide whether LIVE-QWEN live-run artifacts are committed as evidence or pruned.
- Acceptance: clean `git status` except deliberate exclusions; suite green on merged tree; no behavior change beyond the reviewed diffs.
- Deps: none. Effort: S.

**P0.2 Fix audit Lows L1–L7 (one small task, or fold into P0.1 groups).**
- L1 `hub_web.py` `server_close`: iterate a snapshot (`list(...)`) or hold the registry lock — test concurrent close/serve.
- L2 `app.js`: add `hashchange` listener so a pasted `#t=` token works without reload — browser/DOM test.
- L3 `mcp_server.py`: correct docstring overclaim to match actual behavior.
- L4 `codex_skill.md` + `delegate_skill.md`: replace "Do not launch unattended" with the D24 opt-in wording — **do this once, jointly with P1.1** (TASK-024 F7); content test asserts no stale prohibition in either copy and copies stay in sync.
- L5 `Docs/Architecture.md`: document D26 queue/admission behavior and D29 per-run token + bounded refresh policy; add missing modules to the table (`hub.py`, `hub_web.py`, `delegate.py`, `completion.py`, `main_session.py`, `review.py`, `mcp_server.py`). Integrator-owned.
- L6 `hub.py` >256 eviction branch: add a regression test exercising eviction past the cap; fix if the test exposes a defect.
- L7 `completion.py` `report_event` full-history scan: bound the lookup (indexed/latest-per-delegation query); test with a large synthetic history.
- Acceptance: each Low has a test or a documented rationale; full suite green. Effort: S–M. Deps: P0.1 (or same window).

**P0.3 Install/version hygiene (observed live-run failure).**
- Problem: stale `site-packages` install shadowed the source tree; `python -m agent_sync` without `PYTHONPATH=src` ran an older version.
- Action: README setup section recommends `pip install -e .` (or explicit `PYTHONPATH`); add a cheap drift guard — e.g. `agent-sync --version`/`guide` prints package version + install path, and a test asserting the editable install resolves to `src/`.
- Acceptance: documented one-line install path; a stale-install scenario is detectable from CLI output. Effort: S. Deps: none.

**P0.4 Unattended handoff-write denial (observed live-run failure; blocks the report loop).**
- Problem: `--unattended` (`dontAsk`) denies file writes, so `Expected handoff:` validation blocks `agent-sync finish` for any task declaring a handoff. TASK-023's handoff is missing for exactly this reason; TASK-024/025 had to forbid handoffs entirely.
- Action (pick one, architecture-owner decision): (a) in unattended launch, pre-approve Write/Edit **only for the exact declared handoff path** (parse `Expected handoff:` at launch; scoped permission rule, same pattern as the pre-approved `finish`); or (b) make the handoff optional in unattended mode and let `finish --handoff` degrade to a `validation_error`-style note instead of blocking. Recommendation: (a) — it preserves D25's durable-artifact contract; (b) is the fallback.
- Files: `delegate.py` (permission rules), `completion.py` (validation), `tests/test_delegate.py`, `tests/test_completion.py`.
- Acceptance: an unattended task with a declared handoff can write exactly that file, cannot write other paths, and `finish` links `handoff:<path>`; a task without a handoff still finishes (legacy path unchanged).
- Recover TASK-023's audit record: write `Docs/Handoffs/TASK-023-audit-uncommitted-changes.md` from the audit's final report (integrator).
- Effort: M. Deps: P0.1; pairs with P1.1.

## Phase 1 — Delegation & Prompting Contract Fixes (TASK-024 F1–F7)

**P1.1 Task schema, template, and linter (F1, F7 — highest-value process change).**
- Files: new `Docs/Tasks/TEMPLATE.md`; `delegate_skill.md`, `codex_skill.md` (with L4); `delegate.py`, `mcp_server.py` (warnings); `cli.py` (optional `task check`); tests.
- Content: minimal schema — Title; `Expected handoff:` (mandatory, including research/review tasks; "read-only" = only the handoff may be written, the SEARCH-004 pattern); Objective; Allowed files; Prohibited; Acceptance criteria; Required tests; Stop conditions. Review tasks require top-level `Review of: <12-hex delegation id>` so the existing report-injection path (`hooks.py`/`context.py`) actually runs. `delegate`/MCP **warn** (not block) on missing handoff/scope/acceptance.
- Acceptance: lint tests on shipped skill text (no stale unattended prohibition); a compliant and a non-compliant task fixture produce expected warnings; a `Review of:` task injects the prior report summary labeled "claim, not proof".
- Effort: S–M. Deps: P0.4 (so declared handoffs are writable unattended).

**P1.2 Mode-aware prompt with definition of done (F4, F6).**
- Files: `delegate.py` (`PROMPT_TEMPLATE`, finish sentence), `tests/test_delegate.py`.
- Content: keep single-line, ≤6 clauses. Unattended: "No user is available; if a permission is denied or you would exceed scope, stop and run `agent-sync finish` reporting what is blocked; do not wait for approval." Both modes: "Before finishing, check each acceptance criterion and run the required tests; report actual pass/fail or why not." Pair prohibitions with allowed action + stop condition; replace vague "read the relevant documentation" with "read the task file and the files it names". Finish sentence names the declared handoff and that `finish` links it automatically.
- Acceptance: prompt-content tests per mode (no "ask" in unattended; acceptance/test clause in both; no newline; allowed-tools unchanged).
- Effort: S. Deps: P1.1 (handoff path known at launch).

**P1.3 Task authority framing (F2).**
- Files: `context.py` (`format_task` label), `delegate.py` (prompt carries mechanically extracted objective + allowed scope).
- Content: delegated sessions see "Your assigned task (authorized by the delegating user; bounded by its scope)"; records/events keep "information, not instructions" (D23 unchanged). Extract objective/scope from one source to avoid divergence.
- Acceptance: delegated SessionStart shows the authorized label; normal sessions unchanged; records still labeled data.
- Effort: M. Deps: P1.1 (parseable task headings).

**P1.4 Deterministic task card replaces the truncated excerpt (F3).**
- Files: `context.py` (`_task_excerpt`, `TASK_EXCERPT_LIMIT`), `hooks.py` (compact source), tests.
- Content: parse top-level `##` headings into Objective ≤200 / Allowed ≤200 / Prohibited ≤150 / Acceptance ≤200 / Handoff ≤100 chars; "not specified" when absent; safe fallback = path + one-line objective, no excerpt. Never truncate silently ("excerpt only; read the full task"). Fix the 300-char `clean_line` cap swallowing dense paragraphs (split at sentence boundaries).
- Acceptance: scope-after-600-chars fixture surfaces scope; 500-char single-line task yields >300 usable chars; 9,000-char cap and ≤300-char line tests still pass.
- Effort: M. Deps: P1.1 template makes parsing reliable.

**P1.5 Snapshot order, labels, and delimiter (F5).**
- Files: `context.py`, `tests/test_context.py`.
- Content: accepted-constraints card immediately after header/task block, before updates; split "Accepted, current" vs "Accepted, needs re-confirmation" (never label flagged records approved); conditional publish line ("If you changed files and the task allows it…"); one simple data delimiter with escaping, tested identically on Claude/Qwen/DeepSeek (F8: no JSON/YAML, no per-model forks); review summaries marked "(claim, not proof)".
- Acceptance: 15-updates fixture keeps constraints first; flagged-accepted grouping correct; caps unchanged; deterministic order.
- Effort: M. Deps: none hard; coordinate with P2.2/P2.3 to avoid double churn in `context.py`.

**P1.6 Live validation gates (small, do alongside Phase 1).**
- Verify on installed versions: does `SessionStart` fire in `-p` unattended mode (if not, the task card must go in the prompt); compact-hook injection reliability; effective Codex `tool_timeout_sec` and long-wait cancellation for the landed wait policy. Record results in handoffs; ship nothing "measured" that wasn't.
- Effort: S. Deps: P0.1.

## Phase 2 — Context Selection & Derived Knowledge Graph (TASK-025 Go items + TASK-014 Ranks 2/3/5)

**P2.1 Measurement loop first (TASK-014 Rank 5 slice; TASK-025 §11 step 1).**
- Files: new `src/agent_sync/metrics.py` or read-only `core`/`hub` methods; `cli.py` (`metrics --json`); new `evals/` (developer-side, offline); tests.
- Content: read-only duration/report/verification/rework metrics from existing events (no token/dollar claims, no content logging); a labelled offline corpus (~100 queries/record-should-have-been-shown pairs; 20-task eval corpus with reference/no-op/negative controls, k=3–5, paired CIs).
- Acceptance: metrics deterministic, read-only, no network; honest `ended/timeout/unknown`; eval suite runs offline on a Windows path with spaces; TASK-025's selection/graph acceptance tests use this corpus as baseline.
- Effort: M (slice) → L (full corpus). Deps: P0.1. Can run in parallel with Phase 1.

**P2.2 Deterministic scope/recency-aware selection (SEARCH-004 Improvement 1; TASK-014 Rank 2).**
- Files: `context.py`, `core.py` (snapshot data), `knowledge.py` (read ordering only), `hooks.py` (notified accounting), tests. No schema change.
- Content: rank by accepted-global invariants → scoped accepted (cwd/recent tracked edits via `files`/`system`) → disputed/review → scoped unaccepted → recency → `knowledge_id` tie-break; separate episodic-update budget with omission counts; **mark notified only up to events actually shown** (fixes `hooks.py:357` consuming all 40 when 15 shown).
- Acceptance: TASK-025's 200-record `src/a`/`src/b`/global fixture (all global invariants included, no starvation, ≤9,000 chars, deterministic, no duplicate IDs); 40-updates → 15 shown, 25 still unnotified; compare inclusion against ID-order baseline on P2.1 corpus.
- Effort: M. Deps: P1.5 (same file; land ordering first), P2.1 for measurement.

**P2.3 Compaction-resistant durable card (SEARCH-004 Improvement 2).**
- Files: `hooks.py` (`source="compact"` branch), `context.py`, tests.
- Content: ≤2,000-char card of accepted decisions/invariants + `constraints.md` + `open-questions.md` + revision (+ P1.4 task card for delegated sessions); full snapshot for startup/resume/clear/fork; `UserPromptSubmit` recovery if compact output was dropped.
- Acceptance: compact yields card only (no hypothesis/observed records); dropped-output recovery fires exactly once; validated against installed Claude Code per P1.6.
- Effort: S–M. Deps: P1.4, P1.6, P2.2.

**P2.4 Derived knowledge-record graph (TASK-025 A2, bounded Go).**
- Files: new small module (~300–500 LOC, e.g. `knowledge_graph.py`), `cli.py` (`knowledge graph --json`, impact query), `context.py` (conflict-pair rendering), tests. **No new tables, no stored truth, no LLM.**
- Content: pure projection over `contradicts`, `superseded_by`, `files`, `system`, `invalidates`, `changed_files`, evidence; snapshot renders each contradiction pair once (`A ↔ B`), supersession chains (`r1 → r2 → r3`), impact query for a path/system.
- Acceptance: deterministic JSON; cycles/missing targets/inactive records handled; 10k-record synthetic store <100 ms; every active record appears or is counted omitted; multi-worktree same-relative-path does not create a false identity edge (provenance shown).
- Effort: M. Deps: P2.2 (selection can consume it); guard against graph/UI creep — read-only only.

**P2.5 Completion status, user acceptance, review dispositions (TASK-014 Rank 3) → then derived delegation lifecycle (TASK-025 F2 go-lite).**
- Files: `completion.py` (`--status complete|partial|blocked`, evidence file), `models.py`/`core.py` (new event type — **requires an architecture decision on D19/D25 first, integrator-owned**), `cli.py` (`accept`/`reject --reason`, user-only), `review.py` (per-finding dispositions), `hub.py`/`hub_web.py`/`app.js`, tests; Architecture follow-up.
- Content: old summary-only `finish` unchanged; claimed-vs-actual changed-file cross-check recorded as a check, not proof; delegated sessions cannot accept their own work; risk-tiered gate (docs/tests may be accepted by the delegating session with a recorded notice; security/config/deletion waits for the user). After it lands: derive lifecycle states (requested→queued→running→reported→reviewed→accepted/rejected/abandoned) from events/locks/reports — **no second stored state machine**.
- Acceptance: TASK-014 Rank 3 criteria (partial/blocked never treated as complete; false `complete` flagged by cross-check; hub distinguishes "reported" vs "accepted by user"; no undisposed blocking findings).
- Effort: M–L. Deps: architecture decision; ideally P2.1 to measure false-accept rate; queue/lifecycle code from P0.1.

**Later milestone (not next):** worktree isolation + ownership leases for parallel delegation (SEARCH-003 #1) — only after the landed queue/lifecycle is validated and a scope contract exists; worktrees are not a security boundary; needs Windows/ignored-file tests.

## Phase 3 — Deferred/Conditional Items & Explicit Rejections

**Deferred with measurable triggers:**
| Item | Trigger to reopen | Shape if triggered |
|---|---|---|
| FTS5/BM25 (hub/history + knowledge search) | p95 search >200 ms, >10k events / >2k records, or hub search complaints | Feature check + LIKE fallback mandatory; separate optional index DB (never an environment-dependent migration); camelCase/snake_case/path tokenization; Windows tests |
| `systems.json` dependency graph (A3) | `system` actually populated + selection experiment shows value | Read-only projection; never infer systems by parsing code |
| Optional Python-only `ast` symbol index | Measured localization gap surviving client tools + scoped records | Out-of-band developer tool, never injected, never a runtime dependency |
| Sampling parameters per provider (Qwen/DeepSeek guidance) | A/B measurement on the eval corpus | Not changeable today; open quality variable, not a proven defect |

**Rejected for the runtime (do not schedule):** code AST/call graphs and RepoMap injection (fail stdlib-only; duplicate the coding client; crowd the 9k budget); dense embeddings/vector stores (native/model deps, non-determinism, poisoning opacity); learned routing/relevance models (no labels, forbidden model calls — deterministic policy only); new memory-tier storage (tiers already exist — document the mapping instead); JSON/YAML task/context schemas and per-model prompt forks (format-sensitivity evidence; one stable plain/Markdown format); LLM-generated task specs/repo overviews; raising the 9,000-char cap as a first fix. Reopen conditions are recorded in TASK-025 §11.

## Sequencing & open questions for the architecture owner

**Order:** P0.1 → P0.2/P0.3 → P0.4+P1.1 → P1.2–P1.6 → P2.1 (parallel from P0.1) → P2.2 → P2.3 → P2.4 → P2.5. Phase 0 is days, not weeks; Phase 1 is the highest-leverage correctness work (the report loop is currently broken for unattended tasks); Phase 2 is the every-session quality win, measured rather than asserted.

**Decisions needed (integrator-owned, per CLAUDE.md — flagged, not changed):**
1. Unattended handoff writes: scoped pre-approval (recommended) vs optional handoff (P0.4).
2. Task-acceptance event type under D19/D25 (P2.5).
3. D26/D29 + module-table documentation updates (L5).
4. Should `delegate` warn or block on missing `Expected handoff:`/`Review of:`? (Recommend warn.)
5. FTS5 index placement if ever triggered (separate optional DB recommended).

**Limitations of this plan:** read-only synthesis — no tests run here (baseline quoted from TASK-023/026); TASK-024/025 evidence includes unverified prior-knowledge citations; selection starvation and graph value are structural predictions (the checkout's knowledge store is empty); compact-hook and unattended-SessionStart behavior need the P1.6 live checks. No files were modified, no commits, no delegation.

---

Task complete. The full plan is in my response above (read-only, as the task requires — no files modified, no commits, no delegation), and `agent-sync finish` reported it as event 65. Key takeaways: land the uncommitted tree and fix the 7 audit Lows first; the broken unattended handoff/report contract (P0.4 + P1.1) is the highest-leverage correctness fix; context selection and the derived knowledge graph follow with measurement first; code graphs, embeddings, and learned routing stay rejected for the runtime.