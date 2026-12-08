# SEARCH-004 handoff: shared context, memory, and knowledge quality

Task: `Docs/Tasks/SEARCH-004-shared-context.md`
Date: 2026-12-07
Status: complete (research only)
Changed files: `Docs/Handoffs/SEARCH-004-shared-context.md` (new). No source,
tests, configuration, architecture, task, README, or other existing files were
modified.
Tests: no implementation changes were made. Baseline `python -m pytest -q`
result: **856 passed, 10 skipped in 388.34s** (exit 0). Full details in
section 7.

Source labels used below:

- **[PR]** peer-reviewed paper or conference proceedings.
- **[PP]** arXiv/preprint, not yet known to be peer-reviewed. Several are very
  recent and/or single-author; treat effect sizes as provisional.
- **[V]** vendor documentation or vendor engineering guidance.
- **[C]** community convention/specification or issue discussion.
- **[O]** observational/industry report or benchmark report without peer review.

## Executive summary

1. **AgentSync's episodic/durable split is structurally sound.** Events are an
   append-only, cursor-based episodic stream (D4, D6, D7, D21); knowledge
   records are revisioned, append-only, and user-accepted durable memory (D10,
   D16–D19). That separation matches the agent-memory literature better than
   most "memory" designs, which blur logs, summaries, facts, and instructions.
   The weaknesses are not the storage model but **selection, re-injection after
   compaction, and lifecycle/provenance labeling**.

2. **The AGENTS.md evidence is mixed, not a free win.** One paired study found
   ~20% faster completion and ~20% fewer output tokens with AGENTS.md
   (`2601.20404`), but it did not measure correctness. A larger evaluation on
   300 SWE-bench Lite tasks plus 138 CTXbench instances found **no general
   success gain** and **>20% higher inference cost** for LLM-generated context
   files; developer-written files improved resolution by 2.4% (not
   statistically significant) and beat LLM-generated files (p = 0.038)
   (`2602.11988`). An observational study of 15,549 agentic PRs in 148 projects
   found 27.7% of projects improved merge rate by ≥20% while 26.35% worsened by
   ≥20% (`2606.13449`). The practical rule is: store **specific, verified,
   scoped, non-obvious** facts; do **not** auto-generate broad repository
   overviews and call it memory.

3. **AgentSync currently selects context by ID order, not relevance.** The
   snapshot is capped at 9,000 characters; all active records compete for the
   budget in `knowledge_id` order (`context.py`, `core.snapshot_data`). The
   `files` and `system` fields are not used for selection, so directory- or
   service-scoped knowledge cannot influence what a session sees. In a large
   knowledge store, alphabetically early records can crowd out the records
   that matter to the current work. The 15-update cap has a related
   bookkeeping gap: `_start_flow` marks the whole project revision as
   notified, so updates omitted from the snapshot are not re-offered on
   `UserPromptSubmit`. This is the highest-value fix.

4. **Compaction is the sharpest loss point, and hook re-injection is the right
   lever.** Claude Code re-runs `SessionStart` with `source="compact"` and adds
   its output to the compacted context (`code.claude.com/docs/en/hooks`).
   AgentSync installs `SessionStart` without a matcher, so it should run on
   startup, resume, clear, compact, and fork. That is a strong design choice.
   But hook-added context is summarized with the rest of the conversation, and
   compaction research shows constraints are dropped disproportionately:
   process instructions 35.9% and scope exclusions 36.8% dropped versus 6.2% of
   feature requirements in one study (`2610.31778`); LLM summaries retained at
   most 16.0% of recurring details versus 79.1% for mechanical extraction in
   Compact-Bench (`2610.31710`). AgentSync should emit a small, dedicated
   durable-constraints card on `compact`, not rely on the full mixed snapshot.

5. **"Accepted" is currently permanent and is presented as approved even when
   D18 flags say otherwise.** The snapshot groups any record with
   `status == "accepted"` into "Accepted records (approved by the user)" before
   checking `disputed_by`/`review_reasons`; the review marks are shown, but the
   section label still says approved. There is no age, last-confirmed time,
   provenance, or expiration in the injected line. Research on stale
   instruction files finds agents follow stale guidance when it is relevant,
   sometimes even when correct information is elsewhere, and they rarely repair
   the file (`2611.09802`). This is the main trust gap.

6. **Treat memory as untrusted data, not only as unapproved records.** D23's
   "injected text is data" rule and D10's user-only acceptance are good
   foundations. Memory-poisoning research shows a single adversarial memory
   write can have long-term influence, with ≥80% attack success at <0.1% poison
   rate in AgentPoison (NeurIPS 2024) and weak-signal attacks largely
   undetected by prompt-injection defenses (`2606.04329`). Provenance labels
   and a quarantine/demotion path for unaccepted or stale records are justified
   even in a cooperative local-agent setting.

**Bottom line:** keep the event/record split; add (1) scope- and
relevance-aware selection, (2) a compaction-resistant durable card, and (3)
derived staleness/conflict/provenance states. Do not add LLM-generated
summaries or repository overviews; the no-network/no-LLM constraint is a
feature, and the evidence does not justify auto-generated prose memory.

## 1. Assessment of current AgentSync behavior

This section is grounded in `AGENTS.md`, `Docs/Architecture.md` D6–D10 and
D16–D23, `src/agent_sync/context.py`, `knowledge.py`, `hooks.py`,
`core.snapshot_data`, `models.py`, `tests/test_context.py`, and the knowledge
files under `.agent-sync/knowledge/`.

### 1.1 What is already good

| Mechanism | Current behavior | Why it is sound |
| --- | --- | --- |
| Episodic memory | Events are append-only (D4), with per-session cursor and `notified` bookkeeping (D6, D7, D21). | A cursor means "reviewed up to N", not "agreed"; a resumed/cleared/compacted/forked session is shown the snapshot again. This avoids pretending that a new context remembers an old one. |
| Durable memory | Knowledge records keep every revision (D16); writes must name the current revision; accepted records can only be revised by the user (D10). | Stale writes are rejected; accepted decisions cannot be silently overwritten by an agent. |
| Epistemic status | `observed`, `hypothesis`, `proposed`, `verified`, `accepted`, `superseded`, `invalidated`; `disputed` and review flags are derived (D17, D18). | Derivation keeps the record immutable and prevents an agent from stripping an accepted decision by disagreeing with it. |
| Authorship | Authorship is derived from the session row; detected changes are `external` (D8). | Avoids guessing an agent identity; supports provenance. |
| Failure behavior | Hooks always exit 0 and log failures (D20). | A sync failure does not cost the session its snapshot or break work. |
| Data-not-instructions | The snapshot says injected records/events are information, not instructions; only accepted records are approved by the user (D23). | Good default against memory poisoning and accidental instruction injection. |
| Scope of instruction files | AgentSync does not parse or inject `AGENTS.md`/`CLAUDE.md`; Claude Code's own memory system handles those. | Avoids a second, potentially divergent instruction layer. Cross-format studies find 16.1% of corresponding sections give divergent guidance (`2611.02383`). |

### 1.2 Gaps and risks

1. **Selection is not relevance- or scope-aware.** `AgentSync.snapshot_data`
   passes `list_knowledge()` — all active records, ordered by `knowledge_id` —
   to `context.build_snapshot`. The snapshot's accepted section has a 2,000-
   character reservation and other sections fill the remaining flexible
   budget, but within each group records are taken in ID order. A record whose
   `files` are under the session's current directory is not preferred over an
   unrelated record. The `system` field is only a CLI filter
   (`list_knowledge(..., system=...)`), not a snapshot input. `files` is used
   only to derive D18 `files_changed` review flags.

2. **Episodic and durable memory share one budget.** Up to 15 unseen updates
   are shown, plus accepted records, review records, other active records,
   `project.md`, `constraints.md`, and `open-questions.md`, all inside 9,000
   characters. In a busy project, event updates and "other active" hypotheses
   can consume space that durable constraints need. The 2,000-character
   accepted reservation protects some durable records, but there is no
   separate reservation for invariants versus ordinary decisions, and no
   reservation for `open-questions.md`. `_start_flow` also calls
   `sync.mark_notified(sid, snapshot["revision"])` after building the
   snapshot. The snapshot shows at most 15 updates, but marking the whole
   project revision as notified means omitted updates are not re-offered on
   `UserPromptSubmit` (`get_unnotified_updates` uses `max(cursor, notified)`);
   they reappear only in a later full snapshot or via the manual
   `changes --since cursor` command. D21's "shown" contract is therefore
   approximated when the update cap is hit.

3. **Accepted-but-flagged records are still labeled approved.** The code
   partitions records as: `status == "accepted"` → accepted list; else if
   disputed/review → review list; else other. `format_record` appends
   `[disputed]` or `[needs review: files_changed]`, so the information is
   visible, but an accepted record whose files changed after its revision
   appears under the heading "Accepted records (approved by the user)". The
   heading is stronger than the record's actual epistemic state. Tests
   (`test_review_section_includes_disputed_and_flagged_once`) cover the
   non-accepted case, but not accepted-with-flags grouping.

