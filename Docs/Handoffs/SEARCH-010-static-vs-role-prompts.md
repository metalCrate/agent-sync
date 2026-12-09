# SEARCH-010 handoff: Static vs. role-specific prompts, caching, and tier adaptation

Task: `Docs/Tasks/SEARCH-010-static-vs-role-prompts.md`
Date: 2026-12-09
Status: complete (research only)
Changed files: `Docs/Handoffs/SEARCH-010-static-vs-role-prompts.md` (new). No source,
test, configuration, skill, architecture, task, README, or other existing file was
modified.
Tests: none required by the task. The checks actually performed are in section 9.
Web access: AgentSync's Exa MCP search and fetch worked throughout; no permission
denials and no failed lookups. Pages without a visible publication date are marked
with the access date, 2026-12-09.

Source labels used below:

- **[E]** empirical study: peer-reviewed paper or conference proceedings.
- **[PP]** preprint: not known to be peer-reviewed; effect sizes are provisional.
- **[V]** vendor documentation or vendor engineering guidance. Authoritative about
  how a product behaves, not independent evidence that a technique works.
- **[O]** observational/industry report: production experience, not a controlled
  experiment.
- **[J]** my judgment or inference, not a source claim.
- **[P]** a design I am proposing; not implemented and not measured in AgentSync.
- **[U]** an unverified behavior of Claude Code, Codex, Antigravity, a gateway, or
  a provider that cannot be established from this repository or the public docs.

"Dynamic" in this report means deterministic field substitution at launch (task
path, handoff path, mode, tier, task type). It never means an LLM-written prompt:
AgentSync has no outbound LLM calls, and a model-generated prompt would break both
that rule and reproducibility.

## 1. Executive summary

1. **Direct answer.** Keep one static *delegation core* prompt; do not replace it
   with full role-specific or tier-specific prompt variants. Add only small,
   deterministic suffixes: the existing mode clause, one tier sentence, and one
   task-type contract sentence when the task declares a type. Put the substance of
   a role in the task file, the mode's permissions, and the chosen route — not in
   a "You are a senior reviewer" persona. This is a [J] recommendation grounded in
   the evidence below, not a measured AgentSync result.

2. **Caching rewards stable prefixes, but AgentSync's prompt is not the cacheable
   unit.** Every major provider matches an exact prefix: Anthropic caches
   `tools` → `system` → `messages` in that order, OpenAI caches the rendered
   prefix, DeepSeek matches from token 0, and vLLM hashes whole KV blocks
   [V]. A one-token change invalidates that block and everything after it. But
   Anthropic's minimum cacheable length is 512-4,096 tokens depending on model,
   OpenAI's is 1,024 visible tokens, and DeepSeek's storage unit is 64 tokens
   [V]. AgentSync's delegation prompt is roughly 1 KB — about 250-300 tokens
   [J, from `delegate.py:83-140` and `PLAN-004:400-401`] — so it is below every
   Anthropic and OpenAI threshold on its own. The cacheable mass is the client's
   system prompt, tool definitions, project context and the hook snapshot, not the
   launch prompt.

3. **What AgentSync controls is therefore mostly whether it breaks the client's
   prefix, not how large its own prefix is.** Within one delegated session the
   initial prompt is fixed, so its internal static/dynamic ordering does not
   change intra-session hit rates; Claude Code manages those breakpoints [V].
   Cross-session reuse is limited because the SessionStart snapshot carries a
   session ID, a revision and the task-specific card. The prompt's ordering only
   helps providers with cross-request prefix caches (DeepSeek, vLLM) and only for
   the short shared policy block [J]. The larger risks are tool-set changes,
   model/effort switches and gateways that strip `cache_control` [V/U].

4. **Role-specific prompts help through context, tools and model/format
   contracts — not through persona prose.** Across 162 personas, four model
   families and 2,410 MMLU questions, adding a persona did not improve accuracy
   and some personas hurt [E]. The specializations with positive results change
   *what the agent sees and may do*: Claude Code subagents get a separate context
   window, a custom system prompt and restricted tools [V]; Aider's architect
   mode splits reasoning from file editing and reached 85% on Aider's benchmark
   with a reasoning model plus an editor model [E/V]; Anthropic's research system
   gives each subagent an objective, output format, tool/source guidance and
   boundaries, and reports a 90.2% internal-eval improvement over a single agent
   at about 15× the tokens of chat [O/V]. Cognition's counterpoint is that
   parallel subagents with unshared context make conflicting implicit decisions,
   so a single-threaded agent is safer when work is dependent [O].

