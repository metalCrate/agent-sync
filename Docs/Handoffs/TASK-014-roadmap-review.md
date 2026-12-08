# TASK-014 handoff — roadmap review

Status: **complete (analysis only).** Only this handoff was written. No source,
test, configuration, architecture, README or skill file was changed; no code was
committed; no other agent was started; no private project detail was sent to a
public service. `agent-sync finish` is run as the final step.

- Task: `Docs/Tasks/TASK-014-roadmap-review.md`
- Reviewed revision: `5adca7b` plus the uncommitted TASK-011D working tree
  (`README.md`, `src/agent_sync/hub_web.py`, `hub.py`,
  `src/agent_sync/data/web/app.js`, `tests/test_hub_web.py`).
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, SQLite 3.45.3,
  pytest 7.4.3.
- Evidence labels used throughout: **[repo]** = verified in this checkout or by
  a command run here; **[external]** = current public documentation or a study
  cited by a prior handoff; **[inference]** = my judgement, not a measured fact.

## 1. Verdict

AgentSync is past the proposal's "first usable version" (M1–M4). Core events,
the scanner and change detection, knowledge records, hooks, delegation, the
Codex MCP server, main-session resume, session slots, commit-bound review
packets/records and both hub surfaces are shipped. The remaining work is not a
core rewrite; it is a small set of high-leverage improvements around **wait
efficiency, context selection, completion acceptance and web-hub close-out**,
plus the missing measurement loop.

No Architecture decision looked wrong against the code. Two documentation gaps
are worth recording, not changing here:

1. D29 describes the read-only loopback hub but not the per-run token/trust
   model that TASK-011D adds, nor the bounded refresh policy.
2. The module table still omits `hub.py`, `hub_web.py`, `delegate.py`,
   `completion.py`, `main_session.py`, `review.py` and `mcp_server.py`.
   HUB-001/HUB-002 flagged the same gap; it remains integrator-owned.

The most important immediate action is not a new feature: **land the
uncommitted TASK-011D hardening**. After that, the best value/effort next task
is **TASK-015: implement the Codex wait policy (TASK-012 R2) and the
coordinated longer wait (R1)**. It removes the largest estimated context/turn
cost for Codex users without an architecture change.

TASK-013's design handoff arrived during this review. It identifies a
same-provider capacity deadlock and recommends opt-in console close plus
fail-fast before a fair queue. Those are real reliability/ergonomics items, but
this review does not re-analyze them; they are sequenced below as a dependency
before any increase in parallel delegation.

## 2. What is shipped, local, planned, or absent

### 2.1 Repository state at review time

| Area | State | Evidence |
| --- | --- | --- |
| Event log, revisions, sessions, cursors, scanner, change detection, knowledge, hooks (M1–M4) | **Shipped** | git history through `5adca7b`; `Docs/Architecture.md` D1–D23. |
| Delegation, `finish` evidence (`--handoff`, `--file`, `--verification-file`), `wait`, provider isolation, session limits, main sessions, resume | **Shipped** | `README.md`; D24–D28; `completion.py:152-187`; `main_session.py`; `locks.py`. |
| Commit-bound review packets and review records (`finding_reported`) | **Shipped** | `review.py`; CLI `review packet` / `review record`; D25. |
| Hub CLI (`--json`, `--watch`, `--all`, registry) | **Shipped** | `hub.py`; HUB-001/HUB-002; README. |
| Web hub (loopback, history, search, pagination, honest labels) | **Shipped v1 at `5adca7b`** | `hub_web.py`; `data/web/*`; TASK-011A/011B. |
| TASK-011D hardening (cursor bounds, per-server token, resolution cache, bounded lock probing) | **Local work, uncommitted** | `git status`: 5 modified files, +539/−62; `Docs/Handoffs/TASK-011D-web-hub-hardening.md` says "changes are in the working tree only". |
| TASK-011C security review | **Analysis complete, no code** | `Docs/Handoffs/TASK-011C-web-hub-security-review.md`. |
| TASK-012 Codex wait review | **Analysis complete, no code** | `Docs/Handoffs/TASK-012-codex-wait-efficiency.md`. |
| SEARCH-001…005 (plan, web search, delegation/review, shared context, evaluation) | **Research complete, no code** | `Docs/Handoffs/SEARCH-*.md`. |
| TASK-013 lifecycle and scheduling | **Analysis/design complete, no code** | `Docs/Tasks/TASK-013-agent-lifecycle-and-scheduling.md`; `Docs/Handoffs/TASK-013-agent-lifecycle-and-scheduling.md` (arrived during this review). |
| Structured task status (`complete`/`partial`/`blocked`), user-only task acceptance, finding dispositions | **Absent** | `completion.finish` has no status, structured evidence or acceptance state (it does have handoff/files/verification); `EVENT_TYPES` has no task-acceptance type (`models.py:15-43`); CLI `accept` is knowledge-only (`cli.py:720`). |
| Scope-aware knowledge selection, compaction card, staleness/provenance display | **Absent** | `knowledge.py:54` orders by `knowledge_id`; `context.py:226-302` groups by status only; `hooks.py` has no `source="compact"` branch. |
| Worktree isolation / ownership leases for delegations | **Absent** | `delegate.py:499,738` runs with `cwd=project`; no `--worktree` option. SEARCH-003 proposed it. |
| Evaluation suite, CI, outcome metrics | **Absent** | No `.github/`, no `evals/`; HUB-001 defers queue positions/slot attribution, and SEARCH-005 notes that duration/rework/review metrics are not shown. |
| Web-hub residual findings F4–F6, N1–N4 | **Open** | TASK-011C §3–§4; TASK-011D explicitly left them out of scope. |
| Proposal M5–M9 (coordination, retrieval, MCP, UI, evaluation) | **Partial** | MCP delegation and a read-only UI are delivered; coordination, retrieval quality and evaluation are not. Proposal §16 is background, not authoritative. |