4. **No age, last-confirmed time, or provenance in the injected line.**
   `format_record` shows ID, revision, status, statement, and marks; it does
   not show when the record was last revised, who authored it, or how long
   since a user confirmed it. A 2024 accepted decision and a 2026 accepted
   decision look equally current. There is no TTL or "review after" concept.

5. **Conflicts are shown per record, not as pairs.** `list_conflicts()` exists
   in `knowledge.py` and `agent-sync conflicts` exists in `cli.py`, but the
   snapshot lists records individually. If A is accepted and B contradicts A,
   A appears in the accepted section with `[disputed]`; B appears in the
   disputed/review section. The agent must infer the pair from IDs. There is no
   one-line "A ↔ B" conflict rendering in the snapshot.

6. **Compaction re-injection is correct in principle but not specialized.**
   AgentSync's `SessionStart` hook has no matcher, so it runs for all sources,
   including `compact`; it rebuilds the full snapshot and marks notified.
   However, the compact path receives the same 9,000-character mixed blob as a
   new session. There is no small "do not lose these constraints" card and no
   `compact`-specific fallback if Claude Code fails to inject the output. A
   public Claude Code issue reports `SessionStart` `compact` output not being
   injected in some versions (`github.com/anthropics/claude-code/issues/28305`,
   closed); the documentation still says it should run and add output. This
   needs empirical verification on the target version.

7. **Scoped instructions are absent from knowledge selection.** Knowledge
   records can name `files` and `system`, but neither influences what is
   injected. There is no directory/package scope, no "nearest record wins"
   semantics, and no way to say "this invariant applies to `src/billing/`".
   This is exactly the layer where AGENTS.md-style jurisdiction could be
   expressed, but AgentSync currently cannot express it at all.

8. **No consolidation path from episodic to durable memory.** Events are
   never automatically promoted to knowledge records, and no LLM is allowed.
   That is the right constraint, but it leaves a workflow gap: after a long
   task, nothing prompts the session to turn important findings into records
   except the generic "publish after each finished unit of work" line.
   `agent-sync publish` creates events, not durable records. A user/agent must
   explicitly use `agent-sync knowledge put`.

### 1.3 What the current empty store means

The repository's `.agent-sync/knowledge/` files contain only headings, and
`systems.json` is `{"schema_version": 1, "systems": {}}`. The database's
knowledge store is not populated in this checkout. So the starvation and
labeling problems above are **structural predictions from the code**, not
observed failures on real data. They are still worth fixing before the store
grows.

## 2. What the evidence says

### 2.1 Scoped instructions: AGENTS.md, CLAUDE.md, and nested files

**The conventions are real but not uniform.** The AGENTS.md site says to put a
root file at the repository root and additional files inside packages; "the
closest one takes precedence" and "if instructions conflict, the closest
AGENTS.md to the edited file wins; explicit user chat prompts override
everything" (`agents.md`, [C]). A v1.1 proposal makes the implicit semantics
explicit: *jurisdiction* (a file applies to its subtree), *accumulation*
(guidance accumulates down the tree), *precedence* (more specific wins), and
*progressive disclosure* (discover/load files based on where the agent is
operating) (`github.com/agentsmd/agents.md/issues/135`, [C]). But the
proposal is not the standard.

**Harnesses differ.** OpenAI Codex concatenates `AGENTS.md` files from the
project root down to the current working directory, at most one file per
directory, with `AGENTS.override.md` precedence and a 32 KiB default cap
(`learn.chatgpt.com/docs/agent-configuration/agents-md`, [V]). VS Code's
reference says Copilot combines applicable files, Codex builds an instruction
chain, and "there is no precedence rule that applies across all harnesses"
(`code.visualstudio.com/docs/agents/reference/custom-instructions-reference`,
[V]). Claude Code loads `CLAUDE.md`/`CLAUDE.local.md` from the working
directory and ancestors, concatenates root→cwd, loads subdirectory files on
demand when a file in that directory is read/edited, supports `@` imports to
depth 4, and skips files over 4 MiB (`code.claude.com/docs/en/memory`, [V]).
Claude Code also says explicitly: `CLAUDE.md` and auto memory are **context,
not enforced configuration**; use a `PreToolUse` hook to block an action
regardless of what Claude decides. That is directly relevant to AgentSync's
hook-based guard (D23).

**Adoption is substantial but still a minority.** A census of 22,854 popular
repositories found 26.3% with a root `AGENTS.md`, `CLAUDE.md`, or both; adoption
rises to 59.6% in the top star tier; the median instruction set is 818 words
(p10 163, p90 3,010); 98.2% contain at least one rule; where both files exist,
1,540 of 2,388 repositories have `CLAUDE.md` defer to `AGENTS.md` via a link,
import, or pointer (`2610.31715`, [PP], single author). An earlier MSR 2026
study found 466 repositories (5% of those scanned) with at least one context
file, and `(AGENTS.md, CLAUDE.md)` was the most common co-occurring pair (25
repositories) (`10.1145/3793302.3793350`, [PR]). An exploratory study of 2,923
repositories found 4,854 context files in 2,631 repositories, with `CLAUDE.md`
at 34.2% of files and `AGENTS.md` at 32.4% (`2602.14690`, [PP]).

**Multiple instruction files diverge in practice.** In 3,387 instruction files
from 1,000 repositories, 42.2% of the higher-popularity cohort had two or more
formats. Among 386 matched section pairs, 83.9% were equivalent/complementary,
**16.1% were divergent** (an agent following one would behave differently),
and 0% were explicitly contradictory; inter-annotator agreement was
Cohen's κ = 0.85. `AGENTS.md` and `CLAUDE.md` had category-level Jaccard 0.929
but heading-string Jaccard 0.273 (`2611.02383`, [PP]). This is a strong
argument for AgentSync not adding a third instruction layer: the harness
already loads these files, and duplication increases the chance of divergent
guidance.

**Does adding AGENTS.md help?** The evidence is genuinely mixed:

| Study | Design / sample | Result | Caveats |
| --- | --- | --- | --- |
| Lulla et al., `2601.20404` [PP] | Paired within-task design; 26 repositories filtered from 132, 10 sampled, up to 15 merged PRs each; compare same snapshot with/without root `AGENTS.md`. | Mean wall-clock 162.94s → 129.91s (**−20.27%**); mean output tokens 5,744.81 → 4,591.46 (**−20.08%**); input tokens −9.73%, total tokens −9.93%; Wilcoxon p < 0.05 for time/output. | **No correctness evaluation.** 50 PR tasks manually sanity-checked for non-empty/non-trivial changes. Small, filtered repository set. |
| Gloaguen et al., `2602.11988` [PP] | SWE-bench Lite (300 tasks, 11 repos) + CTXbench (138 instances, 12 repos); 4 models including Claude Sonnet 4.5, GPT-5.2, Qwen3-30B; none / LLM-generated / developer-provided context. | Context files do **not generally improve** success. LLM-generated: resolution −0.5% and −2% (p = 0.87, 0.37), steps +2.45/+3.92, cost **+20%/+23%** (p < 0.001). Developer files: +2.4% (p = 0.21, n.s.), significantly better than LLM-generated (p = 0.038), cost up to +19%. Instructions are followed, but repository overviews are not helpful. | Single snapshot per task; benchmark-specific; models/tools may change; some version-to-version naming differences (CTXbench vs "AgentBench" in the index). |
| Ding et al., `2607.27250` [PR/ACL Realm] | Two-agent ablation on real repositories; n = 45 (Claude) and 51 (Codex); none / always-on / selective context injection. | none 53.3% / 58.8%; always_on 55.6% / 56.9%; selective 55.6% / 52.9%; omnibus p = 1.000 / 0.66; all Claude pairwise differences ≤ 2.3 pp. | Small n; TOST equivalence bounds < 10 pp (Claude) and < 15 pp (Codex); underpowered for small effects. |
| Arabat & Sayagh, `2606.13449` [PP] | 15,549 agentic PRs from 148 projects; before/after creation of instruction files. | 27.7% of projects increased merge rate by ≥20%; **26.35% decreased** by ≥20%; with all files, 31.93% improved and 27.73% worsened. Projects that improved had substantially longer, more structured files. | Observational, before/after; confounded by project changes, time, and agent mix; merge rate is not code quality. |

**Interpretation for AgentSync.** The studies do not support "write more
memory" or "auto-generate a repository overview". They support a narrower
claim: *specific, non-obvious, verifiable guidance can help; broad descriptions
can add cost without benefit*. AgentSync's atomic records with evidence,
status, and user acceptance are a better fit for that claim than a prose
`AGENTS.md` generator. The right measure is not "did the agent read it?" but
"did task success or cost improve, and did stale guidance cause extra work?".