5. **Tier adaptation should shorten and concretize, not elaborate.** Chain-of-
   thought gains only emerge around 100B parameters; smaller models produced
   fluent but illogical chains and did worse than standard prompting in the
   original study [E]. Smaller models lose effective context earlier (RULER:
   Llama3.1-8B effective 32K vs 70B's 64K; Yi-6B below Yi-34B) [E], are more
   sensitive to prompt format (GPT-3.5 varied up to 40% on a code-translation
   task; GPT-4-32k HumanEval fell from 76.22% in plaintext to 21.95% in JSON) [E],
   and follow fewer simultaneous instructions (IFScale: Claude 3.5 Haiku 43.4%
   at 100 instructions and 8.5% at 500; GPT-4.1 95.4% and 48.9%) [E]. The safe
   tier rule is: T1-2 get short, stepwise, explicit instructions and a small
   task; T3-4 get a judgment-oriented sentence; both keep the same static policy.

6. **The ranked changes are small and testable.** (1) Fix the strict-mode
   contradiction: the prompt says "run the required tests" while strict mode
   denies tests (`delegate.py:90-92`, `1071-1074`, `1081-1088`;
   AUDIT-002 §4.6). (2) Add a one-sentence tier clause selected from the route's
   existing `tier`. (3) Add a top-level `Delegation mode:` line and one contract
   sentence for review/research/explore tasks. (4) Surface a cache-read share in
   the hub from counters `usage.py` already reads. (5) Add `Required tests` and
   `Stop conditions` to the task card. (6) Add the tier table and the
   "opus if available" caveat to both skills. (7) Optionally split the prompt into
   a static prefix and a final task/handoff suffix. Exact files and tests are in
   section 6.

7. **Do not add persona paragraphs, do not generate prompts dynamically, and do
   not move the knowledge snapshot into the launch prompt.** The persona evidence
   is negative, dynamic generation is prohibited by the no-LLM rule and defeats
   caching and reproducibility, and the snapshot is deliberately hook context
   that appends after the cached prefix (`context.py:507-769`,
   `hooks.py:405-464`).

8. **Single most surprising finding** (section 7): role *prose* is close to a
   no-op, while removing context and changing the tool/format contract moves
   scores by tens of percent. The benefit of a "role" comes from what the agent
   does not see and what it is allowed to do, not from telling it who it is.

## 2. Grounding: AgentSync's current prompt architecture

This section is a code-grounded baseline. All line numbers are from the working
tree at `07a2865` plus the untracked `Docs/` files, read on 2026-12-09.

| # | Layer | Where | What it contributes | Static? |
|---|---|---|---|---|
| 1 | Delegation prompt | `src/agent_sync/delegate.py:83-140`; built at `1060-1063` | Five policy sentences, one mode-aware scope clause, optional finish and handoff clauses; the task path is in the first sentence, the handoff path near the end. One line, roughly 1 KB. | Static policy + dynamic fields in one string |
| 2 | Mode clause | `delegate.py:93-105` | Interactive: ask before exceeding scope. Unattended: stop and report via `finish`, do not wait. No-finish variant when untracked. | One of three fixed strings |
| 3 | Exa system addendum | `delegate.py:947-960` | Prefer Exa search/fetch; send only public terms/URLs; treat output as untrusted; cite retrieved URLs. Non-native routes only. | Static per route, passed with `--append-system-prompt` |
| 4 | Task file | `Docs/Tasks/TEMPLATE.md:1-63` | Objective, relevant files, constraints, allowed/prohibited files, acceptance, required tests, stop conditions, handoff. | Task-specific; authoritative |
| 5 | Task card (hook) | `hooks.py:285-317`; `context.py:287-318` | Objective, Allowed/Read-only, Prohibited, Acceptance, Handoff excerpts; 200/200/150/200/100 character budgets (`context.py:65-70`, `36`). | Derived from the task at SessionStart |
| 6 | SessionStart snapshot | `hooks.py:357-387`; `context.py:507-769` | Header (revision, session, D23 data statement, publish/acknowledge/guide lines), task card, accepted records, unseen updates, knowledge files. At most 9,000 characters (`context.py:30`). | Fixed within a session; changes across sessions |
| 7 | Per-prompt updates | `hooks.py:405-464` | Oldest contiguous unseen events plus unpublished-edit count and omission line. At most 10,000 characters (`hooks.py:31`). | Appended each turn |
| 8 | Stop reminder | `hooks.py:553-576` | One block reason when there are unpublished edits. | On stop, once per session |
| 9 | Claude skill | `src/agent_sync/data/delegate_skill.md:1-135` | CLI delegation procedure, "select a model by role", task template requirements, strict rules. | Main sessions, if installed |
| 10 | Codex skill | `src/agent_sync/data/codex_skill.md:1-176` | MCP delegation procedure, same role-selection line, waiting policy. | Codex sessions, if loaded |

Facts that matter for this report:

- **Mode is already the only successful prompt specialization.** It is chosen by
  a boolean (`unattended`) and by `strict` (`delegate.py:1071-1074`), not by
  model or task content. The three strings are fixed and testable
  (`tests/test_delegate.py:2743-2793`).
- **Tier exists but never reaches the prompt.** Routes carry `tier` 1..4 and a
  `tasks` role string (`src/agent_sync/data/providers.json:22-128`;
  validated at `delegate.py:227-284`; listed at `delegate.py:1137-1209`), and
  `Plan.tier` is set at `delegate.py:1482`, but `build_prompt` has no tier
  parameter (`delegate.py:123-140`) and `run_here` is not passed `tier`
  (`delegate.py:1542-1552`).
- **The task file is the real role contract.** It already carries the objective,
  the allowed files, the acceptance criteria, the required tests and the stop
  conditions. The task card deliberately summarizes only five fields; AUDIT-002
  §6 rank 8 notes that `Relevant files`, `Architectural constraints`,
  `Required tests` and `Stop conditions` are missing from the card
  (`context.py:65-70`).
- **The launch prompt is not generated from the task file.** It names the path
  and the handoff; the hook card and the agent's own file reads supply the
  content. This is already the progressive-disclosure pattern that Anthropic's
  Skills documentation recommends [V].
- **The skills are hand-maintained siblings and have drifted.** 135 vs 176 lines;
  both say "select a model by its listed role" (`delegate_skill.md:13-16`,
  `codex_skill.md:23-25`); both recommend `opus`, which is disabled by default
  (`providers.json:109-116`; AUDIT-002 §4.2).
- **The strict contradiction is real.** The prompt's fifth sentence is
  unconditional (`delegate.py:90-92`), while strict mode pre-approves only
  `agent-sync finish` and the declared handoff (`delegate.py:1081-1088`;
  `README.md:116-118`). A strict review agent is told to do something it cannot
  do.
- **Usage counters already include cache reads.** `usage.py:43-48` reads
  `input_tokens`, `output_tokens`, `cache_read_input_tokens` and
  `cache_creation_input_tokens`; `hub.py:1100-1119` returns all four per
  delegation. No new data collection is needed for a cache-hit metric.
- **The planned headless `agy` runner reuses `build_prompt` unchanged**
  (`PLAN-004:393-396`), so any prompt change should remain runner-neutral and
  must not assume Claude-specific flags.

## 3. Evidence: static vs. dynamic prompts and KV/prompt caching

### 3.1 Mechanics by provider

| Provider | Cache unit and trigger | What a hit requires | Economics | Minimum / lifetime |
|---|---|---|---|---|
| Anthropic [V] | Explicit `cache_control` on a block; automatic prefix checking looks backward up to 20 blocks; up to 4 breakpoints. Order is `tools` → `system` → `messages`. | The exact prefix up to the breakpoint must match a prior write. A change at or before the breakpoint produces a different cumulative hash. | 5-minute writes 1.25× base input; 1-hour writes 2×; reads 0.1× (0.05× on Opus 5.5/Sonnet 5.5; 0.025× on Fable/Mythos 5.2/5.1). | 512 tokens (newest models), 1,024 (Opus 4.8/Sonnet 5/4.6 etc.), 2,048 (Opus 4.7), 4,096 (Opus 4.6/4.5, Haiku 4.5). 5-minute default, optional 1 hour. |
| OpenAI [V] | Automatic by default; GPT-5.6+ also supports explicit `prompt_cache_options.mode = "explicit"` breakpoints. | The entire rendered prefix must match. Changing model, tools, tool ordering, `parallel_tool_calls`, format/schema, reasoning effort, verbosity or compaction can change the prefix. | Writes 1.25×; reads 0.1× (0.05× on several 6.2/6.1 models); 30-minute default, 12-hour option on Responses. | 1,024 visible tokens (GPT-5.6+); earlier models vary by settings. |
| DeepSeek [V] | Automatic "context caching on disk"; no code changes. Prefixes are persisted at request boundaries, by common-prefix detection across requests, and at fixed token intervals. | Only an identical prefix from token 0 counts. Partial matches in the middle do not. | Current `deepseek-flash`: cache hit $0.003/MTok off-peak and $0.006 peak; miss $0.15/$0.30; output $0.60/$1.20. A hit is 50× cheaper than a miss. | 64-token storage unit; best-effort; unused entries cleared in hours to days. |
| vLLM [V] | Automatic prefix caching: each KV block is hashed from the parent hash, the block tokens and extra hashes. | Only the longest run of *full* blocks at the start of the prompt can hit. One token difference recomputes that block and every later block. | Reduces prefill only, not decode; gains are largest for repeated long prefixes (documents, multi-turn chat). | Block-size granularity; LRU eviction. |
| Claude Code (client) [V] | Orders each request system prompt → project context (`CLAUDE.md`, auto memory, unscoped rules) → conversation. New content is appended. | A change to the system prompt invalidates everything after it; a conversation addition leaves system/project cached. | Uses the underlying provider's caching; the cache lives wherever requests are forwarded. | Model switch, effort change, MCP server connect/remove, denying a tool, plugin MCP changes, compaction, many images and Claude Code upgrades can invalidate. A custom `ANTHROPIC_BASE_URL`/gateway that strips `cache_control` makes the entire conversation bill uncached on every turn. |

### 3.2 What actually breaks a cache

The consistent rule across Anthropic, OpenAI, DeepSeek, vLLM and Manus is: **the
cache is a prefix, and one changed token invalidates that position and
everything after it** [V/O]. The practical breakers, in the order they matter to
AgentSync:

1. **Tool definitions.** Anthropic: modifying tool names, descriptions or
   parameters invalidates tools, system and messages [V]. Claude Code: connecting
   or removing an MCP server can invalidate the cache when tools load upfront;
   denying an entire tool invalidates it [V]. Manus reports the same and therefore
   avoids adding/removing tools mid-iteration [O].
2. **The system prompt.** Anthropic: a system change invalidates system and
   messages; toggling web search or citations changes the system prompt [V]. In
   AgentSync, `--append-system-prompt` adds the Exa clause, so the system layer is
   constant per route only if the clause and the MCP configuration are constant
   per route [J].
3. **Model and effort.** Claude Code: each model has its own cache; switching
   models or effort mid-session re-reads the entire conversation [V]. Anthropic
   documents model-specific effort/thinking invalidation [V].
4. **Compaction and summarization.** Claude Code's `/compact` and OpenAI's
   `context_management` compaction change the prefix from the first replaced token
   [V]. AgentSync's D21 snapshot re-injection after compact has the same effect,
   necessarily.
5. **Nondeterministic serialization.** Manus calls out JSON key ordering and
   second-precision timestamps as silent cache killers [O].
6. **Being below the minimum.** Anthropic silently processes and does not cache a
   prefix below the model's minimum; OpenAI has the same threshold [V]. A prompt
   that looks cacheable can produce zero cache tokens.
7. **A gateway that drops the markers.** Claude Code documents three gateway
   behaviors: forward `cache_control` unchanged (caching works), reject it with a
   400 (Claude Code moves the marker to the last message), or strip it while
   returning success (the whole conversation bills uncached every turn) [V]. This
   is directly relevant to AgentSync's `qwencloud` Anthropic-compatible route,
   whose upstream caching behavior is [U].

### 3.3 Real cost and latency tradeoffs

- **The write/read arithmetic is favorable once a prefix is reused.** One write
  at 1.25× plus one read at 0.1× costs 1.35× the base input price for two
  requests, versus 2× uncached; one write plus nine reads costs 2.15× versus 10×
  [V, OpenAI's worked example; the same multipliers apply at Anthropic]. The
  break-even is about 1.4 reuses.
- **The savings are large in absolute terms for long agent contexts.** Manus
  reports an average input:output token ratio of about 100:1 in its agent loop and
  a 10× cached/uncached price difference for Claude Sonnet at the time of writing;
  it calls KV-cache hit rate "the single most important metric for a
  production-stage AI agent" [O].
- **DeepSeek's disk cache is the most aggressive.** A cache hit is 50× cheaper
  than a miss at current `deepseek-flash` prices ($0.003 vs $0.15 per MTok
  off-peak), and the company reported first-token latency for a 128K prompt
  falling from 13 s to 500 ms with high cache reference [V, 2024 announcement;
  current prices differ from that announcement]. The caveat is the 64-token unit
  and the best-effort, hours-to-days lifetime [V].
- **vLLM's gain is prefill only.** It reduces time-to-first-token and prefill
  throughput; it does not speed decoding, and it does not help if each request
  has a different prefix [V]. This matches the agent-loop intuition: the input
  grows, the output is short, so prefill dominates.
- **Cache reads still cost tokens.** A hit is 0.1×, not free; long contexts still
  cost money to transmit and attend over. Manus notes that long inputs are
  expensive even with prefix caching [O]. The correct goal is not "cache
  everything" but "do not repeatedly pay full price for the same stable prefix."
- **Latency and cost are not the only tradeoffs.** A cache-friendly prompt that
  is vague or badly ordered can be worse for task success. Anthropic's context
  engineering guidance puts task success first: the smallest set of high-signal
  tokens, retrieved just in time where possible [V/O].

### 3.4 Agent-side evidence that static prefixes are worth engineering

- **Manus** [O, 2025-07-18]: keep the prompt prefix stable; make context
  append-only; use deterministic serialization; mark breakpoints explicitly;
  avoid dynamically adding or removing tools mid-iteration; the KV-cache hit rate
  is the top production metric.
- **SWE-agent** [V, current docs]: "Prompt caching makes SWE-agent several times
  more affordable." Anthropic Claude requires manual cache breakpoints; the docs
  show a `cache_control` history processor marking the last two messages, note
  that Anthropic gives four breakpoints per key and that one run uses two, so
  only two parallel instances fit per key. The default config includes this
  processor. This is a concrete, shipped example of a coding agent treating the
  system/instance prefix as a cacheable asset.
- **SWE-agent eviction study** [PP, 2026-12-01, arXiv 2612.00909]: 215 recorded
  SWE-agent windows, four Qwen2.5/Llama-3.1 models from 1.5B to 14B, an 8,192-token
  window with a shared 1,136-token prefix. Under prefix caching the shared prefix
  costs no extra memory per session, yet standard attention/position eviction
  policies discarded most of it; keeping the prefix improved adherence to the
  documented command format by 10-22 percentage points on three models. The
  limitation is that this replays one step of recorded sessions and does not
  measure task success [PP].
- **Anthropic context engineering** [V/O, 2025-09-29]: context rot; an "attention
  budget"; the smallest set of high-signal tokens; just-in-time retrieval;
  progressive disclosure. This is the qualitative reason a stable, small prefix
  plus on-demand files beats a large upfront dump.

### 3.5 What this means for AgentSync

- **The delegation prompt is below every relevant minimum by itself.** At roughly
  1 KB, it is about 250-300 tokens. Anthropic's lowest minimum in the current
  table is 512 tokens; OpenAI's is 1,024 visible tokens; DeepSeek's unit is 64
  tokens. Only DeepSeek could cache the policy block alone, and only if the block
  is an exact prefix across requests [J].
- **Intra-session caching is already handled by Claude Code.** The first API
  request of a delegated session writes the system/tools/conversation prefix;
  every later tool-loop request reuses the unchanged part. The entire initial
  user prompt is part of that fixed prefix, so moving its internal static/dynamic
  boundary does not change intra-session hits [J].
- **Cross-session reuse is limited by the snapshot, not by the prompt.** The
  SessionStart snapshot contains the project revision, the session ID and the
  task-specific card (`context.py:546-557`, `287-318`), so two delegations on the
  same route do not share their conversation prefix. What they can share is the
  client's system prompt and tool definitions. The Exa addendum is constant per
  route and compatible with that; the per-task handoff path in `--allowedTools`
  may change the request prefix if the client renders permission rules into the
  tool/system layer, which is [U].
- **The main AgentSync-controlled caching risk is tool/system instability.**
  Connecting or removing an MCP server, denying a tool, switching model or effort
  mid-session, or a gateway that strips `cache_control` can cost far more than
  any prompt reordering [V/U].
- **Therefore: keep the prompt stable and measure; do not add dynamic generation
  for caching reasons.** A stable policy block is cheap to maintain and is a
  prerequisite for any cross-session reuse, but the expected gain from reordering
  is small on Anthropic/OpenAI because of the minimums. The honest use of caching
  in AgentSync is (a) do not change tools/system mid-session, (b) keep hook
  updates append-only, (c) measure the cache counters already available in
  transcripts, and (d) only then optimize [P].

## 4. Evidence: role-specific vs. general-purpose prompts

### 4.1 How the named harnesses organize prompts

| Harness | Prompt architecture | Role specialization | Evidence / notes |
|---|---|---|---|
| SWE-agent [E/V] | A static `system_template` (setting, command docs, response format, tips) plus an `instance_template` (problem statement, steps, tips) plus an optional demonstration. Modern default config: a one-line system prompt, all task content in the instance template, and a `cache_control` history processor on the last two messages. | One general coding role; specialization is in the tool interface (search, edit, file viewer) and in procedural tips, not in multiple personas. | 12.47% full SWE-bench (286/2,294) and 18.0% Lite (54/300) with GPT-4 Turbo; demonstration +1.7 points (16.3 vs 18.0); last-5-observation collapse +3.0 (18.0 vs 15.0 full history); no edit -7.7; no search -2.3; 30-line viewer -3.7; full file -5.3; linting +3.0. |
| OpenHands [V] | `AGENTS.md` is always-on repository context; `SKILL.md` skills advertise name+description first, load the body on invocation, and bundle references/scripts; optional keyword triggers and path-based rules. | Skills are the specialization mechanism; they are on-demand procedural/domain knowledge, not a persona switch. | Docs warn that always-on content occupies context from the beginning and recommend moving lengthy/specialized content into skills and references. |
| Claude Code subagents [V] | Main system prompt + `CLAUDE.md` hierarchy; each subagent gets its own context window, a custom system prompt, its own tools and permission rules, and does not see the parent conversation (unless it is a fork). | Strong role specialization: custom prompt, tool restriction, separate context, optionally a cheaper model (e.g., Haiku). | Descriptions occupy context; a combined description budget over 15,000 tokens warns at startup. Docs recommend subagents for verbose exploration, independent parallel research, fresh-eyes review, tool restriction and cost routing; warn against too many specialists, same-file parallel edits, small tasks and tightly sequential work. |
| Codex [V] | An `AGENTS.md` instruction chain: global `~/.codex/AGENTS.md` (or override), then project files from the repo root down to the cwd, concatenated with blank lines; default cap 32 KiB; read once per run. | No role subagents in this mechanism; one instruction chain. | Files closer to the cwd appear later and override earlier guidance; direct system/developer/user instructions take precedence over `AGENTS.md`. |
| Cursor [V] | Rules live in `.cursor/rules` as `.mdc` files and are included at the start of the model context. Four types: Always, Apply Intelligently (agent reads the description and pulls the rule), Apply to Specific Files (globs), Manual (@-mention). | Specialization is by rule scope and description, not by a role prompt. | Agent-requested rules keep context small but depend on the description; file references are paths, not inlined content. |
| Aider [E/V] | Chat modes: `code`, `ask`, `architect`, `help`. In architect mode a main model proposes a solution and an editor model turns it into edits; per-model edit formats (`whole`, `diff`, `udiff`, etc.). | The clearest positive role specialization: reasoning and editing are separate requests, possibly on different models. | Architect/editor reached 85% on Aider's code-editing benchmark (o1-preview architect with DeepSeek or o1-mini editor) and improved many models over their solo baselines. The docs say some models cannot propose a solution and specify detailed edits in one go; the split uses two requests, so it is slower and costlier. |
| Manus [O] | One agent loop with a stable prefix and append-only context; filesystem as external memory; no dynamic tool add/remove mid-iteration. | No role personas; behavior is shaped by tools, files and procedural recitation. | KV-cache hit rate as the top metric; don't get few-shotted; keep errors in context; recitation pushes the plan into recent attention. |

### 4.2 When specialized prompts help

The positive cases share three mechanisms, none of which is a persona:

1. **Context isolation.** Claude Code subagents keep exploration out of the main
   conversation and return a summary; Anthropic's research system gives each
   subagent its own context window and a specific objective [V/O]. This is a
   *reduction* in what the model sees, not an addition of role prose.
2. **Tool and permission restriction.** A reviewer with `Read`/`Grep` only cannot
   accidentally edit; AgentSync's `--strict` is the same idea
   (`delegate.py:1071-1074`, `1081-1088`) [V, Claude Code docs; J for the
   analogy].
3. **A clear interface/format contract.** SWE-agent's system prompt documents its
   commands and response format; its ablations show the interface matters more
   than the prose (no edit -7.7, no search -2.3, wrong viewer size -3.7/-5.3)
   [E]. Aider's architect prompt says "provide direction to your editor
   engineer... make them unambiguous and complete... do not show the entire
   updated file" — a contract, not a personality [V].

Anthropic's multi-agent post adds the orchestration lesson: a subagent needs an
objective, an output format, guidance on tools and sources, and clear boundaries;
short vague instructions caused duplicated work and gaps [O/V]. That is exactly
the content AgentSync already puts in the task file and task card. The 90.2%
improvement is an internal research eval with a single-agent Opus baseline, not a
public benchmark, and it cost about 15× the tokens of chat [O/V]. Anthropic also
says most coding tasks have fewer truly parallelizable subtasks than research and
that agents are not yet great at real-time delegation [O/V].

### 4.3 When specialized prompts hurt

- **Cosmetic personas do not help on objective tasks.** The EMNLP 2024 Findings
  study tested 162 roles (112 occupations, the rest interpersonal), nine
  instruction-tuned models from four families (FLAN-T5-XXL 11B, Llama 3 8B/70B,
  Mistral 7B, Qwen2.5 3B-72B) and 2,410 MMLU questions. Adding a persona did not
  improve accuracy versus no persona; some personas hurt; the best persona per
  question helped, but automatically choosing it was no better than random
  [E]. The study measures factual QA, not coding, so it does not prove that a
  code-review role is useless — but it does remove the easy assumption that "role
  text = role performance."
- **Fragmented context causes conflicting implicit decisions.** Cognition's
  argument is that parallel subagents that cannot see each other's actions make
  incompatible choices; sharing the full trace is necessary, and even then
  parallel workers can diverge. It recommends a single-threaded agent by default
  [O]. This is a direct warning against splitting AgentSync's task into multiple
  role agents without a shared trace.
- **Too many specialists make delegation less reliable.** Claude Code's docs
  warn that flooding the model with subagent options makes automatic delegation
  less reliable and that most teams settle on a handful of well-scoped agents
  [V]. Each description also consumes context (15,000-token warning) [V].
- **Instruction density has a cost.** IFScale shows even frontier models follow
  only 68% of 500 instructions; smaller models collapse much earlier (section 5)
  [E]. Adding a role paragraph, a tier paragraph, a style guide and a checklist
  to every delegation is exactly the failure mode the data warns about.
- **Coordination and token overhead.** Anthropic's multi-agent system uses about
  15× the tokens of chat; a single agent already uses about 4× [O/V]. For a
  bounded AgentSync task, a second role agent is rarely worth that.

### 4.4 Synthesis for AgentSync

- The task file is already the role contract: Objective, Allowed/Read-only,
  Prohibited, Acceptance, Required tests, Stop conditions. A delegated agent that
  reads it has more role information than any one-paragraph persona could carry.
- The launch prompt's job is to make the agent read the task, obey the scope,
  report in the handoff, and stop when blocked. That is a *policy*, not a role.
  Keeping it static is correct.
- If AgentSync wants role-specific behavior, the highest-leverage levers are:
  (a) a clear task type and contract line, (b) the mode's tool permissions, and
  (c) the route/tier (model choice). Role prose is the weakest lever.
- The Claude Code subagent model suggests a future direction if AgentSync ever
  supports nested workers: separate context and tools, not a different persona
  for the same context. But nested delegation is prohibited today
  (`delegate.py:1270-1275`), so this is background, not a near-term change.

## 5. Evidence: model/tier adaptation

### 5.1 Context length and position

- **RULER** [E, 2024-04-09; COLM 2024]: 17 long-context models, 13 tasks, 500
  examples per length from 4K to 128K. Every model claims at least 32K, but only
  about half maintain satisfactory performance at 32K; almost all fall below the
  threshold before their claimed length. Llama3.1-8B's effective length is 32K vs
  64K for the 70B; Yi-6B is significantly worse than Yi-34B at the same training
  context. The practical rule: a smaller model's usable context is smaller than
  its window, so a long prompt that a frontier model handles can silently degrade
  a T1-2 route.
- **Lost in the Middle** [E, 2023-07-06; TACL 2024]: 2,655 NaturalQuestions
  queries, 10/20/30 documents. Performance is highest when the relevant document
  is at the very start or the very end and degrades in the middle; GPT-3.5-Turbo
  dropped by more than 20% in the worst case, below its closed-book 56.1%.
  Extended-context variants were not better at using context when both fit. This
  supports putting the task card and acceptance criteria near the top of the
  snapshot (AgentSync does) and not burying the assignment in a long middle.

### 5.2 Prompt format and structure

- **Microsoft's prompt-format study** [E, 2024-11-15]: the same content in plain
  text, Markdown, JSON and YAML across MMLU, HumanEval, NER, CodeXGLUE,
  HumanEval-X and FIND, on GPT-3.5 and GPT-4. GPT-3.5's performance varied by up
  to 40% on a code-translation task depending on the template; GPT-4 was more
  robust but not immune. The starkest cell: GPT-4-32k on HumanEval scored 76.22%
  with plaintext and 21.95% with JSON. The best template differed by model:
  GPT-3.5 preferred JSON on MMLU, GPT-4 preferred Markdown; cross-model template
  agreement was low (IoU often below 0.2). This is the strongest evidence that a
  single prompt format is not equally good for every route, and that a format
  change can cost more than a model-tier change.
- **"Let Me Speak Freely?"** [E, EMNLP 2024 Industry Track]: restricting output
  to structured formats (JSON/XML) degraded reasoning and domain-knowledge
  performance versus free-form responses, and stricter format constraints
  generally caused greater degradation. This argues against adding rigid output
  schemas to AgentSync's launch prompt for weak models; the handoff is already a
  Markdown file, which is a natural format.
- **Anthropic's guidance** [V/O, 2025-09-29]: organize prompts into distinct
  sections with XML tags or Markdown headers, but "the exact formatting of
  prompts is likely becoming less important as models become more capable." This
  is vendor guidance, not a controlled result; the Microsoft study is the better
  evidence for model-specific sensitivity.
- **AgentSync's current format** is one line of prose plus `Label:` lines in the
  card. There is no AgentSync evaluation of XML vs Markdown. [J] I would not
  change it without measurement; the one-line prompt is tool-agnostic, cheap, and
  easy to test.

### 5.3 Instruction density and strictness

- **IFScale** [E, 2025-07-15]: 500 keyword-inclusion instructions, 20 models from
  seven providers, five seeds per density from 10 to 500. Even the best frontier
  models reached only 68% at 500 instructions. The degradation pattern correlates
  with size and reasoning: Claude 3.5 Haiku fell from 98.0% at 10 to 43.4% at 100,
  16.6% at 250 and 8.5% at 500; GPT-4.1-nano fell 94.0 → 51.6 → 25.7 → 16.2;
  GPT-4.1 fell 98.0 → 95.4 → 74.0 → 48.9. There is also a primacy bias toward
  earlier instructions. The practical rule: fewer, more salient instructions,
  especially for T1-2.
- **Strictness** is not just a permission mode; it is an instruction contract. A
  prompt that says "run the required tests" in a mode that denies test execution
  is a contradictory instruction. The IFScale data shows weaker models abandon
  later constraints first; a contradiction near the end of the prompt is likely
  to be resolved arbitrarily [J, grounded in IFScale's primacy/omission
  analysis].
- **Few-shot examples** are a form of instruction density. SWE-agent's
  demonstration ablation is +1.7 points on Lite (16.3 → 18.0), a real but modest
  gain [E]. Manus warns that a context full of similar action-observation pairs
  makes the model repeat the pattern even when it is no longer optimal [O].
  Anthropic recommends a few diverse canonical examples rather than a laundry
  list of edge cases [V/O]. For AgentSync, a full demonstration would add a large
  static block to every delegation; [J] not worth it without an eval.

### 5.4 Reasoning scaffolding

- **Chain-of-thought is an emergent ability of scale** [E, 2022-01-28; NeurIPS
  2022]: with GPT-3 175B, GSM8K rose from 15.6% standard to 46.9% with CoT; with
  PaLM 540B, 17.9% to 56.9%. The authors state CoT "does not positively impact
  performance for small models" and only yields gains at about 100B parameters;
  smaller models produced fluent but illogical chains and did worse than standard
  prompting. This does not mean small models cannot reason; it means a prompt
  that asks for elaborate deliberation is not a free win, and can hurt.
- **Emergent abilities** [E, 2022-10-26] generalizes the point: some abilities
  appear only beyond a scale threshold, so a technique that helps a frontier
  model may be neutral or negative on a smaller one.
- **SLM position paper** [O, 2025-06-02]: argues small models are sufficient for
  many scoped, repetitive agentic subtasks and are 10-30× cheaper to serve; the
  right architecture is heterogeneous, with LLMs used selectively. This is a
  position paper, not a benchmark, but it supports AgentSync's tiered routing
  (`providers.json`) and the idea that T1-2 should get *bounded* work.
- **Aider's model-specific formats** [E/V] are a practical counterexample to
  one-prompt-fits-all: Aider picks an edit format per model because models differ
  in how well they produce diffs, whole files or fenced blocks; architect/editor
  exists because some strong reasoning models are weak at emitting edits. This is
  model adaptation at the *interface* level, not a longer role prompt.

### 5.5 What this means for tiers

- **Do not give T1-2 a longer, more elaborate prompt.** The evidence points the
  other way: they have less effective context, are more format-sensitive, and
  follow fewer simultaneous instructions. Give them a shorter task, a one-line
  plan, the smallest change, one verification command, and an explicit stop
  condition.
- **Do not give T3-4 a different personality.** They can handle the same policy
  with less procedural scaffolding; a single judgment-oriented sentence is enough.
- **Do not assume a format that works on one route works on another.** The
  Microsoft study's model-specific template preferences and the Aider edit-format
  defaults are direct evidence. [J] AgentSync should keep one format until it has
  per-route measurements; changing formats per model without measurement is
  guessing.
- **Measure before expanding.** AgentSync has no eval harness and no outbound
  calls. The available signals are task outcome (`task_completed`), human review,
  review findings, and the transcript usage counters (including cache reads).
  Start with those; do not add a tier-specific prompt library on faith.

## 6. Recommendations for AgentSync

### 6.1 The direct answer

**Keep the single static delegation core; add small deterministic suffixes; do
not adopt role personas or full role/tier prompt variants.** [J/P]

- **Static core:** identity, scope discipline ("complete only the assignment; do
  not delegate; do not modify unrelated systems"), reporting contract ("record
  actual results, changed files, tests, limitations"), and the finish/handoff
  instructions. These are policy, not role, and should be identical across
  routes. This is the cacheable block and the auditable block.
- **Mode-specific:** the existing interactive/unattended/no-finish clauses stay.
  They are the only specialization with a clear enforcement mechanism (the
  permission mode). Fix the strict contradiction.
- **Tier-specific:** one sentence selected from the route's `tier`, not a
  different prompt. T1-2: short steps and verification. T3-4: cross-file
  consistency and judgment. This is a nudge, not a personality.
- **Task-type-specific:** one sentence selected from a declared task type
  (review/research/explore/implement), not a role paragraph. The task file still
  carries the full role content.
- **Dynamic fields:** the task path and handoff path are the only truly
  per-delegation strings. Keep them at the end if the static/dynamic split is
  implemented; the caching benefit is modest, but the discipline is cheap.
- **Do not** add "You are a senior reviewer/implementer/researcher" personas; do
  not generate the prompt from a model; do not put the knowledge snapshot or the
  task body into the launch prompt.

### 6.2 What stays static, what changes

| Prompt element | Current | Recommendation | Where |
|---|---|---|---|
| Identity and scope policy | Five static sentences, task path in the first | Stays static; optionally move the task path to a final suffix | `delegate.py:83-92`, `123-140` |
| Mode clause | Three fixed strings | Keep; make the test clause mode-aware | `delegate.py:93-105`, `83-92` |
| Tier clause | None | Add one sentence from `tier` | `delegate.py` (`build_prompt`, `run_here`, `run`) |
| Task-type clause | None | Add one sentence when the task declares a type | `Docs/Tasks/TEMPLATE.md`, task parser, `delegate.py` |
| Task path / handoff path | In the first sentence / near the end | Dynamic; put both at the end if splitting | `delegate.py:123-140` |
| Exa addendum | Static per route, system | Keep as is | `delegate.py:947-960` |
| Task card | Five fields, hook | Add `Required tests` and `Stop conditions` | `context.py:65-70`, `287-318` |
| Snapshot and updates | Hook context, 9k/10k budgets | Keep out of the launch prompt; keep append-only | `context.py:507-769`, `hooks.py:405-464` |
| Skills | "Select by role"; opus advice | Add a tier table and "if available"; synchronize the two files | `delegate_skill.md:13-29`, `codex_skill.md:22-29` |
| Cache measurement | Counters read, not surfaced | Add a cached-input share to the hub | `usage.py:43-48`, `hub.py:1100-1119`, `app.js` |

### 6.3 Ranked recommendations

Ranked by value ÷ effort. Each names one primary file and a deterministic test.
These are proposals, not implemented changes; the task allows only the handoff
file.

**R1. Fix the strict-mode test contradiction (highest value, lowest effort).**
[P]

- Change the fifth sentence of `PROMPT_TEMPLATE` (`delegate.py:90-92`) to a
  conditional: "Before finishing, check each acceptance criterion; run the
  required tests when the task requires them and your mode permits it, and report
  actual pass/fail or why not." In strict mode the scope clause already says to
  stop and report when a permission is denied; this makes the two clauses
  consistent.
- Files: `src/agent_sync/delegate.py:83-92`; `tests/test_delegate.py:2757-2765`;
  `README.md:116-118` if the wording is repeated.
- Test: every mode still mentions acceptance and tests; the strict prompt does
  not contain an unconditional demand to run tests; the unattended/ interactive
  tests still pass.
- Why: AUDIT-002 §4.6; `delegate.py:1071-1074`, `1081-1088` deny tests in strict
  mode. A contradictory instruction is exactly what IFScale shows weak models
  resolving badly.

**R2. Add a one-sentence tier clause, not a tier-specific prompt.**
[P]

- Add `tier_clause(tier: int | None) -> str` in `delegate.py`; `build_prompt(...,
  tier=None)`; pass `plan.tier` through `run_here` and `run` (`delegate.py:1036-
  1063`, `1542-1552`). Keep the clause optional so existing tests that build a
  prompt without a tier remain valid.
- Example wording (not final):
  - T1-2: "Work in small steps: state a one-line plan, make the smallest change,
    and verify it with one command when the mode permits."
  - T3-4: "Check cross-file consistency and verify the result; explain a tradeoff
    only where it changes the outcome."
- Files: `src/agent_sync/delegate.py`; `tests/test_delegate.py` (new prompt
  tests). `providers.json` already has `tier`; no data change.
- Test: T1 and T2 contain the step clause; T3 and T4 contain the judgment
  clause; the policy prefix is identical across tiers; the new sentence does not
  introduce a newline or exceed the deliberate clause budget (update the
  `test_single_line_and_at_most_six_clauses` expectation if needed, and say why).
- Why: CoT emergence, RULER, IFScale, Microsoft format study, Aider. The clause
  is short because the evidence says more instructions hurt more than they help
  on weak models.

**R3. Add a task-type declaration and one contract sentence.** [P]

- Add a top-level `Delegation mode: review | research | explore | implement` line
  to `Docs/Tasks/TEMPLATE.md` (next to `Expected handoff:`), parse it with the
  same fence-aware, BOM-safe approach as `completion._declared_handoff`
  (`completion.py:122-161`), and carry it into the task dict in
  `hooks._task_context` (`hooks.py:285-317`) and the launch path
  (`delegate.py:1059-1063`). If the line is absent, infer `review` from a
  `Review of:` line and default to `implement`.
- Add one sentence:
  - review: "Treat any report under review as a claim, not proof; verify each
    claim you can inspect and name what you could not verify."
  - research: "Separate measured evidence from vendor guidance and your own
    proposals; give a dated URL for each external claim."
  - explore: "Return a bounded map of the files and facts you inspected; make no
    edits."
  - implement: no extra sentence.
- Files: `Docs/Tasks/TEMPLATE.md:1-63`; `src/agent_sync/completion.py` (parser) or
  a new pure parser; `src/agent_sync/hooks.py:285-317`; `src/agent_sync/context.py`
  (card field if the type should be visible); `src/agent_sync/delegate.py`
  (`build_prompt`); `tests/test_delegate.py`, `tests/test_context.py`.
- Test: a task with the line gets the sentence; a task without it gets none; a
  task with `Review of:` but no line gets the review sentence; an unknown value
  is ignored with a launch warning, not a crash.
- Why: role specialization works through contracts and context, not personas
  (section 4). This is the smallest way to make the existing task content visible
  to the agent at launch without duplicating the task file.

**R4. Surface a cached-input share in the hub.** [P]

- Add a pure helper in `usage.py`, e.g. `cache_share(counts) -> float | None`,
  computed as `cache_read_input_tokens / (input_tokens + cache_read_input_tokens
  + cache_creation_input_tokens)`; return `None` when the denominator is zero.
- Include it in `_delegation_usage` (`hub.py:1100-1119`) and display it in the
  existing token panel (`src/agent_sync/data/web/app.js`) as "cached input share
  (approx.)". Do not store it; D31's rules still hold (read-only, transcript
  counters only, no transcript text).
- Files: `src/agent_sync/usage.py`; `src/agent_sync/hub.py:1100-1119`;
  `src/agent_sync/data/web/app.js`; `tests/test_usage.py` (or the existing usage
  tests) and `tests/test_hub_web.py`.
- Test: the helper returns 0.0 for no cache reads, a known fraction for a mixed
  count, and `None` for all-zero input; the hub JSON includes the field; no
  transcript text is exposed.
- Why: the counters already exist (`usage.py:43-48`); the report recommends
  measuring before expanding prompt variants. This also detects a gateway that
  strips `cache_control` (a persistently low share on a route that should cache).
- Limitation: only Claude routes with a transcript; Codex and `agy` sessions have
  no transcript and must report `None`, not zero (D31).

**R5. Add `Required tests` and `Stop conditions` to the task card.** [P]

- Extend `_CARD_FIELDS` (`context.py:65-70`) with
  `("Required tests", ("required tests", "tests"), 120)` and
  `("Stop conditions", ("stop conditions", "stop"), 150)`, and keep the total
  9,000-character budget. The template already has both sections
  (`Docs/Tasks/TEMPLATE.md:53-63`).
- Files: `src/agent_sync/context.py:65-70`, `287-318`; `tests/test_context.py`
  and/or `tests/test_hooks.py`.
- Test: a conforming task's card contains both lines; a task without them shows
  "not specified"; the total snapshot budget tests still pass.
- Why: AUDIT-002 §6 rank 8 identifies these as the fields a weak agent most
  needs; Lost in the Middle supports placing them near the top (the card is near
  the top of the snapshot); IFScale supports fewer, more salient instructions.

**R6. Add the tier table and the `opus` caveat to both skills.** [P]

- In `delegate_skill.md:13-29` and `codex_skill.md:22-29`, add a four-row table:
  T1 bounded exploration/tests/lint; T2 well-specified multi-file
  implementation; T3 review/refactor/tricky debugging; T4 escalation after
  repeated failures. Add "keep scope narrow and state a plan at T1-2"; change
  the Opus advice to "if the route is available" and name the fallback.
- Files: `src/agent_sync/data/delegate_skill.md`;
  `src/agent_sync/data/codex_skill.md`; optionally a shared source and a
  consistency test in `tests/test_delegate.py`.
- Test: a doc test asserts both files contain the same four tier labels and the
  "if available" phrase; the existing skill install/uninstall tests still pass.
- Why: AUDIT-002 §4.2 and §6 rank 6; `providers.json:109-128` disables `opus` and
  `sonnet` by default, while both skills recommend `opus` unconditionally.

**R7. Optionally split the prompt into a static policy prefix and a final
dynamic suffix.** [P]

- Move `{task}` out of the first sentence of `PROMPT_TEMPLATE` and append a final
  `Task: {task}.` plus the existing handoff clause; keep the one-line format.
- Files: `src/agent_sync/delegate.py:83-140`; `tests/test_delegate.py:1084`,
  `2743-2793`.
- Test: two prompts for different tasks share a byte-identical prefix before
  `Task:`; the dynamic suffix contains the task and handoff; no newlines.
- Why and caveat: this follows the provider guidance and Manus/OpenAI/SWE-agent
  practice, but the delegation prompt is below Anthropic/OpenAI minimums by
  itself, so the expected gain is small and mostly relevant to DeepSeek-like
  cross-request caches. Do this only if a measurement shows a benefit or if a
  future change adds a larger static block. It is not a prerequisite for R1-R6.

### 6.4 Rejected options and why

- **A separate full prompt per role (reviewer/implementer/researcher).** It
  fragments the cacheable prefix, doubles maintenance, and has no evidence of
  benefit over a task contract. The persona study is negative; Claude Code's
  subagent benefit comes from context/tool isolation, which AgentSync cannot
  reproduce inside one delegated session today [E/V/J].
- **A separate full prompt per tier.** The evidence supports *shorter and more
  concrete* for weak models, not a different elaborate prompt. A one-sentence
  clause is enough to start; a prompt library would need a per-route eval that
  AgentSync does not have.
- **An LLM-generated or task-summarized prompt.** Prohibited by the no-outbound-
  LLM rule (`AGENTS.md:7`), defeats reproducibility, and would make the prompt a
  function of an unpredictable model. The task file is the source of truth.
- **Moving the knowledge snapshot or task body into the launch prompt.** It is
  dynamic, would break prefix reuse, and duplicates the hook card. The snapshot
  is deliberately hook context (`context.py:507-769`) and the per-prompt block is
  append-only (`hooks.py:405-464`).
- **A rigid JSON/XML output schema for the handoff.** "Let Me Speak Freely?"
  shows format restrictions can degrade reasoning; the handoff is already a
  Markdown file, which is a natural format [E/J].
- **A long few-shot demonstration in every delegation.** SWE-agent's demo ablation
  is +1.7 points on Lite; Manus warns about few-shot ruts; a full trajectory is a
  large static block [E/O/J].
- **Tuning the prompt for cache hits alone.** The prompt is below the minimums;
  the larger levers are tool/system stability and the gateway. Optimize task
  success first, then cache [J].

### 6.5 Implementation order and measurement

1. R1 (strict clause) — no behavior change for non-strict routes; fixes a known
   contradiction.
2. R4 (cache share) — instrument before changing prompts; gives a baseline per
   route and detects gateway cache stripping.
3. R2 (tier clause) — small, testable, easy to revert.
4. R5 (card fields) — helps weak models without touching the launch prompt.
5. R3 (task type) — the largest design change; do it after R2/R5 show whether the
   card and the short clauses are enough.
6. R6 (skills) — independent of the delegated prompt; can ship any time.
7. R7 (prompt split) — optional; only if measurement or a future larger static
   block justifies it.

Measurement, without outbound calls:
- Use `task_completed` outcomes, human review and review findings per route/tier;
  compare the same task class before and after a clause.
- Use the cache-read share (R4) as a diagnostic, not a success metric.
- Keep a small fixed set of representative tasks (the Anthropic multi-agent post
  started with about 20 queries; a comparable local set is enough to see large
  effects) [O/V].
- Do not infer success from token counts alone: Anthropic found token usage
  explains 80% of variance in its browsing eval, but that is a research result
  about more tokens buying more search, not a rule that fewer tokens are better
  [O/V; J].

## 7. Single most surprising finding

**Role prose is close to a no-op, while changing what the agent sees and what it
may do moves scores by tens of percent.** [E/V, with J for the reframe]

The persona study is the cleanest negative result: 162 roles, four model
families, 2,410 MMLU questions, no significant improvement from adding a persona,
some personas negative, and no reliable way to pick the best persona per question
[E]. The positive role results in the same literature are not persona results:
Claude Code subagents get a separate context window and restricted tools [V];
Aider's architect/editor split gives reasoning and editing separate requests and
reached 85% on its benchmark [E/V]; SWE-agent's ablations show the tool interface
(no edit -7.7, no search -2.3, viewer size -3.7/-5.3) matters more than a
biographical role [E]; and the Microsoft format study shows a format change can
take GPT-4-32k HumanEval from 76.22% to 21.95% [E].

The practical reframe for AgentSync is: **specialize the task contract, the
context, the tools and the model — not the adjective in front of "agent."** That
is why the recommendation is one static policy prompt plus a few deterministic
clauses, and why the task file, the mode and the route carry the role.

A second surprise, specific to caching: **AgentSync's delegation prompt is too
small to be cached by itself on Anthropic or OpenAI.** At ~250-300 tokens it is
below the 512-token Anthropic floor and the 1,024-token OpenAI floor; the
cacheable unit is the client's system prompt/tools/context, and AgentSync's real
lever is not breaking them [J, from the provider minimums]. This is why section 6
does not promise large savings from prompt reordering.

## 8. Dated sources

Publication dates are from the page or paper when visible; otherwise the access
date is given. Vendor docs change; the access date is part of the citation.

### Caching and context engineering

1. [V] Anthropic, "Prompt caching," Claude Platform documentation, no visible
   publication date; accessed 2026-12-09. https://platform.claude.com/docs/en/build-with-claude/prompt-caching
2. [V] Anthropic, "How Claude Code uses prompt caching," Claude Code
   documentation, no visible publication date; accessed 2026-12-09.
   https://code.claude.com/docs/en/prompt-caching
3. [V] OpenAI, "Prompt caching," API documentation, no visible publication date;
   accessed 2026-12-09. https://developers.openai.com/api/docs/guides/prompt-caching
4. [V] OpenAI, "Keep the prefix unchanged," API documentation, no visible
   publication date; accessed 2026-12-09.
   https://developers.openai.com/api/docs/guides/keep-prefix-unchanged
5. [V] OpenAI, "Prompt Caching 101," Cookbook, no visible publication date;
   accessed 2026-12-09.
   https://developers.openai.com/cookbook/examples/prompt_caching101
6. [V] DeepSeek, "Context Caching," API docs, no visible publication date;
   accessed 2026-12-09. https://api-docs.deepseek.com/guides/kv_cache/
7. [V] DeepSeek, "Models & Pricing," API docs, no visible publication date;
   accessed 2026-12-09. https://api-docs.deepseek.com/quick_start/pricing/
8. [V] DeepSeek, "DeepSeek API introduces Context Caching on Disk, cutting prices
   by an order of magnitude," 2024-08-02.
   https://api-docs.deepseek.com/news/news0802/
9. [V] vLLM, "Automatic Prefix Caching," documentation, no visible publication
   date; accessed 2026-12-09.
   https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/
10. [V] vLLM, "Automatic Prefix Caching" (design), documentation, no visible
    publication date; accessed 2026-12-09.
    https://docs.vllm.ai/en/stable/design/prefix_caching/
11. [O] Yichao "Peak" Ji (Manus), "Context Engineering for AI Agents: Lessons
    from Building Manus," 2025-07-18.
    https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
12. [V] Anthropic, "Effective context engineering for AI agents," 2025-09-29.
    https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
13. [V] Anthropic, "Equipping agents for the real world with Agent Skills,"
    2025-10-16.
    https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills
14. [V] Anthropic, "Agent Skills" overview, Claude Platform documentation, no
    visible publication date; accessed 2026-12-09.
    https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
15. [V] SWE-agent, "Models" (prompt caching / cache_control), documentation, no
    visible publication date; accessed 2026-12-09.
    https://swe-agent.com/latest/config/models/
16. [PP] Hriday Ampavatina and Magdalini Eirinaki, "Evaluating KV-Cache Eviction
    Policies for LLM Agents: The Effect on the Shared System Prompt," arXiv
    2612.00909, 2026-12-01. https://arxiv.org/abs/2612.00909

### Role-specific prompts and harnesses

17. [E] John Yang et al., "SWE-agent: Agent-Computer Interfaces Enable Automated
    Software Engineering," NeurIPS 2024; arXiv 2405.15793, 2024-11-11.
    https://arxiv.org/abs/2405.15793
18. [V] SWE-agent, "Config files" (system/instance templates and default
    `cache_control` history processor), documentation, no visible publication
    date; accessed 2026-12-09. https://swe-agent.com/latest/config/config/
19. [V] OpenHands, "Skills Overview," documentation, no visible publication date;
    accessed 2026-12-09. https://docs.openhands.dev/overview/skills
20. [V] OpenHands, "Agent Skills & Context," SDK guide, no visible publication
    date; accessed 2026-12-09. https://docs.openhands.dev/sdk/guides/skill
21. [V] Anthropic, "Create custom subagents," Claude Code documentation, no
    visible publication date; accessed 2026-12-09.
    https://code.claude.com/docs/en/sub-agents
22. [V] Anthropic, "How and when to use subagents in Claude Code," Claude
    resources article, 2026-04-07.
    https://claude.com/resources/articles/subagents-in-claude-code
23. [V] OpenAI, "Custom instructions with AGENTS.md," ChatGPT/Codex
    documentation, no visible publication date; accessed 2026-12-09.
    https://learn.chatgpt.com/docs/agent-configuration/agents-md
24. [V] Cursor, "Rules," documentation, no visible publication date; accessed
    2026-12-09. https://cursor.com/docs/rules
    (The copy returned in this environment is branded "Grok Build" while
    documenting the same four Cursor rule types; only the rule-type behavior is
    cited.)
25. [V] Aider, "Chat modes," documentation, no visible publication date;
    accessed 2026-12-09. https://aider.chat/docs/usage/modes.html
26. [E/V] Aider, "Separating code reasoning and editing," 2024-09-26.
    https://aider.chat/2024/09/26/architect.html
27. [O/V] Anthropic, "How we built our multi-agent research system," 2025-06-13.
    https://www.anthropic.com/research/multi-agent-research-system
28. [O] Walden Yan (Cognition), "Don't Build Multi-Agents," 2025-06-12.
    https://cognition.com/blog/dont-build-multi-agents
29. [V] Anthropic, "Building effective agents," 2024-12-19.
    https://www.anthropic.com/research/building-effective-agents
30. [E] Mingqian Zheng, Jiaxin Pei, Lajanugen Logeswaran, Moontae Lee and David
    Jurgens, "When 'A Helpful Assistant' Is Not Really Helpful: Personas in
    System Prompts Do Not Improve Performances of Large Language Models,"
    Findings of EMNLP 2024, pages 15126-15154, November 12-16, 2024; arXiv
    2311.10054. https://aclanthology.org/2024.findings-emnlp.888/

### Model/tier adaptation

31. [E] Jason Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large
    Language Models," NeurIPS 2022; arXiv 2201.11903, 2022-01-28.
    https://arxiv.org/abs/2201.11903
32. [E] Jason Wei et al., "Emergent Abilities of Large Language Models," arXiv
    2206.07682, 2022-10-26. https://arxiv.org/abs/2206.07682
33. [E] Cheng-Ping Hsieh et al. (NVIDIA), "RULER: What's the Real Context Size of
    Your Long-Context Language Models?," COLM 2024; arXiv 2404.06654, 2024-04-09.
    https://arxiv.org/abs/2404.06654
34. [E] Nelson F. Liu et al., "Lost in the Middle: How Language Models Use Long
    Contexts," TACL 2024; arXiv 2307.03172, 2023-07-06.
    https://arxiv.org/abs/2307.03172
35. [E] Jia He, Mukund Rungta, David Koleczek, Arshdeep Sekhon, Franklin X Wang
    and Sadid Hasan, "Does Prompt Formatting Have Any Impact on LLM
    Performance?," arXiv 2411.10541, 2024-11-15.
    https://arxiv.org/abs/2411.10541
36. [E] Zhi Rui Tam, Cheng-Kuang Wu, Yi-Lin Tsai, Chieh-Yen Lin, Hung-yi Lee and
    Yun-Nung Chen, "Let Me Speak Freely? A Study on the Impact of Format
    Restrictions on Large Language Model Performance," EMNLP 2024 Industry
    Track. https://aclanthology.org/2024.emnlp-industry.91/
37. [E] Daniel Jaroslawicz, Brendan Whiting, Parth Shah and Karime Maamari, "How
    Many Instructions Can LLMs Follow at Once?," arXiv 2507.11538, 2025-07-15.
    https://arxiv.org/abs/2507.11538
38. [O] Peter Belcak et al. (NVIDIA), "Small Language Models are the Future of
    Agentic AI," arXiv 2506.02153, 2025-06-02.
    https://arxiv.org/abs/2506.02153

### Project files cited

39. `Docs/Handoffs/AUDIT-002-agent-prompts.md`, 2026-12-09 (executive summary,
    §4.1-§4.2, §4.6, §6 ranks 6-8, §9 items 5-6).
40. `Docs/Plans/PLAN-004-agy-headless.md:393-401` (planned `agy` reuses
    `build_prompt` unchanged; prompt is ~1 KB).
41. `Docs/Tasks/TEMPLATE.md:1-63` (task schema).
42. `Docs/Architecture.md:60-101` (D20-D33, especially D21, D23, D24, D25, D31).

## 9. Verification, changed files, tests, limitations, acceptance

### Work performed

- Read the task card and the files it names: `src/agent_sync/delegate.py`,
  `src/agent_sync/context.py`, `src/agent_sync/hooks.py`,
  `src/agent_sync/data/providers.json`, `Docs/Handoffs/AUDIT-002-agent-prompts.md`,
  `Docs/Tasks/TEMPLATE.md`, `Docs/Architecture.md`, `Docs/Plans/PLAN-004-agy-headless.md`
  (prompt section), `src/agent_sync/data/delegate_skill.md`,
  `src/agent_sync/data/codex_skill.md`, `src/agent_sync/usage.py`,
  `src/agent_sync/hub.py:1100-1119`, and the prompt tests in
  `tests/test_delegate.py`.
- Ran live Exa MCP searches and fetches for the caching, harness, persona,
  format, instruction-density and long-context sources listed in section 8. No
  permission denials; no failed lookups. Some documentation pages have no
  visible publication date; those are marked with the access date.
- Did not start a live Claude Code, Codex or Antigravity session, did not
  delegate, and did not run `agent-sync delegate`.

### Changed files

- `Docs/Handoffs/SEARCH-010-static-vs-role-prompts.md` (this file, new).
- No source, test, configuration, skill, architecture, task, README or other
  documentation file was modified.

### Tests

- Required tests: none (`Docs/Tasks/SEARCH-010-static-vs-role-prompts.md:46-48`).
  No pytest run was required or performed.
- Read the handoff back after saving (done).

### Limitations and unresolved issues

- **Vendor docs are not independent evidence.** Anthropic, OpenAI, DeepSeek,
  vLLM, Claude Code, OpenHands, Codex and Cursor documentation describes how the
  products behave, not controlled measurements of prompt effectiveness.
- **No AgentSync-specific measurement.** The tier/task-type/caching
  recommendations are not A/B tested on AgentSync tasks. The report proposes a
  measurement path (R4 and section 6.5) rather than claiming an effect.
- **Client behavior is unverified.** How Claude Code orders the hook snapshot
  relative to the launch prompt, whether `--allowedTools` path rules alter the
  provider request prefix, whether the qwencloud gateway forwards `cache_control`,
  and whether Codex/Antigravity read their instruction files are [U].
- **The persona study is factual QA, not coding.** Its negative result removes a
  common assumption but does not prove a code-reviewer persona is useless.
- **Aider's 85% is a vendor benchmark,** not a peer-reviewed result; the exact
  baseline and task distribution matter.
- **The 2026 KV-cache eviction paper is a preprint** and replays one step of
  recorded SWE-agent sessions; it does not measure task success.
- **Model names and prices are time-sensitive.** The report uses the docs as
  read on 2026-12-09; provider pricing and minimums change.
- **Line numbers drift.** They are current at `07a2865` plus the untracked
  `Docs/` files.
- **The Cursor docs copy returned here is branded "Grok Build."** Only the
  four-rule-type behavior is cited; the branding is noted in the source entry.

### Acceptance criteria check

| Criterion | Result |
|---|---|
| 1. The handoff exists with every required section and dated source URLs | Pass: sections 1-8, sources in section 8 with dates or access dates |
| 2. Recommendations directly answer static vs. role/tier-specific prompts | Pass: section 6.1 states "static core + small deterministic mode/tier/task-type suffixes; no full role variants or personas"; section 6.2 maps every element |
| 3. Opinion and evidence are labelled separately | Pass: [E]/[PP]/[V]/[O] for evidence; [J]/[P] for judgment and proposals; [U] for unverified behavior |
| 4. Read the handoff back after saving | Pass: done |
| 5. Only the allowed file is modified | Pass: this handoff only |
| 6. Do not commit, do not delegate further | Pass: no commit, no delegation |