### 2.2 Test state

- `python -m pytest --collect-only -q` → **984 tests collected** [repo].
- Focused review run (`test_hub_web`, `test_hub`, `test_mcp`,
  `test_completion`, `test_context`) → **250 passed, 2 skipped in 32.38 s**
  [repo].
- Full suite on the reviewed working tree → **972 passed, 12 skipped in
  178.58 s** [repo]. TASK-011D's handoff reported 971 passed, 12 skipped; the
  current collection is 984. The one-test difference is consistent with a test
  added while the review ran. A final integration run should re-establish the
  count on the merged tree.
- Local SQLite probe [repo]: `ENABLE_FTS5` and JSON1 are present in this
  Python 3.13.2 / SQLite 3.45.3 build, and `CREATE VIRTUAL TABLE … USING
  fts5` succeeds. This is **not** a guarantee for every Python 3.11+ build
  AgentSync supports; any FTS5 use needs a feature check and a LIKE fallback.

## 3. Repository-verified facts that drive the ranking

These are the specific gaps, not general impressions.

| Fact | Evidence | Consequence |
| --- | --- | --- |
| The MCP `wait` server cap is 270 s (default 240 s) while the generated Codex table pins `tool_timeout_sec = 300`. | `mcp_server.py:32-33, 113-114, 161-162` | A long delegation forces one Codex sampling round every ~4.5 min; TASK-012 estimates the structural cost, not a defect. |
| `finish` already carries a handoff, changed files and a self-reported verification object; it has no status, structured evidence bundle or acceptance state. | `completion.py:152-187`; `cli.py:404-429`; D25 | SEARCH-003/005's "one-sentence finish" framing is now outdated; the remaining gap is **status + acceptance + independent review**, not basic evidence plumbing. |
| Knowledge records are passed to the snapshot in `knowledge_id` order; `files`/`system` are not selection inputs. | `knowledge.py:54`; `core.py:994-1005`; `context.py:226-302` | A large store can starve relevant records; this is a structural prediction, not an observed failure in this checkout (the store is empty). |
| The snapshot shows at most 15 updates but marks the whole project revision as notified. | `context.py:19, 270-275`; `hooks.py:357` | Updates omitted from the snapshot are not re-offered on `UserPromptSubmit`; this is a real bookkeeping gap. |
| Accepted records are grouped before the disputed/review test. | `context.py:280-286` | An accepted-but-flagged record appears under "Accepted records (approved by the user)" with marks; the heading is stronger than the state. |
| AgentSync installs six hook events: `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `SessionEnd`. | `installer.py:22-29`; `hooks.py:555-562` | It does not install `PreCompact`/`PostCompact`/`SubagentStart`/`SubagentStop`; a compact card must use `SessionStart(source="compact")` or a new installer event. |
| The hub sanitizes `details` but passes `system`, `references`, `changed_files`, `invalidates` and `tests_not_run` through uncapped. | `hub.py:56-68, 97-119` | TASK-011C F5 remains open. |
| History search is an unindexed leading-wildcard `LIKE` over five event columns and four session columns. | `core.py:625-630, 687-693` | TASK-011C F4 remains open; response size is bounded, scan cost grows with history. |
| Delegations run in the project working tree; there is no worktree option or ownership lease. | `delegate.py:499,738` | Parallel delegations can edit the same files; SEARCH-003 ranks isolation first for that reason. |
| TASK-013 now has an analysis/design handoff; no code was changed. | `Docs/Handoffs/TASK-013-agent-lifecycle-and-scheduling.md` (arrived during this review) | Its lifecycle/scheduling design is a **sequencing dependency**; this review does not re-analyze it. Its recommended first phases are opt-in report-gated console close and same-provider fail-fast. |
| There is no CI workflow and no eval corpus. | no `.github/`, no `evals/` | Every proposed change below needs a deterministic acceptance test; outcome measurement is still missing. |

## 4. External patterns (kept separate from repository facts)

All public pages below were accessed **2026-12-08**. Queries were generic;
no project files, private paths, credentials or task content were sent to the
search or fetch service. Where a page had no publication date, the access date
is the only date available.

| Source | What it establishes | How it applies here |
| --- | --- | --- |
| OpenAI Codex configuration reference, <https://learn.chatgpt.com/docs/config-file/config-reference.md> (official docs; no publication date shown) | `mcp_servers.<name>.tool_timeout_sec` defaults to **60 s**; `startup_timeout_sec` defaults to 10 s; `env`, `env_vars`, `supports_parallel_tool_calls` are supported for stdio servers. A GitHub mirror, <https://github.com/openai/codex/blob/88abbf58cec9843a7cebe250d71146314ebbcf1a/docs/config.md>, shows the same 60 s default. | AgentSync's `tool_timeout_sec = 300` is a deliberate override, not the client default. TASK-012 R1's generated pair must keep the server cap strictly below the client timeout and print both values. A 60 s default would make long waits much worse, so pinning remains necessary. |
| Model Context Protocol specification, Lifecycle, version 2025-06-18, <https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle> | Implementations SHOULD set timeouts for sent requests and issue a cancellation notification on timeout; they MAY reset the timeout clock on a progress notification but SHOULD always enforce a maximum. | Supports TASK-012 R6 (validate cancellation) and R5 (do not rely on progress as a completion channel). It also means a long server wait must stay below the client's tool timeout. |
| Claude Code hooks reference, <https://code.claude.com/docs/en/hooks> (accessed 2026-12-08; no publication date shown) | Current events include `SessionStart` (matchers `startup`, `resume`, `clear`, `compact`, `fork`), `SessionEnd`, `PreCompact`/`PostCompact`, `SubagentStart`/`SubagentStop`, `WorktreeCreate`/`WorktreeRemove`, `TaskCreated`/`TaskCompleted`. `additionalContext`, `systemMessage`, `initialUserMessage` and plain stdout are capped at **10,000 characters** per string; `SessionStart` matching `compact` runs after compaction and its output is added to the compacted context. `PostCompact` runs after compaction. | A compaction card is supported by the current hook surface and has a hard 10,000-character ceiling. AgentSync already uses an unmatchered `SessionStart`, so a `source="compact"` branch is the smallest change; `PostCompact` is an alternative if injection reliability matters. The docs also confirm that additional lifecycle/subagent/worktree hooks exist for TASK-013 follow-up, without changing D24–D29. |
| Claude Code worktrees documentation, <https://code.claude.com/docs/en/worktrees> (accessed 2026-12-08; no publication date shown) | `--worktree` creates a separate worktree and branch; `EnterWorktree`/`WorktreeCreate`/`WorktreeRemove` exist; a fresh worktree lacks uncommitted, untracked and ignored files unless `.worktreeinclude` carries them; worktrees isolate files, not ports/databases/credentials; hook `cwd` follows the worktree while `${CLAUDE_PROJECT_DIR}` stays at the original root. | Worktree isolation is feasible and relevant to later parallel delegation, but it is **not** a security boundary and needs explicit environment setup. It is a later milestone, after TASK-013's queue/ownership design; it is not the recommended next task. |
| Prior handoffs (SEARCH-003, SEARCH-004, SEARCH-005, TASK-012) | External studies on false completion, fresh-context review, compaction loss, scoped selection, eval statistics and review/rework. | Used only as supporting evidence and cited as **[external]**; their effect sizes are not re-measured here. Several are recent preprints with small samples, as their own limitations sections state. |

**Source availability.** The four public pages above were fetched successfully.
No live Codex, Claude Code, provider session or model endpoint was
started, so client behavior (effective `tool_timeout_sec`, cancellation on
interrupt, compact-hook injection) remains **unvalidated on the installed
versions**. Some ACM/IEEE full texts used by SEARCH-003/005 were abstracts or
landing pages only, as those handoffs state. No public source was used to infer
anything about this repository's private data.

## 5. Gap analysis by dimension

### Reliability
- The only source-confirmed web-hub defect (cursor overflow) is fixed in the
  uncommitted TASK-011D tree; F4–F6 (search cost, uncapped fields, bidi) remain.
- `wait` is sound locally, but a client-side timeout/cancellation asymmetry can
  leave a stale waiter on some Codex versions (TASK-012 R6).
- Lifecycle/slot behavior (console close, queue fairness, crash recovery,
  parent-holds-slot deadlock) is the TASK-013 question; this review only notes
  that it must precede any increase in parallel delegation.
- There is no CI or scheduled regression run.

### Operator ergonomics
- Codex users pay the largest avoidable cost: 13–15 sampling rounds per hour
  for a long delegation at the current cap (TASK-012's arithmetic), versus one
  long wait or a zero-token terminal wait.
- Windows delegated consoles stay open until Enter; the hub cannot show queue
  position or slot attribution (HUB-001 limitations; TASK-013 scope).
- The web hub now needs a private fragment URL; that is a deliberate tradeoff,
  but `--no-open` requires copying the full URL.
- Setup is still multi-step (install, hooks, provider key, Codex config copy,
  skill install, `--force` after updates). R2's skill change must be paired
  with clear `--force` release notes.

### Review workflows
- `finish` evidence plumbing exists, but there is no `complete`/`partial`/
  `blocked` status, no user-only acceptance, and no disposition of review
  findings. A reviewer can record `pass`/`needs_changes`/`blocked` against a
  commit pair, but the workflow still depends on the delegating session as
  judge.
- The hub shows reports and reviews separately and honestly, but cannot say
  "accepted by the user" for a delegated task.

### Context quality
- ID-order selection and a shared 9,000-character budget can starve scoped
  records; the 15-update cap is not reflected in `notified`.
- Compaction is the sharpest loss point; current output is the full mixed
  snapshot, not a small durable-constraint card.
- Accepted-but-flagged records are labeled "approved"; there is no age,
  provenance or "needs re-confirmation" grouping.

### Adoption
- The README is good and honest. The main adoption friction is Codex waiting,
  Windows console lifecycle, and the lack of a measured "does this help?"
  story. The no-network/no-LLM, stdlib-only, local-first design is a
  differentiator and should remain a hard constraint.

## 6. Ranked next improvements

Ranking is by expected friction removed, effort, dependencies and the ability
to state a measurable acceptance test. Effort is relative: **S** = one focused
task; **M** = multi-file feature with tests; **L** = architecture or multi-task
program.

### Rank 1 — Codex wait policy and coordinated cap (TASK-012 R2, then R1)

**Friction removed.** A long Codex delegation currently costs one sampling
round every ~4.5 minutes at the 270 s cap, re-sending the conversation each
time; a 2-hour task is ~27 rounds. R2 (skill policy) can make an unattended
wait **zero model turns** by handing the user the terminal `agent-sync wait` or
the hub. R1 (coordinated longer wait) can take a 30-minute task from ~7 waits to
1–2 when the model must stay engaged.

**Scope.**
1. R2 first, content only: both skill copies state "one wait at the schema
   maximum when the user asked you to stay; on timeout re-wait only if the user
   asked to stay; otherwise end the turn and point to the zero-token terminal
   wait/hub; no narration; request multiple waits in one turn."
2. R1 after validation: an env var (e.g. `AGENT_SYNC_MCP_MAX_WAIT`) sets the
   server cap; `mcp --config` prints a matching `tool_timeout_sec` strictly
   above it; malformed/absent env falls back to today's 270 s; the schema and
   default follow the cap.
3. README: state that the printed Codex table must be re-copied and Codex
   restarted; old 300 s tables keep working via the 270 s fallback; skill
   reinstall may need `--force`.

**Files.** `src/agent_sync/mcp_server.py`,
`src/agent_sync/data/codex_skill.md`,
`.agents/skills/agent-sync-delegate/SKILL.md`, `README.md`,
`tests/test_mcp.py`.

**Effort.** S–M. **Dependencies.** None in the repository. Needs validation
against the installed Codex (effective tool timeout, cancellation, whether a
1-hour call stays interruptible). No architecture change: D28 still has only
`list_models`, `delegate`, `wait`.

**Measurable acceptance criteria.**
- Both skill copies are byte-identical and a content test asserts the one-wait,
  no-narration, zero-token-terminal, same-turn-multiple-waits rules while
  keeping the existing required strings.
- `mcp --config` output has `int(AGENT_SYNC_MCP_MAX_WAIT) < tool_timeout_sec`;
  old config (300 s, no env) yields a 270 s server cap; malformed/out-of-range
  env falls back; a subprocess test accepts the configured cap and rejects
  cap + 1.
- `DEFAULT_WAIT == MAX_WAIT` (or an explicit documented default), and a
  timeout result names whether the session is still running where observable.
- A scripted slow MCP client test shows one long wait returning normally and
  stdout remaining protocol-only. If an installed Codex is available, a fixed
  30-minute fake task records ≤2 waits with the R1 table versus the current
  ~7; if not, the handoff must say "efficiency not measured on a live Codex."

**Risks.** A long call blocks the Codex turn and shows no progress; older
Codex builds may not cancel on interrupt; a config/skill re-copy is required;
the CLI's 4-hour wait remains a separate user-run path.

### Rank 2 — Context quality: scope-aware selection and a compaction card

**Friction removed.** Every session benefits. Relevant scoped records stop
being crowded out by alphabetically early IDs; omitted updates remain eligible
for the next prompt; after compaction, a small durable-constraint card survives
instead of relying on a mixed 9,000-character blob.

**Scope.**
1. Pass the session cwd and recent tracked-edit paths into `snapshot_data`;
   rank deterministic groups: accepted global invariants, scoped accepted
   records, disputed/review records, scoped unaccepted records, remaining
   accepted by recency, other active by recency, `knowledge_id` as the final
   tie-break. Reuse `files`/`system` first; do not add a schema field in the
   first change.
2. Keep the 9,000-character cap and the 2,000-character accepted/file
   reservations, but budget episodic updates separately and show omission
   counts.
3. Mark notified only up to the highest event ID actually shown (or track
   shown IDs), so the 15-update cap does not silently consume the rest.
4. Add a `source="compact"` branch in `_start_flow`: emit a ≤2,000-character
   card of accepted decisions/invariants plus `constraints.md` and
   `open-questions.md`, with the revision; keep the full snapshot for
   `startup`/`resume`/`clear`/`fork`. Add a `UserPromptSubmit` fallback if the
   compact output was not shown.
5. Group accepted-but-flagged records under "needs re-confirmation", not
   "approved".

**Files.** `context.py`, `core.py` (snapshot data/notified reads),
`knowledge.py` (read ordering only), `hooks.py`, `tests/test_context.py`,
`tests/test_hooks.py`. No schema migration if `files`/`system` are sufficient.

**Effort.** M. **Dependencies.** None; no network/LLM; preserve D6, D10,
D17, D18, D21. Validate the compact hook on the installed Claude Code version.

**Measurable acceptance criteria.**
- A 200-record fixture across `src/a`, `src/b` and global scope, with cwd
  `src/a`, includes every accepted global invariant, includes all `src/a`
  accepted records that fit, does not include `src/b`-only records unless
  budget remains, stays ≤9,000 characters, is deterministic, and contains no
  duplicate IDs.
- 40 updates → 15 shown and the other 25 still returned by
  `get_unnotified_updates` for the same session.
- `SessionStart` JSON with `source="compact"` yields a ≤2,000-character card
  containing only accepted decisions/invariants plus the two constraint files;
  `source="startup"` yields the full snapshot; no hypothesis/observed record
  appears in the card.
- An accepted record with a later file-changing event or a contradiction
  appears in "needs re-confirmation", not "approved".
- A simulated dropped compact output is recovered once on the next
  `UserPromptSubmit`.

**Risks.** A heuristic ranking can hide a globally important record; always
include accepted global invariants and show omission counts. Compaction-hook
reliability varies by Claude Code version; test it and keep the full snapshot
as a fallback. More selection logic needs more tests.

### Rank 3 — Completion status, user acceptance and review dispositions

**Friction removed.** This closes the gap between "reported" and "accepted"
for delegated work. It turns the existing handoff/files/verification plumbing
into a reviewable outcome and makes the hub's honest labels actionable. The
external false-completion studies cited by SEARCH-003 are the motivation; the
repository already has the right principle in D25 ("a report is a claim, not
proof").

**Scope.**
1. Extend `finish` with optional `--status complete|partial|blocked` and an
   optional evidence file (changed files with reasons, commands, tests,
   known limitations, residual risks, unresolved items). Keep the old
   summary-only form working; validation failure publishes the claim with a
   `validation_error` rather than trapping the agent.
2. Cross-check claimed changed files against the actual worktree diff; record
   both the claim and the check. Do not treat the check as proof.
3. Add a user-only acceptance event (`accept`/`reject --reason`) for
   delegations, analogous to D10 for knowledge. A delegated session cannot
   accept its own work. This needs an architecture decision for the event type
   (D19) before implementation.
4. Extend review records with dispositions per finding
   (`accepted`/`rejected`/`deferred` + reason) and surface status and
   acceptance in the hub/history.
5. Risk-tier the gate: low-risk documentation/test/read-only work can be
   accepted by the delegating session with a recorded notice; high-risk
   security/config/deletion work waits for the user.

**Files.** `completion.py`, `cli.py`, `models.py`/`core.py` (event type
validity), `hub.py`, `hub_web.py`, `app.js`, tests; Architecture D10/D19/D25
follow-up (integrator-owned).

**Effort.** M–L. **Dependencies.** Architecture decision on the acceptance
event; ideally after the eval harness so the false-accept rate can be
measured. It does not depend on TASK-013.

**Measurable acceptance criteria.**
- Old summary-only `finish` still publishes exactly as before; new status and
  evidence are optional and validated; invalid paths/status produce a clean
  error or a `validation_error` field.
- `wait` returns the status; a `partial`/`blocked` report is never treated as
  complete by automation.
- `accept`/`reject` is user-only (`--as-user` or a user session); a delegated
  session cannot accept; the hub shows "reported" and "accepted by user" as
  distinct states.
- A scripted false `complete` with a wrong changed-file list is flagged by the
  git cross-check; a failing test report remains visible.
- Every blocking review finding has a disposition with a reason; a review is
  not "complete" with undisposed blocking findings.

**Risks.** Agents can fabricate evidence; cross-check but do not claim proof.
More gates can cause rubber-stamping; keep the schema small, risk-tiered and
advisory first. A new event type is an interface change and must not be
smuggled into D19 without the architecture owner.

### Rank 4 — Web-hub close-out and residual hardening

**Friction removed.** This lands the already-built token/cursor/cache
hardening and closes the remaining low-severity review findings. It protects
the read-only loopback boundary and prevents uncommitted work from rotting.
It is low effort because the hard part is already done.

**Scope.**
1. Land TASK-011D: re-run the full suite and the browser smoke, commit the
   five-file change, and add the D29/README note for the per-run token and
   refresh policy (integrator-owned).
2. F5: apply the `details` cap pattern to `system`, `references`,
   `changed_files`, `invalidates` and `tests_not_run` (count + per-item
   length).
3. F6: strip Unicode format characters (`unicodedata.category` starting with
   `C`, notably `Cf`) or apply `dir="auto"`/`unicode-bidi: isolate` to
   agent-content nodes.
4. F4: either add FTS5 with a feature check and LIKE fallback (local probe
   shows FTS5 here, but not guaranteed on every build), or keep the bounded
   LIKE search and document the scan-cost limit. Do not make FTS5 mandatory
   without a fallback.
5. N1–N4 as optional hygiene: body draining on rejected requests, extra
   security headers, error-surface headers, and the unused
   `project.database` field.

**Files.** `hub_web.py`, `hub.py`, `app.js`/`app.css`,
`tests/test_hub_web.py`, `tests/test_hub.py`, `README.md`; Architecture D29
note (integrator).

**Effort.** S–M. **Dependencies.** None; keep the token, loopback-only,
read-only and CSP behavior unchanged.

**Measurable acceptance criteria.**
- Full suite green on the merged tree; the focused web/hub suites pass; a
  browser smoke confirms the fragment token, 401 without the header, 200 with
  it, and refresh.
- A `before` cursor above `2**63 − 1` is a structured 400 and the server keeps
  serving; steady-state overview/history requests spawn zero `git`
  subprocesses; each overview refresh probes ≤64 locks and visits ≤128
  entries per project.
- Oversized `system`/reference/list fields are truncated with a marker and a
  test; U+202E/U+200B are neutralized or bidi-isolated and tested.
- F4 either has an FTS5 index (with a fallback when the build lacks FTS5) or a
  documented page-limit/scan-cost statement and a cost regression test.

**Risks.** FTS5 availability varies; a schema migration is a real cost. The
token workflow is an extra operator step. These are low-severity findings, so
do not let them delay Ranks 1–2.

### Rank 5 — Evaluation harness and outcome instrumentation

**Friction removed.** This is the missing feedback loop: it answers "did the
change to delegation/context/review actually help?" and gives every other
ranking a measurable acceptance test. The first slice (read-only metrics from
the existing database) is cheap; the full eval corpus is larger.

**Scope.**
1. A developer-side `evals/` suite with 20–50 tasks drawn from real failures,
   each with a reference solution, a deterministic grader, a no-op control
   and a negative control; run k=3–5 trials and report `pass@1`, `pass^k`,
   paired confidence intervals and flake count. A scripted agent keeps CI
   offline; real-model runs are opt-in and use the existing
   `delegate`/`start` paths.
2. `agent-sync metrics --json` (or equivalent read-only hub fields) derived
   from the existing event/session/edit/lock data: duration, report count,
   verification tier, changed files, rework after the report, and a
   wall-clock/session cost proxy. No token/dollar claim; no content logging.
3. Keep `hooks.log` failure-only and sanitized. Do not add telemetry export,
   network calls or LLM judges to the runtime.
4. Add a CI or documented local command that runs the deterministic suite and
   the scripted evals with network disabled.

**Files.** New `evals/`, `src/agent_sync/metrics.py` (or read-only
`core`/`hub` methods), `cli.py`, `hub.py`/`hub_web.py`, tests; no schema change
for the first metrics version.

**Effort.** M–L. **Dependencies.** None for the metrics slice; the eval suite
needs task authoring and a decision on where it runs (no CI runner exists
today). It should not change the runtime's no-network/no-LLM invariant.

**Measurable acceptance criteria.**
- 20 tasks: reference passes 100%, no-op 0%, negative control 0%; the suite
  reports `pass^k`, flake count and paired CIs; it completes with network
  disabled and with a Windows path containing spaces.
- A known regression separates from baseline with a 95% CI excluding zero on
  the affected task subset, or the report says "underpowered."
- `metrics --json` is read-only, deterministic, makes no network calls, and
  reports `ended`/`timeout`/`unknown` rather than fabricating a start/duration;
  the hub renders "self-reported" versus "independently checked" and "review
  not measured" honestly.
- Grep of the output finds no prompts, commands, file contents or secrets.

**Risks.** Authoring/maintenance cost; task leakage if the corpus is committed;
flaky tasks; lock-mtime/clock skew; no token data inside the tool. Start with
the read-only metrics slice and a small 20-task corpus rather than a public
benchmark score.

## 7. Recommended next task and later milestones

### Recommended next task: TASK-015 — Codex wait policy implementation

**Why.** It has the best friction/effort ratio, no architecture dependency,
and a concrete measurable outcome. It also closes the loop on TASK-012, which
is currently only a recommendation.

**Prerequisite (same integration window, not a feature):** land TASK-011D.
Re-run the full suite, perform the browser smoke, commit the five-file change,
and record the D29 token/refresh note. The local work should not sit
uncommitted while new tasks build on the hub.

**Proposed scope for TASK-015.**
- Implement TASK-012 **R2** immediately (skill policy; both copies; tests).
- Implement **R1** behind the generated config/env pair with a safe 270 s
  fallback; keep the server cap strictly below the client timeout.
- Validate against the installed Codex if available; otherwise ship R2 and
  document R1 as "not validated" rather than claiming a measured speedup.
- Do not add R4 (aggregate wait) until multiple simultaneous delegations are a
  demonstrated need. Do not add R5 (progress notifications): the current MCP
  and Codex evidence does not make them model-visible.

**Acceptance.** The criteria in Rank 1 above; no network/LLM calls; no
architecture change; focused tests plus a scripted slow-client test.

### Later milestones (concise)

| Order | Milestone | Why now / dependency |
| --- | --- | --- |
| 1 | **TASK-016 — Context quality** (scope-aware selection + compact card + notified accounting). | Highest value for every session; no schema change; depends only on hooks/context tests. |
| 2 | **TASK-013 implementation** (phase 1 opt-in report-gated console close + phase 3 same-provider fail-fast, then the FIFO queue/visibility work). | Design handoff is now available; use it rather than this review. Reliability work with a ready design; must precede any increase in parallel delegation. |
| 3 | **TASK-017 — Metrics slice + small eval suite** (start with read-only metrics; 20 tasks). | Gives the remaining work a measurable loop; can start in parallel with TASK-016/TASK-013. |
| 4 | **TASK-018 — Completion status, acceptance, dispositions.** | Needs the architecture decision on a task-acceptance event; ideally measured by TASK-017's false-accept rate. |
| 5 | **TASK-019 — Web-hub residual hardening** (F5/F6; F4 documented or FTS5 with fallback). | Low severity; fold into an integration window, do not block the above. |
| 6 | **SEARCH-003 #1 — worktree isolation and ownership leases**, only after TASK-013 and a scope contract. | Prevents overlapping edits; worktrees are not a security boundary; needs Windows/ignored-file tests. |

The order deliberately puts **context quality before evaluation** and
**evaluation before acceptance**: the first is a low-risk, every-session win;
the second makes the third's false-accept claims measurable. TASK-013's
already-designed phases sit after context quality because they are reliability
work with a ready handoff; this review does not re-analyze that design.

## 8. Architecture and constraints

- **Preserve D24–D29.** No network or LLM calls in the runtime; provider
  definitions and keys stay outside the project; delegated sessions cannot
  delegate; loopback-only web hub stays read-only; the web hub never creates,
  migrates or writes a project database; the legacy hub CLI/JSON contract
  remains.
- **D29 documentation follow-up (integrator-owned).** Record the per-run token
  bootstrap (URL fragment → `X-AgentSync-Token` header), the static-assets vs
  data-API distinction, the resolution-cache refresh policy, and the bounded
  lock/entry work. None of this contradicts D29; it is an implementation
  detail the decision should state.
- **Module-table follow-up.** Add the modules that already exist and are
  missing from `Docs/Architecture.md`'s table: `hub.py`, `hub_web.py`,
  `delegate.py`, `completion.py`, `main_session.py`, `review.py`,
  `mcp_server.py`. HUB-001/HUB-002 already flagged the `hub.py` omission.
- **Do not** treat a report as proof, auto-accept on reviewer approval for
  high-risk work, let a delegated session accept its own work, or route every
  action through a human gate. The existing D25 label is a feature.
- **Do not** add LLM-generated summaries, embeddings, vector stores,
  auto-consolidation or a second instruction layer. The no-LLM constraint and
  the harness-owned `AGENTS.md`/`CLAUDE.md` are design advantages.
- **Do not** make FTS5 mandatory, claim a worktree is a security boundary, or
  start parallel delegation before TASK-013's queue/ownership decisions.

## 9. Checks actually run

| Check | Result |
| --- | --- |
| `git status --short` / `git diff --stat` | 5 modified files; +539/−62; TASK-011C/011D/012/013/014 docs untracked. |
| `python -m pytest --collect-only -q` | 984 tests collected. |
| `python -m pytest -q tests/test_hub_web.py tests/test_hub.py tests/test_mcp.py tests/test_completion.py tests/test_context.py` | 250 passed, 2 skipped in 32.38 s. |
| `python -m pytest -q` (full suite on the reviewed working tree) | 972 passed, 12 skipped in 178.58 s. |
| Local SQLite probe | Python 3.13.2, SQLite 3.45.3; `ENABLE_FTS5` and JSON1 present; FTS5 table creation succeeds. Not a cross-platform guarantee. |
| Source inspection | `mcp_server.py`, `completion.py`, `cli.py`, `context.py`, `knowledge.py`, `hooks.py`, `installer.py`, `hub.py`, `hub_web.py`, `core.py`, `models.py`, `delegate.py`, `review.py`, relevant tests. |
| Public web | Codex config reference, MCP 2025-06-18 lifecycle, Claude Code hooks reference, Claude Code worktrees, accessed 2026-12-08; only generic queries and public URLs were sent. |
| Full suite | 972 passed, 12 skipped in 178.58 s on the reviewed working tree. The integrator should re-run on the merged tree after committing TASK-011D. |

## 10. Limitations and unresolved issues

- **No live validation.** No Codex, Claude Code, provider session or model was
  started. The effective `tool_timeout_sec`, long-call cancellation, compact
  hook injection and worktree cleanup are unvalidated on installed versions.
- **No measurement.** The wait-turn table is arithmetic from TASK-012, not a
  token benchmark. The context-selection starvation and compaction risks are
  structural predictions from code and external studies; the repository's
  knowledge store is empty, so they are not observed failures here.
- **No POSIX execution.** Windows 11 / CPython 3.13.2 only; POSIX paths are
  reasoned from shared stdlib code and prior handoffs.
- **TASK-013 is not re-analyzed.** Its design handoff arrived during this
  review; this review only sequences it as a dependency and does not validate
  its queue, auto-close or deadlock design.
- **External evidence quality.** The current vendor/spec pages were fetched,
  but several SEARCH studies are preprints or small samples; their effect
  sizes are not re-measured. Some ACM/IEEE full texts were unavailable to the
  prior handoffs. Vendor docs can change without notice.
- **Full-suite count.** The full suite passed on the reviewed working tree
  (972 passed, 12 skipped), but TASK-011D is not committed; the integrator
  should re-run after landing it. TASK-011D's own 971/12 claim predates the
  current 984-test collection by one test.
- **Scope discipline.** This review did not edit architecture, code, tests,
  README, skills or configuration. If the architecture owner accepts the D29
  and module-table follow-ups, they are separate integrator tasks.

## 11. Changed files

- `Docs/Handoffs/TASK-014-roadmap-review.md` (this report) — the only file
  written. No source, test, configuration, architecture, README or skill file
  was changed; no other agent was launched.