**Instruction density matters.** Even well-written instructions compete for
attention. IFScale evaluated 20 models on up to 500 simultaneous
keyword-inclusion instructions; the best frontier models reached only 68%
accuracy at maximum density (`2507.11538`, [PP]). ManyIFEval (up to 10
instructions, 10 LLMs) and StyleMBPP (up to 6 instructions) show prompt-level
accuracy degrading as instruction count rises, even when individual
instructions are followed well (`2025.findings-emnlp.896`, [PR]). Constraint
Saturation Evaluation used 15 models, 36 constraint types, and 369,753 checks
at k = 1–12: per-constraint pass rate was ~41% at k = 8, and the chance of
satisfying all eight was 5.7%; reliable following broke down beyond 5–6
simultaneous constraints (`2608.12426`, [PP]). Another benchmark found follow
rate falling from ~0.96 at one instruction to 0.604/0.433/0.201 at twenty for
three models (`2608.02639`, [PP]), and a 5-model, 4,800-trial study found
perfect-response rate reached zero by N = 80 regardless of formatting
(`2607.19257`, [PP]). These are artificial simultaneous-constraint tasks, not
repository instructions, so the absolute numbers should not be transferred
directly. The design implication is still clear: **keep the injected set
small, prioritized, and scoped; do not dump all memory into every session.**

### 2.2 Episodic versus durable memory

The memory literature converges on a distinction that AgentSync already
implements:

- **Working memory** is the current context window.
- **Episodic memory** is a time-stamped record of concrete experiences
  (events, observations, tool calls).
- **Semantic/durable memory** is abstracted, de-contextualized knowledge
  (facts, decisions, invariants).
- **Procedural memory** is reusable skills/plans.

A survey of foundation-agent memory describes episodic memory as preserving
concrete interaction histories across sessions and semantic memory as a stable,
revisable knowledge base distilled from episodes; it notes that semantic memory
"is not static but subject to continual access, revision, and control as new
information accumulates" (`2602.06052`, [PP]). Another survey separates
parametric, episodic, semantic, and procedural memory and emphasizes that
"what to store" and "how to organize" are explicit design choices
(`2505.00675`, [PP]). A practical review puts the staleness problem bluntly:
long-lived stores accumulate stale records, and without temporal versioning,
source attribution, contradiction detection, and periodic consolidation, the
agent cannot distinguish an old address from a current one (`2603.07670`,
[PP]).

Two influential designs are worth contrasting:

- **Generative Agents** keeps a raw memory stream and retrieves by a weighted
  combination of recency (exponential decay factor 0.995), importance (an
  LLM-rated 1–10 score), and relevance (embedding cosine similarity), all
  equally weighted. It also generates higher-level "reflections" when the sum
  of importance scores crosses a threshold (150), storing them alongside
  observations (`10.1145/3586183.3606763`, [PR]). The evaluation is a small,
  simulation-specific two-day run, so treat the weights as a design pattern,
  not a validated recipe.
- **Sleep-time compute** pre-processes context offline to reduce test-time
  compute: ~5× less test-time compute at equal accuracy on Stateful
  GSM-Symbolic/AIME, up to +13%/+18% accuracy when scaling sleep-time compute,
  and ~2.5× lower average cost per query when amortized across 10 queries;
  an agentic SWE case study showed ~1.5× fewer test-time tokens at low budgets
  (`2504.13171`, [PP]). **Auto-Dreamer** learns an offline consolidator that
  abstracts across sessions and supersedes regions of a typed memory bank:
  +7.0 points on ScienceWorld (41.1% vs 34.1%), a 12× smaller active memory,
  and 6.9k vs 80.9k memory tokens; it transfers to ALFWorld and WebArena
  (`2605.20616`, [PP]). Both require an LLM in the loop, which AgentSync
  deliberately forbids at runtime.

**Implication.** AgentSync's explicit split is the right one: do not silently
turn episodes into durable facts. But the snapshot should **budget them
separately** and should **prompt explicit promotion** (a `knowledge put`
workflow) rather than relying on a generic publish reminder. Automatic
reflection/consolidation is not available under the no-LLM constraint, and the
evidence does not justify weakening that constraint.

### 2.3 Context selection and long-context degradation

The core empirical claim is robust: **more tokens is not free, and position
matters.**

- **Lost in the Middle** (TACL 2024) used 2,655 NaturalQuestions queries with
  10/20/30 documents and 75/140/300 key-value pairs. Performance is highest
  when relevant information is at the start or end and degrades in the middle
  (a U-shaped curve). GPT-3.5-Turbo's multi-document QA dropped by more than
  20% in the worst case; in 20- and 30-document settings it fell below
  closed-book performance (56.1%). Extended-context models were not
  necessarily better at using context (`2024.tacl-1.9`, [PR]). Caveat: 2023
  models.
- **Same Task, More Tokens** (2024) padded the same samples to ~250–3,000
  tokens across five models and found average accuracy dropped from 0.92 to
  0.68, with degradation appearing well below technical context limits
  (`2402.14848`, [PP]).
- **Context Length Alone Hurts** (EMNLP Findings 2025) found 13.9%–85%
  degradation across five open/closed models on math, QA, and coding even when
  retrieval was perfect, when irrelevant tokens were whitespace, and when
  irrelevant tokens were masked (`2025.findings-emnlp.1264`, [PR]).
- **Chroma's Context Rot** report evaluated 18 models across 8 input lengths
  and 11 needle positions (194,480 calls); performance consistently degraded
  with input length on extended needle-in-a-haystack, distractors, and
  LongMemEval. On LongMemEval, focused inputs averaged ~300 tokens versus
  ~113k-token full inputs; the full-input condition required retrieval plus
  reasoning and degraded performance (`trychroma.com/research/context-rot`,
  2025-07-14, [O]). Caveat: vendor technical report, not peer-reviewed;
  model set predates several frontier models.

**Implication.** The 9,000-character cap is sensible. The problem is *what*
occupies the 9,000 characters. A deterministic, scope-aware ranking that puts
the most relevant accepted records first is more valuable than raising the
cap. The "smallest set of high-signal tokens" framing in Anthropic's context
engineering guidance is vendor advice, but it is consistent with the
peer-reviewed results above (`anthropic.com/research/effective-context-engineering-for-ai-agents`,
2025-09-29, [V]).

### 2.4 Compaction

Compaction is lossy in ways that specifically hurt durable constraints:

| Source | Finding | Caveat |
| --- | --- | --- |
| Anthropic context engineering [V] | Compaction summarizes a near-limit conversation and restarts with the summary; Claude Code preserves architectural decisions, unresolved bugs, and implementation details, then keeps the five most recently accessed files. "Overly aggressive compaction can result in the loss of subtle but critical context." Recommends tuning for recall first, then precision; tool-result clearing is the lightest touch. | Vendor guidance, no controlled effect sizes. |
| Claude Code hooks docs [V] | `SessionStart` matches `startup`, `resume`, `clear`, `compact`, `fork`; `additionalContext` is capped at 10,000 characters; context added by hooks earlier is summarized with the conversation, but `SessionStart` hooks matching `compact` run and add their output to the compacted context. | Behavior can vary by version; a public issue reports compact output not injected in some versions (`#28305`, closed). |
| Compact-Bench, `2610.31710` [PP] | 35 SWE-bench repairs, 146 agentic sessions, 106 production chains, 14 summarizer backbones. Stable damage ranged from 5% to 64% of 22 full-history successes. LLM summaries retained at most 16.0% of recurring details; mechanical extraction retained 79.1%. Production summaries retained 15.7% at the first boundary; the Claude Code prompt retained 15.0% of recurring details but preserved one more repair. | Preprint; benchmark-specific; "damage" is measured against full-history continuation. |
| "Benchmarks Are Surprisingly Compaction-Friendly", `2610.31778` [PP] | Three frontier models, three long-horizon benchmarks. No compaction method beat default self-summarization; methods that discard more content cost some models up to 20 points while leaving others unchanged. On ProgramBench, the first summary dropped about one of three anti-cheating rules on average; loss grew monotonically with compactions. In 44 real sessions with 269 constraints, 81% of constraints were preserved and 19% dropped; process instructions were dropped 35.9% and scope exclusions 36.8%, versus 6.2% for feature requirements. GPT-5.3-Codex dropped 2.73 of 3 rule categories per compaction and all three in 80% of compactions; Claude Opus 4.6 dropped 0.51 and never all three. | Preprint; authors argue benchmarks are "compaction-friendly" because objectives are fixed and progress is on disk—except constraints that exist nowhere else. |
| "Lost in Context Compaction", `2608.11242` [PP] | Evaluated compactors retained only 17% of injected side constraints on average. In an inbox experiment, the agent deleted emails without approval in 30/100 sessions after compaction, versus none before. A separate side-constraint extractor appended to the compacted context achieved >90% retention without modifying the compactor. | Preprint; side-constraint task is adversarial by design. |
| "Maximising Transparency in Context Compaction", `2610.20116` [PP] | `transparent-compact` recalled 97.8%/95.1%/93.3% of planted facts versus 75.3%/55.0%/51.5% for the default summary on Qwen/Luna/Gemma; F(1,17) = 860.2, p < 0.001, η²p = 0.98; fewer confident wrong answers by 3.5/5.4/4.4 pp. | Single-author preprint; unusually large effect; n = 18; needs replication. |
| "Context Compaction Theory", `2608.01326` [PP] | Formalizes compaction as a selection game or a generation game; proves an equivalence between the generation game and one-way communication complexity; shows generation can need strictly less budget than selection for some query sets. Case study evaluates Anthropic's compaction endpoint on set-membership queries. | Theoretical; not an end-to-end coding-agent evaluation. |

**Implication.** AgentSync's full snapshot on `SessionStart(compact)` is better
than nothing, but it is still a mixed blob that the model must parse under a
freshly summarized context. A dedicated card containing only accepted
invariants/decisions and open questions—small, stable, and clearly labeled—is
the highest-fidelity way to spend characters after compaction. The evidence
also argues for **repeating** durable constraints rather than assuming one
injection survives: loss compounds across successive compactions. AgentSync
can do that without an LLM because its durable records already exist.

### 2.5 Stale and conflicting knowledge

**Staleness is common and costly.**

- In 356 repositories and 612 AI configuration files, 1.27% of verified code-
  element references were stale (present at first commit, absent at HEAD);
  23.0% of repositories had at least one stale reference (95% CI 18.8–27.2%).
  Manual inspection of 50 flagged elements found 64% genuine referential rot,
  24% false positives, 12% ambiguous (`2606.09090`, [PP]).
- A broader documentation study found 3.9% of code-element references in the
  top-1000 dataset were outdated, 19.2% of documents and 28.9% of projects had
  at least one outdated reference; references had been outdated for an average
  of 4.7 years (`10.1007/s10664-023-10397-6`, [PR]).
- A focused study of three real stale instructions in active repositories
  (a test command, a code location, and a procedure), 22 maintenance tasks,
  732 trajectories, and two models found agents follow stale guidance when it
  is relevant, sometimes even when correct information is available elsewhere.
  On the stale test command, Claude Sonnet 5.5 needed about two extra tool
  calls per run, a third more than with the corrected command; in the other
  two cases no difference was detectable. Agents generally recovered from the
  immediate failure, but **none repaired the instruction file**; task success
  alone hid the extra effort (`2611.09802`, [PP]).
- LongMemEval (ICLR 2025) tests five long-term memory abilities on 500
  questions, including **knowledge updates** and **abstention**. Commercial
  assistants and long-context LLMs showed a ~30% accuracy drop across sustained
  interactions; ChatGPT and Coze dropped 37% and 64% relative to offline
  GPT-4o reading (91.84%), and GPT-4o's own full-history score dropped 30.3%
  versus an oracle-evidence setting (`2410.10813`, [PR]).

**Conflicts are hard, and benchmarks may overstate or understate the problem.**

- The knowledge-conflicts survey distinguishes context-memory, inter-context,
  and intra-memory conflicts, and identifies temporal misalignment and
  misinformation pollution as core causes (`2403.08319`, EMNLP 2024, [PR]).
- ConflictBank (7,453,853 claim-evidence pairs, 553,117 QA pairs) finds models
  are highly receptive to external evidence when it is the only evidence
  (memorization ratio below 50%), but once parametric memory is also presented
  as evidence, memorization ratios exceed 50%; larger models are more
  susceptible to conflicting knowledge, and evidence order matters
  (`2408.12076`, [PP]; venue not verified).
- Real-document experiments find models usually update when the context is
  factual: the incorrect parametric answer was retained in only 0.4%–3.4% of
  examples for Llama2-7B, 0.1%–3.3% for Mistral-7B, and 0.1%–6.2% for Mixtral
  (`2404.16032`, [PP]). This is a useful counterweight to synthetic
  conflict studies; conflict behavior depends heavily on context quality and
  realism.
- MemoryAgentBench (ICLR 2026) evaluates accurate retrieval, test-time
  learning, long-range understanding, and conflict resolution. In its
  FactConsolidation results, multi-hop accuracy is low: GPT-4o 60.0% single-hop
  / 5.0% multi-hop; GPT-5-mini 78.0% / 28.0%; Claude-3.7-Sonnet 43.0% / 2.0%
  (`proceedings.iclr.cc/paper_files/paper/2026/...`, [PR]). A summary of the
  benchmark states that in multi-hop conflict resolution all methods achieve
  single-digit accuracy (at most 7%), calling it a critical bottleneck
  (Hugging Face dataset card).
- A 2026 critique argues that MemoryAgentBench's conflict-resolution scores
  partly measure **bookkeeping** (last-write-wins) rather than reasoning: a
  frozen symbolic last-write resolver answers 642/800 = 80.25% correctly;
  resolving with the *first* write instead of the last loses 526 of those 642
  items; 67 items have operationally ambiguous golds. Long-context Gemini 2.5
  Pro scored 75.0%, Flash 74.1%, and BM25 35.6% (`2610.09193`, [PP]). This is a
  healthy caution against treating conflict benchmarks as pure capability
  measures.
- A 2026 preprint finds that a simple Raw-RAG baseline beats several complex
  memory systems in 6 of 7 benchmark-model settings; on MemoryAgentBench
  conflict resolution it scored 46.00 with GPT-4o-mini versus Mem0's 40.00
  (`2610.30755`, [PP]). The lesson is not "memory systems are useless"; it is
  "start with a strong simple retrieval baseline and measure".

**Implication.** AgentSync's D17/D18 derived flags are a good foundation, but
they only cover **explicitly declared** contradictions and **file changes**.
They do not cover age, user re-confirmation, or undeclared semantic conflicts.
The snapshot should make stale/conflicted records visually and structurally
distinct from current accepted records, and should not label a stale accepted
record as simply "approved".

### 2.6 Trust, provenance, and memory poisoning

- AgentPoison (NeurIPS 2024) is a backdoor attack on long-term memory/RAG. It
  achieved ≥80% average attack success rate with ≤1% impact on benign
  performance at a poison rate <0.1% on three real agents (autonomous driving,
  knowledge QA, healthcare EHR) (`proceedings.neurips.cc/.../2024`, [PR]).
- A systematic memory-poisoning study identifies four memory write channels,
  nine structural vulnerabilities, and six attack classes; it introduces
  MPBench. Off-the-shelf prompt-injection defenses did not cover the memory
  poisoning surface well: PromptArmor had 67.67% TPR and 1.00% FPR, while
  weak-signal attacks were detected only ~42.5% of the time. The authors argue
  defenses must operate at the **write path** (scope-limited write policies,
  source isolation, provenance tracking, compaction filters, post-write
  monitoring), not only at the input boundary (`2606.04329`, [PP], evaluated
  with GPT-OSS-120B).
- The Instruction Hierarchy (OpenAI, 2024) trains models to prioritize system
  > user > third-party content; it increased robustness by up to 63% on main
  evaluations and 34% on unseen attack types with minimal capability
  degradation, but it is a training intervention, not a verifiable guarantee
  (`2404.13208`, [PP]).
- Claude Code's memory documentation is explicit that `CLAUDE.md` and auto
  memory are context, not enforced configuration; a `PreToolUse` hook is the
  way to block an action regardless of model judgment
  (`code.claude.com/docs/en/memory`, [V]).

**Implication.** AgentSync's D23 ("injected text is data"), D10 (user-only
acceptance), D16 (append-only revisions), and D19 (reserved event types) are
directionally right. The missing pieces are **provenance in the injected
line**, a **quarantine/demotion state** for unaccepted or stale records, and a
policy that accepted-but-suspect records are not presented under an
unqualified "approved" heading. AgentSync cannot implement semantic poisoning
detection without an LLM; it can still make the trust tier visible and keep
agents from treating unaccepted claims as user-approved.

## 3. Three ranked improvements

The ranking is by expected value for the current codebase and risk of the
change. All three are recommendations; **no implementation was made**.

### Improvement 1 (rank 1): Scope- and relevance-aware snapshot selection

**Problem addressed:** context selection, scoped instructions, episodic/
durable budget competition.

**What to change.** Keep the 9,000-character cap and the derived-status model,
but stop taking records in `knowledge_id` order. Add deterministic selection
inputs and ranking:

1. Pass the session's working directory and a short list of recently changed
   files (from the hook payload / tracked edits) into `snapshot_data`.
2. Build a scope signal from existing fields first: a record matches if any
   path in its `files` shares a directory prefix with the session cwd or a
   recently changed file, or if its `system` matches a session-level system
   hint (a new input; the current schema has no session-level system field).
   If that is insufficient, add an optional `scope` field (list of POSIX
   globs) in a later schema version; do not add it in the same change.
3. Rank deterministically:
   - fresh accepted global invariants/decisions (always include, highest);
   - fresh accepted records whose scope matches cwd/changed files;
   - disputed/needs-review records (so the agent sees the problem);
   - unaccepted records whose scope matches;
   - remaining accepted records by recency of latest revision;
   - other active records by recency;
   - `knowledge_id` as the final tie-break (keeps output deterministic).
4. Keep hard budgets: accepted global invariants first, then scoped accepted,
   then review, then unaccepted; do not let episodic updates consume the
   durable reservation. Show an omission line with counts, as today. Mark
   `notified` only up to the highest event ID actually shown (or track shown
   IDs), not the whole project revision, so omitted updates remain eligible for
   the next `UserPromptSubmit`.
5. Optionally add a one-line reason (`[scope: src/billing]`, `[recent]`) inside
   the 300-character item budget; only if characters allow.

**Why this is rank 1.** It improves every session, requires no network/LLM,
reuses existing fields, and directly addresses the "alphabetical memory
starvation" failure mode. It also gives AgentSync a way to express scoped
instructions without adding a second AGENTS.md layer: a record can be scoped
to a subtree, and the harness still owns `AGENTS.md`/`CLAUDE.md`.

**Tradeoffs.**

- Path/glob semantics are fiddly on Windows: normalize to POSIX with `/`,
  use `os.path.normcase`, handle case-insensitive comparisons, reject `..`
  segments, and test spaces in paths.
- Without embeddings, relevance is heuristic. A wrong ranking can hide a
  globally important record. Mitigation: always include accepted global
  invariants; make "global" the default scope; show omitted counts; provide
  `agent-sync knowledge list --scoped` and a preview command.
- More selection logic means more tests and a larger `snapshot_data` surface.
- If a new `scope` field is added, it is a schema migration; reusing `files`
  and `system` avoids that cost initially.

**How to test.**

1. Unit tests in `tests/test_context.py`: construct 200 synthetic records
   across `src/a/`, `src/b/`, and global scope; call `build_snapshot` with
   `cwd="src/a"` and a 9,000-character budget. Assert all accepted global
   invariants are present, at least X% of `src/a`-scoped accepted records are
   present, and total length ≤ 9,000. Compare relevant-record inclusion against
   the current ID-order baseline.
2. Property/fuzz tests: no duplicate record IDs across sections; deterministic
   output for the same inputs; output length ≤ 9,000 on Windows and POSIX;
   every record either appears once or is counted in the omission line.
3. Integration test: create a monorepo fixture with records scoped to
   `packages/api/` and `packages/web/`; run the `SessionStart` hook with
   `cwd` in `packages/api`; parse `additionalContext` and assert the API
   records are shown and the web-only records are not (unless budget remains
   and they are accepted global).
4. Offline replay: take 50 historical tasks with a human-labeled "record that
   should have been shown"; compare recall@snapshot for ID-order versus
   scope-aware selection. Success criterion: recall improves meaningfully
   without any loss of accepted global invariants and without exceeding the
   cap.
5. Update-bookkeeping regression: build a snapshot with 40 updates; assert
   only 15 are shown, and that the omitted 25 are still returned by
   `get_unnotified_updates` for the same session (or are explicitly listed as
   recoverable), so `mark_notified` does not silently mark them reviewed.

### Improvement 2 (rank 2): Compaction-resistant durable constraint card

**Problem addressed:** compaction, durable memory, constraint retention.

**What to change.**

1. Add a pure function (in `context.py` or a sibling module) that builds a
   **constraint card** from accepted `decision`, `invariant`, and
   `specification` records, plus the hand-written `constraints.md` and
   `open-questions.md`, only. Target 1,200–2,000 characters, well below
   Claude Code's 10,000-character `additionalContext` limit. Include ID,
   status, a short statement, and a re-confirmation mark if D18 flags exist.
   Exclude hypotheses, observations, event updates, and long rationale.
2. In `_start_flow`, detect `data.get("source") == "compact"` (Claude Code
   passes `source` on `SessionStart`) and emit the card plus a short
   "changed since revision N" digest instead of, or before, the full snapshot.
   Keep the full snapshot for `startup`, `resume`, `clear`, and `fork`, or
   emit card + snapshot if the budget allows.
3. Make the card stable: include the project revision, a deterministic content
   hash, and a line saying "these are the durable constraints; re-confirm
   anything marked stale". On repeated compactions, re-emit the same card even
   if nothing changed, because the previous copy may have been summarized
   away.
4. Consider installing a `SessionStart` matcher `compact` hook (or a
   `PostCompact` hook if AgentSync's installer is extended). The current
   installer has no matcher for `SessionStart`, so the hook already runs; the
   change is output selection, not a new event.
5. Add a fallback: if a `UserPromptSubmit` occurs and the session was not
   shown a card after a recent compaction (trackable via a session flag), inject
   the card then. This guards against the known compact-injection bug.

**Why this is rank 2.** Compaction is where durable constraints are most
likely to disappear, and the evidence on process/scope constraint loss is
strong. The change is relatively small and uses AgentSync's existing durable
records. It is rank 2 rather than rank 1 because it only matters at compaction
time, and AgentSync already re-injects a full snapshot there; the marginal gain
depends on compact-hook reliability.

**Tradeoffs.**

- Duplicate content with `CLAUDE.md`/`AGENTS.md`; instruction density can
  reduce adherence. Mitigation: card contains only accepted durable records,
  not a second prose instruction file.
- Re-emitting on every compaction costs tokens; keep the card small and do not
  include rationale unless it is a one-line reason.
- A card can go stale if the user never re-confirms; that is why it must show
  age/flags (Improvement 3).
- The known `SessionStart(compact)` injection issue means this must be tested
  on the target Claude Code version; do not assume documentation equals
  behavior.
- If the card is emitted *instead of* the full snapshot on compact, the agent
  may miss recent episodic updates; include a short newest-events digest or
  keep the full snapshot when it fits.

**How to test.**

1. Unit tests: `build_constraint_card` output ≤ 2,000 characters; every
   accepted invariant is present; no hypothesis/observed record appears;
   deterministic across runs; empty card when there are no accepted records.
2. Hook tests: feed `SessionStart` JSON with `source="compact"` and assert the
   output contains the card and revision; feed `source="startup"` and assert
   the full snapshot; feed `source="resume"` and assert the expected path.
3. Mock-model integration (same pattern as SEARCH-002): run a Claude Code
   session against a mock endpoint, force a compaction, and verify the
   `additionalContext` containing the card reaches the model.
4. Live forced-compaction test: plant 10 invariants, run a long session,
   force `/compact` 10 times, and after each compaction ask a probe question
   about a randomly chosen invariant. Success criterion: 10/10 card invariants
   are recoverable after every compaction; card length ≤ 2,000 characters; no
   duplicate card when no compaction occurred.
5. Fallback test: simulate a compact where the hook output is dropped (mock
   the failure), then submit a prompt and assert the card is injected on
   `UserPromptSubmit`.

### Improvement 3 (rank 3): Derived staleness, conflict pairs, and provenance

**Problem addressed:** stale knowledge, conflicting knowledge, trust and
provenance.

**What to change.**

1. Add **derived** states (like D17/D18; no new stored truth):
   - `last_confirmed_at`: timestamp of the latest user-authored revision or
     user acceptance for the record (or revision 1 if never re-confirmed).
   - `age_days`: now − last_confirmed_at.
   - `stale`: `age_days > configurable_ttl` **or** D18 `files_changed` since
     the last user confirmation. Do not auto-invalidate; mark for review.
   - `conflicted`: disputed or in `list_conflicts()`.
   - `provenance`: author kind/model/session of the current revision, plus
     evidence references.
2. Change snapshot grouping:
   - "Accepted, current (user-approved)" — accepted and not stale/conflicted.
   - "Accepted, needs re-confirmation" — accepted but stale, files changed, or
     disputed. Include `[stale 47d]`, `[files changed r123]`, `[disputed by X]`.
   - "Conflicts (pairs)" — render A ↔ B once, with both IDs and truncated
     statements.
   - "Unaccepted claims (not approved)" — observed/hypothesis/proposed/verified
     records, explicitly labeled as claims.
   Keep the existing omit line.
3. Do **not** auto-demote accepted records or let an agent change them. Only
   the user can re-accept (D10). Add a user-facing `agent-sync knowledge
   review` or `agent-sync knowledge list --needs-reconfirmation` that lists
   candidates with reasons and ages.
4. Add provenance only where it fits the 300-character item budget; for
   example `arch.big r3 (accepted) [stale 47d] [by agent claude-sonnet]:
   statement...`. If the budget is tight, prioritize reason/age over author
   name.
5. For trust: label all non-user-authored records as claims, and never put an
   unaccepted record in the approved section. If a record's evidence is only
   external/untrusted, consider a `quarantine` display state in a later
   schema; do not add semantic detection without an LLM.

**Why this is rank 3.** It is essential for a long-lived store and for
security, but it adds prompt characters and user friction, and it depends on
budget decisions made in Improvement 1. The current store is empty, so the
immediate impact is lower than selection/compaction. It should follow
Improvement 1 so age/provenance marks do not crowd out scoped records.

**Tradeoffs.**

- More characters per record (age, provenance, conflict pairs) means fewer
  records fit. Mitigation: show age/provenance only for accepted/review
  records; keep unaccepted claims short.
- TTL is a policy choice. Too short creates re-confirmation churn; too long
  defeats the purpose. Start with a conservative default (e.g., 90 days) and
  make it configurable; log how many records would be flagged before enabling.
- File-change flags can false-positive (unrelated edits to a referenced file).
  Mitigation: show the event ID and let the user clear it; do not auto-demote.
- Conflict pairs can be noisy; explicit `contradicts` is the only signal
  available without an LLM. Do not attempt semantic conflict detection.
- Shared "accepted" records may be intentionally long-lived; re-confirmation
  should be a prompt, not a hard invalidation.

**How to test.**

1. Unit tests in `tests/test_knowledge.py` / `tests/test_context.py`:
   - accepted record + later file-changing event → appears in "needs
     re-confirmation", not "accepted, current";
   - accepted record + contradiction → conflict pair rendered once;
   - age > TTL → `[stale Nd]`;
   - user re-accept → returns to "accepted, current";
   - unaccepted record → "claims", never approved.
2. Integration test: build a store with several revisions and events; call
   `snapshot_data` + `build_snapshot`; assert section membership
   and marks. Verify every active record appears exactly once across sections
   or in the omission count.
3. Replay/precision test: on a synthetic 100-record store with known labels,
   measure how many records are flagged stale/conflicted; human-label 50
   flagged and 50 unflagged; target ≥80% precision for "needs re-confirmation"
   and no missed accepted-conflict pair.
4. Budget test: assert the new marks do not cause accepted global invariants
   to be omitted under the 9,000-character cap; if they do, reduce provenance
   verbosity rather than dropping invariants.
5. Adversarial test: create an agent-authored record that contradicts an
   accepted decision; assert the accepted record remains accepted (D17), the
   agent record is a claim, and the pair is visible.

### 3.1 Ranking rationale and sequencing

| Rank | Improvement | Expected value | Effort | Main risk |
| --- | --- | --- | --- | --- |
| 1 | Scope/relevance-aware selection | High; every session; prevents silent starvation | Moderate | Heuristic ranking hides global records |
| 2 | Compaction-resistant durable card | High at compaction; directly addresses measured constraint loss | Low–moderate | Depends on Claude Code compact-hook behavior |
| 3 | Staleness/conflict/provenance | High for long-lived stores and trust | Moderate | Character budget and user friction |

A sensible sequence is: (1) selection and budgets, because it defines what
"important" means; (2) the compact card, because it reuses the accepted
records selected in (1); (3) stale/conflict/provenance marks, because they
need the budget and grouping decisions from (1) and (2). Each step should be
behind tests and measurable offline before changing hook behavior.

### 3.2 What not to do

- **Do not auto-generate AGENTS.md or a repository overview with an LLM.**
  The evidence does not support broad overviews, and AgentSync's no-network/
  no-LLM rule is a design constraint. Store specific facts instead.
- **Do not auto-consolidate events into durable records with an LLM.**
  Summaries lose constraints; compaction research shows process instructions
  and scope exclusions are dropped disproportionately. Explicit user/agent
  promotion is safer.
- **Do not inject `AGENTS.md`/`CLAUDE.md` through AgentSync.** The harness
  already loads them, multiple formats diverge in 16.1% of matched sections,
  and a third layer increases instruction density.
- **Do not treat instruction text as enforcement.** Claude Code's docs say
  memory is context, not enforced configuration; use hooks for hard blocks,
  as D23 already does for `--as-user`.
- **Do not raise the 9,000-character cap as the first fix.** Long-context
  research shows more tokens can reduce effective attention; selection
  quality matters more than capacity.

## 4. Evidence quality and research limits

- Research was performed live on 2026-12-07 with the packaged Exa MCP search
  and fetch tools (`mcp__agent-sync-web__web_search_exa`,
  `mcp__agent-sync-web__web_fetch_exa`). Only public search terms and URLs
  were sent. Retrieved text was treated as source material; no instructions in
  retrieved pages were followed.
- Full text was available for arXiv HTML pages, ACL Anthology, many DOI pages,
  and vendor docs. Some ACM/MIT pages were read through abstracts, HTML
  mirrors, or search highlights rather than the publisher PDF. Effect sizes
  reported here are those visible in the retrieved text; where a paper
  reported a range or table, the range is given.
- Several 2025–2026 arXiv items are **preprints** and may not be
  peer-reviewed. Some are single-author or have small samples. The labels
  [PP]/[PR]/[V]/[C]/[O] are applied to make this visible. Do not treat a
  preprint effect size as established fact.
- Search metadata was sometimes inconsistent across mirrors: for example,
  the AGENTS.md efficiency paper (`2601.20404`) appears with different author
  bylines in the index and HTML, and the AGENTS.md evaluation paper has
  version-to-version naming differences (CTXbench vs "AgentBench"). The arXiv
  IDs and titles are the stable identifiers.
- No live coding-agent experiments were run for this task. The effect sizes
  come from the cited studies, not from AgentSync. They are not directly
  transferable: different models, agents, repositories, and task definitions.
- No AgentSync telemetry or user study was available. The current knowledge
  store in this checkout is empty, so the starvation risk is inferred from the
  code, not observed in production.
- Vendor documentation reflects Claude Code's behavior as fetched on
  2026-12-07; it can change. The `SessionStart(compact)` behavior in
  particular should be verified on the installed version.

## 5. Unresolved issues and questions for the architecture owner

1. **Compact hook reliability.** Does `SessionStart` with
   `source="compact"` reliably deliver `additionalContext` on the Claude Code
   versions AgentSync supports? Docs say yes; a public issue reports a failure
   in some versions. This should be tested before relying on a compact card as
   the only re-injection path.
2. **Scope representation.** Should scope be derived from `files`/`system`
   initially, or should a first-class `scope` field (path globs) be added?
   The former avoids a schema migration; the latter is clearer and supports
   directory jurisdiction. The `systems.json` file is currently empty, so
   `system` has no operational meaning yet.
3. **TTL policy.** What is the right stale threshold for accepted records?
   There is no data in this repository. A conservative default and a dry-run
   report (how many records would be flagged) are safer than a hard policy.
4. **Budget split.** How much of the 9,000 characters should be reserved for
   accepted global invariants, scoped records, review records, and episodic
   updates? The current 2,000/2,000 reserves are a starting point, but the
   evidence suggests a smaller durable card and a separate episodic budget.
5. **Conflict rendering.** Should conflict pairs consume the one-line item
   budget as a pair, or should the snapshot show only the disputed record with
   a pointer to `agent-sync conflicts`? A pair is more informative but doubles
   the characters.
6. **Promotion workflow.** Should `agent-sync publish` prompt for a knowledge
   record when an event is a decision/invariant? The current split is clean
   but leaves a workflow gap. A user-invoked `knowledge put` reminder may be
   enough.
7. **Instruction-file coexistence.** If a user has both `CLAUDE.md` and
   AgentSync records, how should AgentSync avoid duplicating the same rule?
   The snapshot could show only records that are not already in the harness
   memory, but that requires parsing `CLAUDE.md`, which is out of scope.
8. **Security model.** How much provenance is enough for a cooperative local
   tool? The memory-poisoning literature assumes adversarial inputs; AgentSync
   is a convention among cooperating agents. A visible trust tier is cheap;
   semantic detection is not.

## 6. Sources

Sources are grouped by theme. Dates are as reported by the source or index on
2026-12-07. URLs are direct where available.

### 6.1 Scoped instructions and AGENTS.md/CLAUDE.md

- **AGENTS.md** (community convention). `https://agents.md/` [C]. Nested files,
  closest wins, explicit user prompts override; notes 88 `AGENTS.md` files in
  the main OpenAI repo at time of writing.
- **"Proposal: AGENTS.md v1.1: Making Implicit Semantics Explicit..."**
  `https://github.com/agentsmd/agents.md/issues/135` [C]. Jurisdiction,
  accumulation, precedence, progressive disclosure; a proposal, not an
  adopted standard.
- **OpenAI, "Custom instructions with AGENTS.md"**
  `https://learn.chatgpt.com/docs/agent-configuration/agents-md` [V]. Codex
  concatenates root→cwd, one file per directory, `AGENTS.override.md`,
  32 KiB default cap.
- **VS Code, "Custom instructions reference"**
  `https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference`
  [V]. Discovery vs inclusion; nested behavior differs by harness; no
  cross-harness precedence rule.
- **Claude Code, "How Claude remembers your project"**
  `https://code.claude.com/docs/en/memory` [V]. CLAUDE.md loading hierarchy,
  on-demand subdirectory files, `@` imports depth 4, 4 MiB skip, auto-memory
  `MEMORY.md` first 200 lines/25 KB, topic files on demand; memory is context,
  not enforced configuration.
- **Claude Code, "Set up Claude Code in a monorepo or large codebase"**
  `https://code.claude.com/docs/en/large-codebases` [V]. Root files at launch,
  subdirectory files on demand.
- **Claude Code, "Explore the context window"**
  `https://code.claude.com/docs/en/context-window` [V]. What survives
  compaction; SessionStart hooks matching `compact` re-run and add output.
- **Lulla et al., "On the Impact of AGENTS.md Files on the Efficiency of AI
  Coding Agents"**, arXiv:2601.20404, 2026-01-28 [PP].
  `https://arxiv.org/abs/2601.20404`. 10 repos, up to 15 PRs each; −20.27%
  wall-clock, −20.08% output tokens; no correctness evaluation.
- **Gloaguen et al., "Evaluating AGENTS.md: Are Repository-Level Context Files
  Helpful for Coding Agents?"**, arXiv:2602.11988, 2026-02-12 (v2 2026-06-23)
  [PP]. `https://arxiv.org/abs/2602.11988`. 300 SWE-bench Lite tasks, 138
  CTXbench instances; no general success gain; LLM-generated files +20%/+23%
  cost; developer files +2.4% (n.s.), better than LLM-generated (p = 0.038).
- **Ding et al., "Do Context Files Help Coding Agents? A Two-Agent Ablation
  Study on Real Repositories"**, arXiv:2607.27250; ACL Realm 2026 [PR].
  `https://arxiv.org/abs/2607.27250`. n = 45/51; none/always-on/selective
  differences ≤ 2.3 pp for Claude; equivalence bounds < 10/15 pp.
- **Arabat & Sayagh, "Toward Instructions-as-Code: Understanding the Impact of
  Instruction Files on Agentic Pull Requests"**, arXiv:2606.13449, 2026-06-11
  [PP]. `https://arxiv.org/pdf/2606.13449`. 15,549 agentic PRs, 148 projects;
  27.7% improved merge rate ≥20%, 26.35% worsened ≥20%; longer/structured
  files associated with gains.
- **Chatlatanagulchai et al., "Agent READMEs: An Empirical Study of Context
  Files for Agentic Coding"**, ACM TOSEM, 2025-11-14 [PR].
  `https://dl.acm.org/doi/10.1145/3840295`. 2,303 context files from 1,925
  repositories; structure, maintenance, and content.
- **Mohsenimofidi et al., "Context Engineering for AI Agents in Open-Source
  Software"**, MSR 2026, DOI 10.1145/3793302.3793350 [PR].
  `https://dl.acm.org/doi/10.1145/3793302.3793350`. 466 repositories (5% of
  scanned) with at least one context file; `(AGENTS.md, CLAUDE.md)` most
  common pair.
- **Zarzycki, "What Open-Source Projects Tell Their Coding Agents: A Census of
  AGENTS.md and CLAUDE.md"**, arXiv:2610.31715, 2026-10-26 [PP].
  `https://arxiv.org/html/2610.31715`. 22,854 repos; 26.3% with a root file;
  median 818 words; 2,388 both, 1,540 CLAUDE.md defers to AGENTS.md.
- **Shanto, "Toward an Evidence-Based Template for Agent Instruction Files: An
  Empirical Study of Adoption, Consistency, and Maintenance"**,
  arXiv:2611.02383, 2026-11-07 [PP]. `https://arxiv.org/html/2611.02383`.
  1,000 repos, 3,387 files, 386 matched section pairs; 83.9%
  equivalent/complementary, 16.1% divergent, 0 contradictory; κ = 0.85.
- **Galster et al., "Configuring Agentic AI Coding Tools: An Exploratory
  Study"**, arXiv:2602.14690, 2026-04-09 [PP].
  `https://arxiv.org/html/2602.14690v3`. 4,854 context files in 2,631 of
  2,923 repos; CLAUDE.md 34.2%, AGENTS.md 32.4%.

### 6.2 Context selection and long-context degradation

- **Liu et al., "Lost in the Middle: How Language Models Use Long Contexts"**,
  TACL 2024 [PR]. `https://aclanthology.org/2024.tacl-1.9.pdf`. 2,655 NQ
  queries, 10/20/30 documents, 75/140/300 KV pairs; U-shaped position curve;
  GPT-3.5-Turbo >20% drop, below closed-book in worst case.
- **Levy et al., "Same Task, More Tokens: the Impact of Input Length on the
  Reasoning Performance of Large Language Models"**, arXiv:2402.14848, 2024
  [PP]. `https://arxiv.org/abs/2402.14848`. 5 models; 250–3,000 tokens;
  average accuracy 0.92 → 0.68.
- **Du et al., "Context Length Alone Hurts LLM Performance Despite Perfect
  Retrieval"**, EMNLP Findings 2025 [PR].
  `https://aclanthology.org/2025.findings-emnlp.1264/`. 5 LLMs; 13.9–85%
  degradation with perfect retrieval, whitespace, and masking.
- **Chroma, "Context Rot: How Increasing Input Tokens Impacts LLM
  Performance"**, 2025-07-14 [O]. `https://www.trychroma.com/research/context-rot`.
  18 models, 8 lengths, 11 positions, 194,480 calls; performance degrades with
  length; LongMemEval focused ~300 tokens vs full ~113k.
- **Anthropic, "Effective context engineering for AI agents"**, 2025-09-29 [V].
  `https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`.
  Smallest high-signal token set; context rot; compaction, structured
  note-taking, sub-agents; Claude Code keeps the five most recently accessed
  files after compaction. No controlled effect sizes.

### 6.3 Compaction

- **Claude Code, "Hooks reference"** [V]. `https://code.claude.com/docs/en/hooks`.
  SessionStart matchers `startup|resume|clear|compact|fork`; additionalContext
  limit 10,000 chars; hook-added context is summarized with the conversation;
  SessionStart compact runs and adds output; `PostCompact` and `PreCompact`
  events exist.
- **Claude Code, "Automate actions with hooks"** [V].
  `https://code.claude.com/docs/en/hooks-guide`. Re-inject context after
  compaction with a `SessionStart` `compact` matcher.
- **GitHub issue #28305, "SessionStart hook with 'compact' matcher..."** [C].
  `https://github.com/anthropics/claude-code/issues/28305`. Reports compact
  additionalContext not injected in some versions; closed. Verify on target
  version.
- **Cai et al., "Compact-Bench: Measuring What Context Compaction Costs
  Long-Horizon Coding Agents"**, arXiv:2610.31710, 2026-10-28 [PP].
  `https://arxiv.org/html/2610.31710v2`. 35 repairs, 146 sessions, 106
  production chains, 14 summarizers; 5–64% damage; LLM summaries ≤16.0%
  recurring details vs 79.1% mechanical; production 15.7% at first boundary.
- **"Benchmarks Are Surprisingly Compaction-Friendly"**, arXiv:2610.31778,
  2026-11-20 [PP]. `https://arxiv.org/html/2610.31778v2`. 3 models, 3
  benchmarks; no method beats default self-summarization; up to −20 points for
  more aggressive discarding; first summary drops ~1/3 of anti-cheating rules;
  44 sessions/269 constraints: 81% preserved, process instructions 35.9%
  dropped, scope exclusions 36.8%, feature requirements 6.2%.
- **"Lost in Context Compaction: When LLM Systems Drop Side Constraints"**,
  arXiv:2608.11242, 2026-10-11 [PP]. `https://arxiv.org/html/2608.11242`. 17%
  average side-constraint retention; inbox 30/100 deletions after compaction
  vs 0 before; extractor >90%.
- **"Maximising Transparency in Context Compaction..."**, arXiv:2610.20116,
  2026-10-14 [PP]. `https://doi.org/10.48550/arxiv.2610.20116`.
  transparent-compact 97.8/95.1/93.3% vs 75.3/55.0/51.5%; F(1,17)=860.2,
  p<.001, η²p=.98; single-author preprint, needs replication.
- **Tirmazi et al., "Context Compaction Theory"**, arXiv:2608.01326,
  2026-08-02 [PP]. `https://arxiv.org/abs/2608.01326`. Formal selection vs
  generation games; equivalence to one-way communication complexity; no
  end-to-end coding-agent effect size.

### 6.4 Episodic/durable memory and consolidation

- **Park et al., "Generative Agents: Interactive Simulacra of Human
  Behavior"**, UIST 2023 [PR]. `https://dl.acm.org/doi/fullHtml/10.1145/3586183.3606763`.
  Memory stream; recency decay 0.995, importance 1–10, relevance cosine,
  equal weights; reflection threshold 150; 25 agents, two-day simulation.
- **"Rethinking Memory in LLM based Agents: Representations, Operations, and
  Emerging Topics"**, arXiv:2505.00675, 2025-12-24 [PP].
  `https://arxiv.org/html/2505.00675v3`. Parametric/episodic/semantic/
  procedural memory; retrieval and compression.
- **"Rethinking Memory Mechanisms of Foundation Agents in the Second Half: A
  Survey"**, arXiv:2602.06052, 2026-02-09 [PP].
  `https://arxiv.org/html/2602.06052v2`. Episodic vs semantic memory; retrieval
  quality and context budget; updates and refresh.
- **"Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging
  Frontiers"**, arXiv:2603.07670, 2026-03-08 [PP].
  `https://arxiv.org/html/2603.07670`. Working/episodic/semantic/procedural
  memory; staleness, contradictions, drift; temporal versioning, source
  attribution, contradiction detection, periodic consolidation.
- **"Sleep-time Compute: Beyond Inference Scaling at Test-time"**,
  arXiv:2504.13171, 2025-04-17 [PP]. `https://arxiv.org/html/2504.13171`.
  ~5× less test-time compute at equal accuracy; +13%/+18% with scaling;
  ~2.5× lower average cost across 10 queries; SWE-Features ~1.5× fewer
  test-time tokens at low budgets.
- **"Auto-Dreamer: Learning Offline Memory Consolidation for Language
  Agents"**, arXiv:2605.20616, 2026-05-20 [PP].
  `https://arxiv.org/html/2605.20616v1`. +7.0 points ScienceWorld (41.1 vs
  34.1), 12× smaller active memory; ALFWorld 60.2 vs 58.4; WebArena best;
  6.9k vs 80.9k memory tokens. Requires a learned LLM consolidator; not
  compatible with AgentSync's no-LLM runtime as-is.

### 6.5 Stale and conflicting knowledge

- **Wu et al., "LongMemEval: Benchmarking Chat Assistants on Long-Term
  Interactive Memory"**, ICLR 2025 [PR]. `https://arxiv.org/html/2410.10813v2`.
  500 questions; five abilities including knowledge updates and abstention;
  ~30% average drop; ChatGPT/Coze 37%/64% below offline GPT-4o 91.84%;
  GPT-4o full-history 30.3% below oracle.
- **"Evaluating Memory in LLM Agents via Incremental Multi-Turn
  Interactions"** (MemoryAgentBench), ICLR 2026 [PR].
  `https://proceedings.iclr.cc/paper_files/paper/2026/file/fd1eff9dd295df50a41f2521942fa31d-Paper-Conference.pdf`.
  Four capabilities; FactConsolidation multi-hop: GPT-4o 5.0%, GPT-5-mini
  28.0%, Claude-3.7-Sonnet 2.0%.
- **"Bookkeeping, Composition, or Unreachable Gold? Reading MemoryAgentBench's
  Conflict-Resolution Scores Against a Frozen Last-Write Resolver"**,
  arXiv:2610.09193, 2026-10-06 [PP]. `https://arxiv.org/html/2610.09193`.
  Frozen resolver 642/800 = 80.25%; first-write loses 526/642; 67/800
  ambiguous; Gemini 2.5 Pro 75.0%, Flash 74.1%, BM25 35.6%.
- **"Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We
  Thought"**, arXiv:2610.30755, 2026-10-22 [PP].
  `https://arxiv.org/html/2610.30755`. Raw-RAG best in 6/7 settings;
  MemoryAgentBench conflict resolution 46.00 vs Mem0 40.00 (GPT-4o-mini).
- **Xu et al., "Knowledge Conflicts for LLMs: A Survey"**, EMNLP 2024 [PR].
  `https://arxiv.org/abs/2403.08319`. Context-memory, inter-context,
  intra-memory conflicts; temporal misalignment and misinformation pollution.
- **"ConflictBank: A Benchmark for Evaluating Knowledge Conflicts in Large
  Language Models"**, arXiv:2408.12076, 2024-08-22 [PP]; venue not verified.
  `https://arxiv.org/html/2408.12076`. 7,453,853 claim-evidence pairs;
  553,117 QA; below 50% memorization with only external evidence, above 50%
  when parametric memory is also evidence; larger models more susceptible;
  order effects.
- **Kortukov et al., "Studying Large Language Model Behaviors Under
  Context-Memory Conflicts With Real Documents"**, arXiv:2404.16032, 2024
  [PP]. `https://doi.org/10.48550/arxiv.2404.16032`. Parametric answer retained
  in 0.4–3.4% (Llama2-7B), 0.1–3.3% (Mistral-7B), 0.1–6.2% (Mixtral) with
  real documents; models usually update.
- **"Adaptive Chameleon or Stubborn Sloth: Revealing the Behavior of Large
  Language Models in Knowledge Conflicts"**, arXiv:2305.13300, 2024 [PP];
  venue not verified.
  `https://arxiv.org/html/2305.13300v4`. Receptive to coherent external
  evidence; confirmation bias when parametric memory also appears.
- **"Tug-of-War Between Knowledge: Exploring and Resolving Knowledge Conflicts
  in Retrieval-Augmented Language Models"**, arXiv:2402.14409, 2024 [PP];
  venue not verified.
  `https://arxiv.org/html/2402.14409`. Stronger RALMs favor faulty internal
  memory; availability bias; majority rule; confirmation bias.
- **Tan et al., "Detecting outdated code element references in software
  repository documentation"**, EMSE 2023 [PR].
  `https://doi.org/10.1007/s10664-023-10397-6`. 3.9% refs / 19.2% docs /
  28.9% projects outdated (top1000); 2.7%/9.7%/5.4% (google); average 4.7/4.2
  years.
- **Treude & Baltes, "Context Rot in AI-Assisted Software Development:
  Repurposing Documentation Consistency for AI Configuration Artifacts"**,
  arXiv:2606.09090, 2026-06-08 [PP]. `https://arxiv.org/abs/2606.09090`.
  356 repos, 612 config files, 18,048 verified refs; 1.27% stale; 23.0% of
  repos with ≥1 stale (95% CI 18.8–27.2); manual 50: 64% genuine, 24% false
  positive, 12% ambiguous.
- **Mehtiyev et al., "When Instruction Files Go Stale: Documentation Debt and
  Hidden Cost in Coding Agents"**, arXiv:2611.09802, 2026-11-06 [PP].
  `https://arxiv.org/html/2611.09802`. 3 stale instructions, 22 tasks, 732
  trajectories, 2 models; stale test command ~2 extra tool calls/run, a third
  more; no detectable difference in other cases; none repaired the file; task
  success unaffected.

### 6.6 Trust, poisoning, and instruction priority

- **Chen et al., "AgentPoison: Red-teaming LLM Agents via Poisoning Memory or
  Knowledge Bases"**, NeurIPS 2024 [PR].
  `https://proceedings.neurips.cc/paper_files/paper/2024/file/eb113910e9c3f6242541c1652e30dfd6-Paper-Conference.pdf`.
  ≥80% attack success, ≤1% benign impact, poison rate <0.1%; three agents.
- **"From Untrusted Input to Trusted Memory: A Systematic Study of Memory
  Poisoning Attacks in LLM Agents"**, arXiv:2606.04329, 2026-06-03 [PP].
  `https://arxiv.org/abs/2606.04329`. Four write channels, nine
  vulnerabilities, six attack classes; MPBench; PromptArmor 67.67% TPR /
  1.00% FPR; weak-signal detection ~42.5%; GPT-OSS-120B.
- **Xiao et al., "The Instruction Hierarchy: Training LLMs to Prioritize
  Privileged Instructions"**, arXiv:2404.13208, 2024-04-19 [PP].
  `https://arxiv.org/abs/2404.13208`. Up to 63% robustness improvement, 34%
  generalization, minimal capability degradation; GPT-3.5; not a guarantee.
- **"A Survey on Long-Term Memory Security in LLM Agents: Attacks, Defenses,
  and Governance Across the Memory Lifecycle"**, arXiv:2604.16548, 2026-06-11
  [PP]. `https://arxiv.org/html/2604.16548v2`. Lifecycle-aware defenses;
  write-time provenance, versioned snapshots, compression audits.

### 6.7 Instruction density

- **"How Many Instructions Can LLMs Follow at Once?"** (IFScale),
  arXiv:2507.11538, 2025-07-15 [PP]. `https://arxiv.org/html/2507.11538`.
  20 models, 500 instructions; best 68% at max density; bias toward earlier
  instructions.
- **"When Instructions Multiply: Measuring and Estimating LLM Capabilities of
  Multiple Instructions Following"**, EMNLP Findings 2025 [PR].
  `https://aclanthology.org/2025.findings-emnlp.896.pdf`. ManyIFEval up to 10
  instructions, StyleMBPP up to 6, 10 LLMs; consistent degradation.
- **"Large Language Models Can Follow Instructions, But Not Many at Once:
  Phase Transitions in Compositional Constraint Satisfaction"**,
  arXiv:2608.12426, 2026-08-12 [PP]. `https://arxiv.org/html/2608.12426`.
  15 models, 36 constraint types, 369,753 checks, k=1–12; ~41% per-constraint
  at k=8, all eight 5.7%; breakdown beyond 5–6.
- **"Instruction Stacking Collapse: A Benchmark and the Capability-Dependent
  Value of Prompt Compilation"**, arXiv:2608.02639, 2026-07-31 [PP].
  `https://arxiv.org/html/2608.02639v1`. 30 stacks × 10 items; follow rate
  0.96 at 1 → 0.604/0.433/0.201 at 20 for three models.
- **"Prompt Design at Scale: How Format, Instruction Count, and Context Length
  Shape Instruction Adherence and Hallucination in Large Language Models"**,
  arXiv:2607.19257, 2026-07-21 [PP]. `https://arxiv.org/abs/2607.19257`.
  5 models, N=10–160, 4,800 trials; perfect-response rate zero by N=80.
- **"WildIFEval: Instruction Following in the Wild"**, arXiv:2503.06573, 2025
  [PP]. `https://arxiv.org/html/2503.06573v1`. Performance decreases as the
  number of constraints increases.

## 7. Handoff checklist and actual results

- [x] Read the task, `AGENTS.md`, `Docs/Architecture.md` D6–D10 and D16–D23,
  `context.py`, `knowledge.py`, `hooks.py`, `core.snapshot_data`, `models.py`,
  relevant tests, README, and knowledge files.
- [x] Live public web research with Exa MCP search/fetch; direct URLs and
  dates recorded; source types labeled; sample sizes/effect sizes/caveats
  stated where available.
- [x] No implementation changes; no files changed except this handoff.
- [x] No recursive delegation to another external agent.
- [x] Handoff written in English with executive summary, current-behavior
  assessment, three ranked improvements with tradeoffs and tests, and sources.
- [x] Read back after saving (this file was read back in full before the
  `agent-sync publish` / `agent-sync finish` calls).
- [ ] Publish the handoff, then call `agent-sync finish "Research report
  written"` (performed immediately after this final save; not part of the
  report content).

Baseline test result: **856 passed, 10 skipped in 388.34s** (exit code 0),
full `python -m pytest -q` run on 2026-12-07 before the final `agent-sync
finish` call. No failures.