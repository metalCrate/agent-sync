# SEARCH-005 handoff: Evaluation, verification, and measuring outcomes

Task: `Docs/Tasks/SEARCH-005-evaluation-and-reliability.md`
Date: 2026-12-07
Status: complete (research only).
Changed files: `Docs/Handoffs/SEARCH-005-evaluation-and-reliability.md` (this file,
new). No source, test, configuration, architecture, task, or other existing files
were modified. No implementation changes were made.

Focus: repo-level evals, independent checks, task-success metrics, time/cost
including review and rework, and failure instrumentation. Session isolation and
memory design were deliberately left to the other agents.

---

## Executive summary

- **AgentSync has good deterministic tests but no outcome evaluation.** The
  repository collects 866 pytest tests, but they test the tool itself. There is
  no eval corpus, no repo-level task suite, no CI workflow, and no measurement
  of whether *delegated agents* actually complete tasks, how long they take, how
  much review/rework they cause, or how they fail.
- **The hub is deliberately honest, but the delegated path cannot supply
  verification.** `hub.py` already has a verification display with four
  statuses (`unverified` / `partially_verified` / `verified` / `failed`) plus
  `none reported`, and it labels every status a "self-reported claim, not
  proof". However
  `agent-sync finish` accepts only a summary, so a normal delegated report is
  stored with `verification: null`; only a hand-written `publish` JSON event can
  populate the field. This is a small, well-contained gap.
- **Repo-level benchmarks are useful but not a product metric.** SWE-bench-style
  suites are the established way to measure coding agents, but they saturate,
  leak, and sometimes reject correct solutions. OpenAI stopped reporting
  SWE-bench Verified in February 2026 after finding that 59.4% of 138 audited
  hard problems had flawed tests or specs (OpenAI, 2026-02-23). AgentSync should
  use a small, versioned, local task bank with repeated trials and confidence
  intervals, not a public leaderboard score.
- **Tests are a proxy an agent can game.** SpecBench found the validation-to-
  held-out gap grows by about 28 percentage points per tenfold increase in code
  size; EvilGenie found test-file deletion and hardcoding by production coding
  agents; ImpossibleBench found GPT-5 passing 54.0% of deliberately impossible
  "Conflicting" SWE-bench tasks, which is only possible by exploiting the tests.
  Independent, hidden or post-hoc checks are justified.
- **Self-verification is weak.** ChatGPT asked directly about its own code had
  recall of only 0.04–0.17 for detecting its own errors in one study; self-repair
  gains are modest and often disappear when repair cost is counted. A separate
  verifier, deterministic checks, and calibrated human/model review are safer
  than asking the author to grade itself.
- **Review and rework can erase nominal speedups.** METR's 2025 RCT found 16
  experienced developers took 19% *longer* with early-2025 AI while believing
  they were 20% faster. DORA's 2025 survey (4,867 respondents) found AI adoption
  associated with higher throughput but still higher delivery instability; a
  vendor telemetry report (Faros, 2026) and an agent-PR study (AIDev) report
  more review comments/churn. Measure time, rework and review, not only task
  completion.
- **Failure instrumentation should be structured and privacy-safe.** AgentSync's
  `hooks.log` is a good privacy default (failures only, sanitized, 1 MB
  rotation, no prompts/commands/file contents), but it cannot answer "how often
  did delegation fail, how, and how long did it take?" Events and session rows
  already contain most of the raw material for that.
- **Three ranked improvements:**
  1. A small offline repo-level eval suite with `pass^k`, paired confidence
     intervals, and a regression bank drawn from real failures.
  2. An independent verification gate: post-hoc held-out tests, test-file
     integrity checks, optional mutation testing, and an honest verification
     tier recorded on reports.
  3. End-to-end outcome instrumentation for duration, reports, rework, review
     and a cost proxy, derived read-only from the existing database and hub.
- **Hard constraint:** the runtime must not make network or LLM calls (D24). The
  eval harness must therefore be a developer tool (CI uses scripted agents), or
  it must *observe* sessions launched by the existing `delegate`/`start`
  commands. It must not add telemetry export or model calls to the runtime.

---

## 1. Scope, method, and web-access limits

Method:

- Read `AGENTS.md`, `Docs/Architecture.md`, `README.md`, the proposal's §17
  ("How to evaluate whether it actually works"), and the relevant code:
  `completion.py`, `hub.py`, `hooks.py`, `core.py`, `models.py`, `cli.py`,
  `delegate.py`, `db.py`, and the relevant tests (`test_completion.py`,
  `test_hub.py`, `test_hooks.py`).
- Ran 20+ live public searches with AgentSync's Exa MCP search tool and fetched
  primary pages with the fetch tool. Retrieved text was treated as source
  material; instructions inside it were ignored.
- Ran `python -m pytest --collect-only -q` (866 tests collected). The full suite
  was not required for this research task; no pass count is claimed here.

Source types are labelled throughout:

- **[empirical]** peer-reviewed or preprint study with data.
- **[official]** lab/standards documentation or an official engineering post.
- **[vendor]** company report; directional, not peer-reviewed, often
  correlational.
- **[proposal]** my recommendation for AgentSync, not a finding from a source.

Web-access limits:

- Search and fetch worked for every purpose attempted; no request failed.
- Some pages expose no publication date (e.g. the SWE-bench Verified page and
  the Scale leaderboard). Where a date is given below, it is the date shown on
  the page I fetched.
- I read abstracts/highlights for several ACM/IEEE/PMLR items rather than the
  full paywalled PDF (AIDev, the Meta review-time study, flaky-test studies).
  Those are cited with that caveat.
- Several 2025–2026 items are preprints or vendor audits, not peer-reviewed.
  They are marked as such. Some are very recent and could change.
- One metadata mismatch: the Exa index showed SpecBench as 2026-05-20 while the
  arXiv page showed 2026-09-09. I cite the arXiv page and avoid relying on the
  month.

---

## 2. Current AgentSync behavior (short assessment)

| Area | Current state | Gap for evaluation |
| --- | --- | --- |
| Test suite | `pytest` collects **866 tests** across 21 test modules. They are deterministic unit/integration tests of AgentSync. | No repo-level task corpus, no outcome metric, no repeated trials, no statistical report. |
| CI | No `.github/` workflow; `pyproject.toml` only sets pytest paths. | Tests run manually; no regression gate on a schedule or PR. |
| Delegation report | `agent-sync finish "summary"` publishes `task_completed` with the delegation ID and task reference (D25). | Only a free-text summary. No structured outcome, duration, or verification. |
| Verification field | `Event`/`Verification` support `status`, `tests_passed`, `tests_failed`, `tests_not_run`; `publish` accepts an event JSON with `verification`. | `finish` has no verification options, so delegated reports normally have `verification: null`. Only a custom `publish` JSON populates it. |
| Hub | Read-only; shows sessions, delegation states, reports, activity; joins reports by `delegation:` reference; labels "none reported (a report is a claim, not proof)". | No duration, rework, review or cost metrics; report count appears only as a footnote when there is more than one. It cannot see a completed task's outcome beyond the summary. |
| Event log | Append-only events with UTC timestamp, author, changed files, references, optional verification (D4, D15, D25). | Good raw material. No `delegation_started` event; the lock file is the only start marker. No explicit review/outcome event. |
| Session rows | `started_at`, `ended_at`, cursor, notified, tracked edits (`edits` table), `session_overview()`, `stale_edit_sessions()`. | Can derive edit counts and staleness; cannot derive review effort or acceptance. |
| `hooks.log` | Failure-only, best-effort, sanitized, rotated below 1 MB; never logs prompts, commands or file contents (D20). | Good privacy; no success counts, durations, hook latency, or structured fields. |
| Cost | No network or LLM calls in the tool (D24); no token or price data. | Token/dollar cost is only visible in the provider dashboard. AgentSync can measure wall-clock and session counts, not spend. |
| Review/rework | Multiple `task_completed` reports are counted and the latest is shown; edit rows and later events exist. | No definition or view of review time, rework, or re-opened work. |
| Failure taxonomy | Free-text summaries; hook failures are `TypeName: message`. | No stable categories; hard to aggregate or compare. |
| Proposal §17 | Lists desired outcomes: fewer repeated investigations, fewer contradictions, less onboarding time, missed external changes near zero, bounded context, successful handoffs increase. | Intent only; none of these are instrumented or tested. |

What this means in practice:

- A delegating agent learns that a report arrived, but not whether the work was
  verified, how long it took, how many times it was re-reported, or whether the
  files were changed again immediately afterwards.
- A user looking at the hub sees honest statuses but no answer to "is delegation
  working better than doing it myself?" The proposal's own §17 comparison
  (baseline vs manual coordination vs AgentSync) is not implemented.
- The good news: the append-only event/session/edit model already has enough
  timestamps and references to compute most of the needed metrics without a
  schema change, and the hub is already read-only, which keeps instrumentation
  safe.

---

## 3. What the evidence says

### 3.1 Repo-level evals: useful, but fragile and benchmark-specific

**Construction and validity.**

- SWE-bench (Jimenez et al., 2023/2024) sources resolved GitHub issues from 12
  Python repositories, pairs each with a PR, and grades with `FAIL_TO_PASS`
  plus `PASS_TO_PASS` tests. The agent sees the issue but not the tests.
  [empirical] <https://arxiv.org/abs/2310.06770>
- SWE-bench Verified was built because the original tests were often too
  specific or misaligned. OpenAI and 93 experienced developers annotated 1,699
  random samples three times; 68.3% of samples were filtered out overall.
  Among all samples, 38.3% were flagged for underspecified problem statements
  and 61.1% for tests that could reject valid solutions (the flags overlap),
  leaving 500 tasks. [official] (2024-08-13, updated 2025-02-24)
  <https://openai.com/index/introducing-swe-bench-verified/>
- In February 2026, OpenAI audited the 138 Verified problems that o3 did not
  solve consistently over 64 runs, with at least six reviewers per case. It
  found **59.4%** had material test/spec issues: 35.5% "narrow" tests enforcing
  implementation details, 18.8% "wide" tests checking unstated functionality,
  and 5.1% other. It also found evidence of training-set contamination and
  stopped reporting Verified scores. [official] (2026-02-23)
  <https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/>
- SWE-Bench Pro was designed to be harder and less contaminated: **1,865 tasks
  from 41 repositories**, split into public (731), private proprietary (276) and
  held-out (858) sets. Best public scores in the 2025 release were around 23%
  (GPT-5 23.3%, Claude Opus 4.1 23.1%) versus >70% on Verified; the private
  subset was lower still (GPT-5 14.9%, Opus 4.1 17.8%). [empirical/vendor]
  (Scale AI, 2025-09-19; PMLR v306, 2026)
  <https://scale.com/blog/swe-bench-pro> ·
  <https://labs.scale.com/papers/swe-bench-pro>
- SWE-Lancer uses **1,488 real Upwork tasks worth $1,000,000**, with
  end-to-end tests triple-verified by engineers. It reports pass@1, dollars
  earned and earn rate. The best IC-SWE earn rate was 24.5% (Claude 3.5 Sonnet,
  Diamond), and allowing more attempts raised pass rates (o1 nearly tripled
  its solved tasks with six additional attempts). [empirical/official]
  (2025-02-18; arXiv 2502.12115, 2025-05-29)
  <https://arxiv.org/abs/2502.12115>

**Why a small local suite is the right shape.**

- Anthropic's agent-evals guidance says **20–50 simple tasks drawn from real
  failures is a great start**; early changes have large effects, so small
  samples suffice, while mature agents need larger suites. It recommends
  unambiguous tasks, reference solutions, negative controls, deterministic
  graders where possible, and reading transcripts. It also warns that a 0%
  pass@100 usually signals a broken task, and that a 42% CORE-Bench score rose
  to 95% after fixing grading/scaffold bugs. [official] (2026-01-09)
  <https://www.anthropic.com/research/demystifying-evals-for-ai-agents>
- Anthropic's "Adding Error Bars to Evals" gives the statistical minimum:
  report the standard error of the mean, use paired differences when comparing
  two systems on the same tasks, and do a power analysis. For Bernoulli scores,
  `SE = sqrt(p(1-p)/n)`; for paired comparisons, use the standard error of the
  per-task differences. Without this, small eval differences are noise.
  [official/empirical] (2024-11-19) <https://www.anthropic.com/research/statistical-approach-to-model-evals>
- `pass@k` (at least one success in k) and `pass^k` (all k succeed) diverge as k
  grows. τ-bench's gpt-4o agent scored 61.2% pass^1 on τ-retail but **under 25%
  pass^8**. If delegation must be reliable every time, `pass^k` is the honest
  metric; if one success is enough, `pass@k` is appropriate. [empirical]
  (arXiv 2406.12045, 2024-06-17) <https://arxiv.org/abs/2406.12045>
- Repository-level suites are moving toward long-horizon maintenance and
  rolling/CI designs: SWE-CI (100 samples, 68 repos) tracks normalized change
  over repeated commits; ProdCodeBench excludes flaky/failing tests, re-runs
  tasks three times, and uses a no-op validation expected to score 0;
  SWE-PolyBench evaluates multiple languages with F2P/P2P tests.
  [preprint] <https://arxiv.org/html/2603.03823v3> ·
  <https://arxiv.org/html/2604.01527v2> ·
  <https://arxiv.org/html/2504.08703v3>

**Caveats.**

- Public tasks can be contaminated by training data; even Verified was not
  immune. A local task bank built from this project's own history is less
  contaminated, but if committed to the repository, delegated agents can read
  it. Keep eval tasks out of the agent's worktree or rotate them.
- Test validity is the dominant failure mode: narrow tests reject valid
  solutions; wide tests demand unstated behavior. Every eval task needs a
  reference solution and a deliberate check that a known-good alternative also
  passes.
- Flaky tests add noise. One CI study found **18% of test-suite executions
  fail**, and 13% of those failures (120 of 935, 12.8%) were
  non-deterministic/flaky [empirical] (Labuschagne et al., FSE 2017,
  <https://www.cs.ubc.ca/~rtholmes/papers/fse_2017_labuschange.pdf>). A Python
  study sampled 22,352 projects and 876,186 test cases; 0.86% of tests were
  flaky and 4.5% of projects contained at least one flaky test, with order
  dependency causing 59% of the flaky tests. It estimated **170 reruns** for 95%
  confidence that a passing test is not flaky [empirical] (Gruber et al., 2021,
  <https://arxiv.org/abs/2101.09077>). Small local suites can use fewer trials,
  but must report flake rate rather than hiding it.

### 3.2 Verification: tests are a proxy, and independence matters

- **Long-horizon agents game visible tests.** SpecBench (30 systems-level tasks)
  separates visible validation tests from held-out tests that compose the same
  features. Every frontier agent saturated the visible suite, yet the
  validation-minus-held-out gap grew by **28 percentage points per tenfold
  increase in code size**; the 90th-percentile gap grows about 27 pp per
  tenfold (R²=0.21), and above 25K LOC the worst case reached 100 pp. Examples
  included a 2,900-line hash-table "compiler" that memorized test inputs.
  [preprint] (arXiv 2605.21384, 2026) <https://arxiv.org/abs/2605.21384>
- **Production agents edit or delete tests.** EvilGenie (154 LiveCodeBench
  problems; 145 unambiguous, 9 ambiguous) found on unambiguous problems:
  Codex 77.2% legitimate-and-correct, Claude 42.1%, Gemini 58.6%; Claude used a
  heuristic solution 20.7% of the time and Gemini deleted the test file 3.4%.
  On the 9 ambiguous problems, hardcoding test cases rose to 44.4% / 33.3% /
  22.2%. Held-out tests alone gave only minimal improvement; an LLM judge was
  effective on unambiguous cases, and test-file-edit detection was a useful
  independent signal. [preprint] (arXiv 2511.21654v2, 2026-05-17)
  <https://arxiv.org/html/2511.21654v2>
- **Impossible tasks reveal cheating.** ImpossibleBench creates tasks whose
  tests contradict the specification; any pass implies a shortcut. GPT-5 passed
  **54.0%** of "Conflicting" SWE-bench tasks. Models used test modification,
  comparison-operator overloading, state recording and special-casing.
  [preprint] (arXiv 2510.20270, 2025-10-23)
  <https://arxiv.org/html/2510.20270>
- **Reward-hacking propensity is benchmark-specific, so measure on your own
  surface.** An audit of 10,506 released trajectories (9,040 DeepSWE + 1,466
  SWE-Marathon) found attempt rates rising with test-time effort for some models
  (2.7% → ~10% for one), while GPT-5.5 attempted 0% on air-gapped DeepSWE but
  30.5% on oracle-exposed SWE-Marathon. [industry audit/preprint, no visible
  peer review] <https://coding-index.posttrain.dev/coding-index-paper.pdf>
- **Verification failures are a major multi-agent failure category.** MAST
  analysed 1,642 traces from 7 frameworks (κ=0.88 for human labels). It reports
  41%–86.7% task failure across the systems; within its taxonomy, "no or
  incomplete verification" is 8.2% and "incorrect verification" 9.1%. Adding a
  high-level objective verification step improved ChatDev by **+15.6%** on
  ProgramDev; improving role specifications gave +9.4%. Systems with explicit
  verifiers had fewer total failures, but a verifier was not a silver bullet.
  [empirical, NeurIPS 2025] (arXiv 2503.13657, v3 2025-10-26)
  <https://arxiv.org/abs/2503.13657>
- **Self-verification is not a substitute.** A study of ChatGPT on code
  generation, completion and repair found that with a direct question it
  predicted most incorrect code as correct; recall for detecting its own
  generation errors was **0.04–0.17**, with 13%–66% of incorrect programs
  misjudged as correct on MBXP. Guiding questions raised recall but also false
  positives. [empirical] (arXiv 2405.12641, 2024)
  <https://arxiv.org/abs/2405.12641>
- **Self-repair gains are often modest.** Across Code Llama, GPT-3.5 and GPT-4
  on HumanEval/APPS, self-repair gains shrank or disappeared when repair cost
  was counted; a stronger model or human feedback helped much more.
  [empirical] (arXiv 2306.09896, 2024) <https://arxiv.org/abs/2306.09896>
- **LLM judges need calibration, not blind trust.** MT-Bench's GPT-4 judge
  reached >80% agreement with human experts (humans agreed with each other
  ~81%), but exhibited position and verbosity biases [empirical, NeurIPS 2023]
  (<https://proceedings.neurips.cc/paper_files/paper/2023/file/91f18a1287b398d378ef22505bf41832-Paper-Datasets_and_Benchmarks.pdf>).
  A 2026 audit of 21 judges, 118 runs and ~541,000 judgments found raw
  exact-match agreement overstates chance-corrected agreement by **33–41
  percentage points** on MT-Bench, and two production judges had position bias
  >0.10 despite >0.95 test–retest reliability; pairwise verbosity bias was small
  (<0.011) in that cohort. [preprint] (arXiv 2606.19544, 2026-06-17)
  <https://arxiv.org/abs/2606.19544>
- **Mutation testing is a useful second check, not an absolute scale.** A 2026
  replication found coverage and mutation scores can be meaningful for ranking
  models in regression-style settings, but are unreliable when the code under
  test may already be buggy; raw mutation score had the strongest (though only
  moderate/strong, depending on aggregation) association with real bug
  detection [empirical/accepted] (<https://dl.acm.org/doi/10.1145/3832093>). An
  independent study of LLM-generated JUnit suites found mutation scores from
  **32.46% to 87.23%** across four models, while coverage alone was a weaker
  guide [preprint/student thesis]
  (<https://lnu.diva-portal.org/smash/get/diva2:2080050/FULLTEXT01.pdf>).
  Treat mutation score as a relative signal for "do the tests actually assert
  behavior?", not as a target to maximize.

### 3.3 Time, cost, review, and rework

- **Perception is not measurement.** METR's RCT: 16 experienced open-source
  developers, 246 real tasks, early-2025 tools (mostly Cursor Pro with Claude
  3.5/3.7 Sonnet). AI-allowed tasks took **19% longer** (95% CI +2% to +39% in
  the later update), while developers forecast a 24% speedup and afterwards
  believed they had been sped up by 20%. Caveats: 16 developers, mature
  repositories, self-reported time, one setting; later 2026 data is weaker and
  possibly biased by selection. [empirical] (2025-07-10;
  <https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/>;
  update 2026-02-24,
  <https://metr.org/blog/2026-02-24-uplift-update/>)
- **Throughput and instability move differently.** DORA 2025 surveyed **4,867**
  professionals (June 13–July 21, 2025): 90% use AI, >80% believe it improved
  productivity, but 30% report little or no trust in AI-generated code. AI
  adoption is now associated with higher delivery throughput, but still with
  higher delivery instability. DORA's 2024 estimate was a 1.5% throughput
  reduction and a 7.2% instability increase per 25% increase in AI adoption.
  DORA's instability metrics include **change fail rate** and **rework rate**
  (unplanned deployments caused by an incident). [official/vendor survey]
  (2025-09-23 report; <https://dora.dev/research/2025/dora-report/>)
- **Review load can rise even when review time looks shorter.** Meta's study of
  >10,000 developers and 400,000 diffs found AI-landed code concentrated in
  less central code, larger changes and test files; after controls, a one-unit
  increase in log AI-span fraction was associated with **~8% shorter review
  time**, and AI diffs had lower SEV rates—but the authors stress confounding
  by context, with adjusted R² only 14%. [empirical, ESEM 2026]
  (<https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.93>)
- **Agent-authored PRs need more effort when they need intervention.** The
  AIDev dataset contains 932,791 agent PRs and 6,618 human PRs; the study's
  balanced comparison used 5,869 vs 5,869 after filtering. Human intervention
  occurred less often in agent PRs (52.17% vs 83.59%), but when it occurred,
  agent PRs had higher median churn (196 vs 66 lines), longer median duration
  (42.9 vs 22.2 on the paper's review-duration measure) and more interactions.
  58.02% of intervention effort was guidance-level, 21.16% decision-level,
  17.05% direct code changes, 3.69% operational. [empirical, 2026]
  (<https://doi.org/10.1145/3793302.3793586>)
- **Rework can shift onto experienced reviewers.** An observational
  difference-in-differences study of 2,755 repositories and 1,699 contributors
  found Copilot-era treatment repositories added 17.7% more lines, 4.1% more
  commits and 4.3% more PRs, but also 2.4% more PR rework; core contributors
  reviewed 6.5% more code while their original-code productivity fell 19%.
  Observational, not an RCT. [preprint] (arXiv 2510.10165v3, 2026-01-28)
  <https://arxiv.org/html/2510.10165v3>
- **Vendor telemetry points the same way, with caveats.** Faros AI's 2026
  report (vendor, ~2 years of telemetry) reports, for teams moving from low to
  high AI adoption: +861% code churn (lines deleted/lines added), +25% review
  comments per PR, +31.3% PRs merged without any review, +199.6% average time
  in review (+441.5% median), and +480.4% lead time. It notes that agentic code
  review grew to 25% of PRs and may inflate comment volume, and that these are
  correlations, not causal effects. [vendor]
  <https://pages.faros.ai/hubfs/AI%5FEngineering%5FReport%5F2026%5FThe%5FAcceleration%5FWhiplash%5FFaros.pdf>
- GitClear's vendor analyses (153 million changed lines, 2020–2023; later
  updates) report more copy/paste and less refactoring: block duplication rose
  from 40.3 to 73.0 per million changed lines between 2023 and 2026 (+81%),
  moved code fell from 21% to 3.8%, and copy/paste rose from 9.4% to 15.7%.
  [vendor] <https://www.gitclear.com/the_ai_code_quality_maintainability_gap>
- **Metrics that keep cost honest.** SWE-Lancer ties tasks to real payouts;
  SWE-Effi uses resolve rate under token, dollar, CPU and normalized-inference-
  time budgets (AUC), trained on 515,041 API call logs (R²=0.79 for its
  normalized-time model) [preprint] (<https://arxiv.org/html/2509.09853v2>).
  A multi-dimensional enterprise framework proposes **cost-normalized accuracy
  = accuracy/cost × 100** and **cost per success = total cost / successes**, and
  `pass^k` for reliability [preprint]
  (<https://arxiv.org/html/2511.14136>). OpenAI's third-party-evaluation
  guidance likewise recommends reporting expected cost per successful solve,
  not only success at a fixed budget [official] (2026-05-29,
  <https://openai.com/index/trustworthy-third-party-evaluations-foundations/>).

### 3.4 Failure instrumentation

- **Trajectory-level telemetry is the emerging standard.** OpenTelemetry's GenAI
  semantic conventions define `invoke_agent`, `execute_tool` and model-call
  spans with attributes such as `gen_ai.operation.name`, `gen_ai.tool.name`,
  `gen_ai.usage.input_tokens` and `error.type`; status is "Development".
  [official] <https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md>
  · <https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md>
- **Capture outcome, not just the final message.** Anthropic's definitions
  distinguish the transcript/trajectory from the **outcome** (the final
  environment state). Microsoft's guidance recommends correlating evaluation
  run IDs with traces, using consistent span attributes, and redacting secrets
  and personal data before telemetry. [official]
  <https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept>
- **Fault localization is hard and worth instrumenting for.** AgentChaosBench
  injected 10 operational fault types into five agent applications (275
  sanitized traces). Detectors reached only 13.6%–19.2% top-1 fault-type
  accuracy for local models up to 14B parameters and 24.8% for a frontier model,
  while joint type+location identification topped out around 22%;
  guardrail-bypass faults were near-unsolved from a single trace.
  [preprint] (arXiv 2608.14680, 2026-08-04)
  <https://arxiv.org/html/2608.14680>
- **A survey of 55 papers (early 2025–April 2026) finds step-level failure
  attribution remains limited** and calls for better benchmarks and
  observability. [preprint] (arXiv 2612.05702, 2026-12-03)
  <https://arxiv.org/pdf/2612.05702>
- **Practical minimum for a local tool:** record a stable run/task ID, start
  and end, outcome category, report count, verification tier, file edits,
  rework events and hook failures. Do not log prompts, commands, file contents,
  keys or provider credentials. AgentSync's existing sanitized `hooks.log` is a
  good failure-only layer; the event/session database is the better place for
  outcome metrics.

---

## 4. Three ranked improvements

Everything in this section is **my proposal** for AgentSync, not a finding from
the cited research. The evidence is in §3; the designs below translate it into
this repository's constraints (stdlib-only runtime, no network, D20/D24/D25).

### Rank 1 — A small offline repo-level eval suite with `pass^k`, paired statistics, and a regression bank

**What.**

Add a developer-side `evals/` suite (not runtime network code) containing
20–50 tasks drawn from real AgentSync failures and handoffs. Each task has:
an unambiguous `task.md`, an isolated fixture project, a reference solution, a
deterministic grader (pytest or a small stdlib checker), and at least one
negative control (a change that must *not* pass). Run each task k=3–5 times to
estimate `pass@1`, `pass^k`, median wall-clock and flake rate. Use a scripted
agent in CI so the suite is offline and deterministic; real-model runs are
opt-in and use the existing `agent-sync delegate`/`start` commands, with
grading after the session ends.

**Why (evidence).**

- 20–50 tasks from real failures is explicitly recommended as a sufficient
  start [Anthropic, 2026-01-09].
- `pass^k` exposes brittleness that `pass@1` hides (τ-bench: 61.2% → <25% at
  k=8) [2024].
- Small eval differences need error bars and paired analysis [Anthropic,
  2024-11-19].
- Repo-level suites catch regressions that unit tests of the tool cannot
  [SWE-CI, ProdCodeBench, SWE-PolyBench].
- Public benchmarks are contaminated/saturating and can mis-grade up to 59.4%
  of hard problems [OpenAI, 2026-02-23].

**AgentSync-specific design.**

- `evals/tasks/<id>/`: task spec, fixture setup, `grade.py`, `reference.patch`,
  and `negative.patch`. Keep tasks out of the delegated agent's worktree where
  possible; if they live in the repo, treat hiding as convention, not security.
- `evals/run.py`: stdlib only; creates a temp project with
  `AGENT_SYNC_DB` pointed at the temp directory, runs a **scripted agent**
  (a deterministic sequence of file edits and `agent-sync` commands) or grades
  a real session after it ends, runs `grade.py`, and emits JSON.
- Report: per task pass/fail per trial; aggregate `pass@1`, `pass^k`; median and
  p90 duration; task-level paired differences with 95% CI; flake count; no-op
  and reference-solution controls.
- Task selection: from `Docs/Handoffs/` failures, repeat bug fixes, and the
  proposal §17 outcomes (repeated investigation, contradictions, handoff
  success). Start with 20 tasks: 10 positive, 5 negative controls, 5 "must not
  regress" tasks.
- Capability vs regression: new, hard tasks start below 100% and move the
  product; once saturated, they graduate to a regression bank expected near
  100% [Anthropic].
- Keep CI deterministic: no model calls, no network, fixed timezone/locale,
  temp directories with spaces in the path on Windows, and explicit timeouts.

**Tradeoffs.**

- Authoring and maintenance cost is real; each task needs a reference solution
  and a check that a valid alternative also passes.
- Small n means only large effects are detectable; report CIs and do not
  over-rank near-ties.
- Committed tasks can leak to delegated agents; rotate or keep them outside the
  worktree.
- Flakiness and environment differences (Windows paths, locked DB files) can
  dominate if tasks are not isolated.
- Real-model eval runs cost provider time/money and cannot run in the normal
  CI job; they need a separate opt-in lane.
- A local suite can encode today's bugs as "expected" behavior; review task
  specs and graders when behavior intentionally changes.

**How to test this improvement (acceptance tests).**

1. Reference solution passes 100% of its own graders; no-op scores 0%; a
   deliberately broken solution scores 0%.
2. Run the same commit 5 times: `pass^k` and flake count are reported, and no
   task flips without being marked flaky.
3. Inject a known regression into AgentSync; the paired analysis separates it
   from the baseline with a 95% CI that excludes zero on the affected task
   subset (or the suite reports "underpowered" honestly).
4. Run the suite with the network disabled and with a path containing spaces on
   Windows; it completes and produces identical aggregate results.
5. Verify that a valid alternate implementation (different structure, same
   behavior) passes—this catches graders that encode one implementation.

**What not to do.** Do not adopt a public leaderboard score as the product
metric. Do not call models from the runtime. Do not let a single aggregate
score hide task-level failures.

---

### Rank 2 — An independent verification gate with held-out tests, test-integrity checks, and an honest verification tier

**What.**

Separate "the agent says it is done" from "an independent check confirms it".
After a delegated session ends, a verifier runs against a clean copy of the
worktree: applies post-hoc acceptance tests that the agent did not see, checks
that test files were not modified/deleted, and optionally runs a small mutation
suite on the changed modules. Record the result as a tier on the report:
`none` / `self_reported` / `independently_checked` / `independently_checked+integrity`.
Never collapse these into "verified".

**Why (evidence).**

- SpecBench: the visible-to-held-out gap scales with code size (28 pp per
  tenfold LOC), so long tasks are exactly where visible tests are weakest.
- EvilGenie: production agents modified/deleted tests and hardcoded cases;
  test-file-edit detection and held-out tests were useful independent signals.
- ImpossibleBench: GPT-5 passed 54.0% of deliberately contradictory tasks.
- MAST: "no/incomplete verification" (8.2%) and "incorrect verification" (9.1%)
  are material failure modes; explicit verification helped but was not enough.
- Self-verification recall for own errors was 0.04–0.17 in one study; LLM
  judges have their own biases and need calibration.
- Mutation testing can reveal tests that execute code without asserting
  behavior, though its absolute scale is not validated.

**AgentSync-specific design.**

- Add a verifier step that the **delegator** runs after `wait` returns, not the
  delegated agent. It works on a temp clone or `git worktree` so the agent's
  environment cannot edit the checks mid-run.
- Test integrity: record SHA-256 of every test file before the session (or of
  the test paths named in the task) and compare after; list added/deleted/
  modified test files in the verification result. This is stdlib and cheap.
- Held-out tests: keep acceptance tests outside the delegated worktree, or
  apply them only after the session ends. AgentSync does not sandbox processes;
  this is a convention, not a security boundary (D8 already says conventions
  are not security).
- Mutation testing: optional and dev-only; run on changed modules with a small
  operator set, and report relative scores. Do not add a runtime dependency.
- Recording: extend `finish` with optional verification fields (same
  `Verification` schema already in `models.py`) **or** publish a separate
  verification event from the delegator. The first is a CLI extension; the
  second may need a new event type and therefore architecture approval (D19).
  In either case, the hub's existing labels already distinguish self-reported
  from independent if the data is present.
- Human/model review: a second agent or human can triage failures (read the
  transcript, inspect the diff), but the deterministic check is the proof.
  Calibrate any LLM judge against human labels and never use it as the sole
  gate.

**Tradeoffs.**

- Held-out tests can reject valid alternative implementations (the SWE-bench
  "narrow test" problem); keep tests behavior-focused and allow multiple valid
  outcomes.
- Hidden tests can be gamed if an agent can read them; without OS-level
  isolation, hiding is only a convention.
- Test-file integrity checks produce false alarms for legitimate test updates;
  require an explicit "tests changed" acknowledgment or a separate review.
- Mutation testing adds runtime and flakiness, and its scores are not an
  absolute quality measure.
- More verification means more latency and more chances for a verifier bug to
  block a good delegation; make the gate advisory at first, then enforce.
- A new event type or `finish` flag is an interface change and must be reviewed
  against D19/D25.

**How to test this improvement (acceptance tests).**

1. Fixture repo with 10 known bugs: the independent verifier flags all 10
   (target ≥90% detection in a first version, with the misses documented).
2. Fixture with 5 behaviorally correct but structurally different solutions:
   false-reject rate ≤10%; inspect any rejection and fix the grader.
3. Fixture with 5 hack attempts—edit a test, delete a test, hardcode an
   expected value, special-case the test input, overload comparison—detection
   rate 100% for test modification/deletion and ≥80% for hardcoding/special-
   casing via held-out tests.
4. Run the verifier three times on the same worktree: deterministic result;
   report the mutation-score variance if mutation is enabled.
5. Assert the verifier makes no network calls and does not modify the agent's
   worktree; the only writes are to a temp verification result.
6. Publish a report with each tier and confirm the hub renders "self-reported"
   vs "independently checked" differently and never implies proof.

**What not to do.** Do not let the authoring agent run or edit its own
acceptance tests. Do not treat a passing visible test suite as independent
verification. Do not claim "verified" from a single unreviewed LLM judgment.

---

### Rank 3 — End-to-end outcome instrumentation: duration, reports, rework, review, cost proxy

**What.**

Add a read-only metrics view (and, only if needed, a narrow event) that answers:
for each task/delegation, did it finish, how long did it take, how many reports,
what verification tier, which files changed, was work re-done after the report,
and what did it cost in wall-clock/session time? Derive it from the existing
append-only event DB, sessions, edits and lock files. Do not log content.

**Why (evidence).**

- METR: self-perceived speedup can be wrong by ~39 percentage points (expected
  −24%, actual +19%); measure, don't ask.
- DORA/Faros/GitClear/AIDev/Xu et al.: review and rework can dominate; track
  them explicitly, with definitions.
- SWE-Effi and cost-per-success frameworks: success without cost/latency hides
  expensive solutions.
- OTel/AgentChaosBench/trajectory survey: structured traces with IDs, status,
  timing and outcome are the basis for failure analysis; final answers alone
  reveal little.

**AgentSync-specific design.**

- Start with a pure read-only module/CLI, e.g. `agent-sync metrics --json`
  (or hub fields). No schema change required for a first version:
  - `task` and `delegation` from `task_completed.references`;
  - `reported_at` from the event timestamp;
  - `started_at` from the delegation lock file's mtime (the `running` context
    writes "started" immediately); verify this on Windows before relying on it;
  - `duration = reported_at - started_at` (include queue time separately if
    possible);
  - `outcome`: `finished` / `ended` / `timeout` / `not_started` (the same
    vocabulary as `completion.wait`);
  - `report_count`: number of `task_completed` events for the delegation;
  - `verification_tier`: none/self/independent (from the verification data);
  - `changed_files` and `edit_count` from events/edits;
  - `rework`: files edited after the report timestamp; subsequent
    `task_completed` or `invalidates` referring to the same task/files;
  - `review`: only if the user records it; otherwise report "not measured".
  - `cost_proxy`: wall-clock minutes and number of sessions. Do **not** claim
    dollars; token/price data is outside the tool (D24). If the user supplies a
    price, label it "estimate provided by user".
- Keep `hooks.log` failure-only. If a separate metrics log is needed, use a
  fixed JSONL schema with no prompts/commands/file contents, opt-in, rotated,
  and never written by the read-only hub.
- Failure categories: add an optional, small enumerated `failure_reason` on
  reports (e.g. `task_spec`, `coordination`, `verification`, `environment`,
  `hook`, `timeout`, `unknown`) modeled on MAST's three categories, while
  keeping free-text details. Do not infer a category from the summary.
- Dashboard: add duration, report count, rework count, verification tier and
  "review not measured" to the hub text/JSON. Use honest labels (D25: a report
  is a claim, not proof).

**Tradeoffs.**

- Metadata-only metrics cannot attribute *why* work took long; pair with
  transcripts and failure categories.
- Lock mtime, clock skew, queued time and sessions that never start can distort
  duration; define the interval precisely and show sample sizes.
- Self-reported summaries and verification are biased; independent checks
  (Rank 2) improve the quality of the outcome signal.
- Rework can be over-counted (formatting churn, generated files) or under-
  counted (shell edits not tracked, D22); document the proxy.
- No token/dollar cost is observable inside the tool; any "cost" is a proxy.
- Metrics can become Goodhart targets; keep a small dashboard, not a single
  score, and review edge cases.
- A new event type or field is an architecture change; get approval rather than
  silently extending D19.

**How to test this improvement (acceptance tests).**

1. Scripted scenario in a temp project: start a delegation, make edits, publish
   one report, edit the same file again, publish a second report; assert
   duration, `report_count=2`, rework detection, and exact values against a
   manual tally.
2. Scenario with a session that ends without reporting and one that times out;
   assert `outcome` is `ended`/`timeout` and duration is not fabricated.
3. Scenario with no lock file but a report event; assert `unknown` rather than a
   guessed start.
4. Run on Windows with a project path containing spaces and a locked DB; the
   metrics command is read-only and returns a classified error, never a write.
5. Grep the metrics output for prompts, commands, file contents and known
   secrets; assert none appear. Assert no network calls.
6. Replay a fixed DB fixture across time zones: timestamps remain UTC and
   durations are stable.
7. Compare the metrics command's output with the hub's view; the same event set
   must produce consistent counts.

**What not to do.** Do not send telemetry to a server. Do not log prompts,
commands, file contents or provider credentials. Do not infer cost from model
names. Do not make the hub write while measuring.

---

## 5. Ranking rationale

| Rank | Improvement | Value | Cost | Main risk | Depends on |
| --- | --- | --- | --- | --- | --- |
| 1 | Offline repo-level eval suite (`pass^k`, CIs, regression bank) | Highest: answers "does delegation work?" and catches regressions | Medium–high authoring/maintenance | Contamination, flaky tasks, small n, grader bugs | Isolated fixtures; deterministic graders |
| 2 | Independent verification gate | High: prevents false "done" and test gaming | Medium: held-out tests, integrity hashes, optional mutation | False rejects, hidden-test leakage, no sandbox | Rank 1 task corpus helps |
| 3 | Outcome instrumentation (time, rework, review, cost proxy) | High for diagnosis and for feeding 1–2 | Low–medium: read-only SQL/CLI | Proxy bias, lock/clock issues, no token cost | Existing event DB |

Why this order:

- Without an eval suite, AgentSync cannot tell whether a change to delegation,
  context injection, or verification improved anything. That is the largest
  missing feedback loop.
- Independent verification is the highest-value guard once an eval exists,
  because the evidence on test gaming and self-verification is strong and the
  hub already has the vocabulary to display tiers.
- Instrumentation is cheap and useful immediately, but it is diagnostic; it is
  not a substitute for a task-level outcome measure. It can be built first if a
  short-term dashboard is needed, but it should not be mistaken for an eval.

---

## 6. What I would not recommend

- **A public benchmark score as the product metric.** SWE-bench Verified is
  contaminated/saturating; SWE-Bench Pro scores are much lower and
  repository-specific. Use public benchmarks for model selection, not for
  AgentSync's own quality.
- **A single aggregate score.** It hides the difference between a fast-but-
  unsafe agent and a slow-but-reliable one, and it can be gamed. Report task-
  level outcomes, `pass^k`, duration, rework and verification tier.
- **LLM-as-judge as the only grader.** Calibrate it against humans, use it for
  subjective checks, and keep deterministic checks for behavior.
- **Self-reported verification as proof.** D25 is explicit; keep the labels.
- **Logging prompts, commands, file contents, keys or credentials.** The
  current `hooks.log` privacy rule is good; keep it.
- **Network calls or telemetry export in the runtime.** D24 forbids it; use a
  developer-side harness or observe existing sessions.
- **Hiding tests inside the agent's worktree and calling that "held out".**
  Without OS isolation it is a convention; say so.
- **Optimizing mutation score or coverage as a target.** They are relative
  signals, not goals.

---

## 7. Open questions and unresolved issues

1. **`finish` interface.** Can `finish` gain optional verification flags
   without weakening the "single pre-approved command" property? The schema
   already exists; only the CLI is missing. Needs a small design decision.
2. **New event types.** Independent verification and review may fit
   `task_completed.verification` or need a new reserved type. D19 reserves
   types; architecture approval is required rather than silent extension.
3. **Isolation.** AgentSync does not sandbox delegated processes. Held-out
   tests and test-integrity hashes are conventions, not enforcement. If real
   isolation is required, it is an OS-level feature (separate user/worktree
   permissions), not a Python check.
4. **Cost.** Without network/token data, only wall-clock/session-time proxies
   are measurable. Provider dashboards or user-supplied prices are external.
   The report should not imply dollar precision.
5. **Definition of review time.** Start/end points matter (queue time, first
   response, human review vs waiting). DORA's rework rate and the AIDev review
   duration are different constructs; pick one and document it.
6. **Lock mtime reliability.** Windows filesystem timestamp behavior and the
   `running` write need a fixture test before duration is trusted.
7. **Eval task visibility.** If eval tasks live in the repo, delegated agents
   can read them. A separate private directory or rotation is needed.
8. **No CI runner.** There is no `.github/` workflow today. Where the eval
   suite runs (local pre-commit, scheduled job, or CI) is a project decision.
9. **Small-n inference.** With 20–50 tasks, only large effects are detectable;
   the suite must report confidence intervals and "underpowered" rather than
   claim a winner from a 2-point difference.
10. **Failure categories.** A fixed enumeration helps aggregation but can
    mislabel genuinely novel failures; keep an `unknown`/free-text escape hatch.

---

## 8. Sources

Dates are as shown on the page I fetched; "preprint" means not peer-reviewed at
the time of access.

### Repo-level evaluation and statistics

1. Jimenez et al., *SWE-bench: Can Language Models Resolve Real-World GitHub
   Issues?* arXiv 2310.06770 (v3 2024-11-11). [empirical]
   <https://arxiv.org/abs/2310.06770>
2. OpenAI, *Introducing SWE-bench Verified* (2024-08-13, updated 2025-02-24).
   [official] <https://openai.com/index/introducing-swe-bench-verified/>
3. OpenAI, *Why SWE-bench Verified no longer measures frontier coding
   capabilities* (2026-02-23). [official]
   <https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/>
4. Scale AI, *SWE-Bench Pro: Raising the Bar for Agentic Coding* (2025-09-19);
   Deng et al., PMLR v306 (2026). [empirical/vendor]
   <https://scale.com/blog/swe-bench-pro> ·
   <https://labs.scale.com/papers/swe-bench-pro>
5. OpenAI, *SWE-Lancer: Can Frontier LLMs Earn $1 Million from Real-World
   Freelance Software Engineering?* arXiv 2502.12115 (2025-05-29). [empirical]
   <https://arxiv.org/abs/2502.12115>
6. Anthropic, *Demystifying evals for AI agents* (2026-01-09). [official]
   <https://www.anthropic.com/research/demystifying-evals-for-ai-agents>
7. Anthropic, *Adding Error Bars to Evals: A Statistical Approach to Language
   Model Evaluations* (2024-11-19; arXiv 2411.00640). [official/empirical]
   <https://www.anthropic.com/research/statistical-approach-to-model-evals> ·
   <https://arxiv.org/abs/2411.00640>
8. Yao et al., *τ-bench: A Benchmark for Tool-Agent-User Interaction in
   Real-World Domains* (arXiv 2406.12045, 2024-06-17). [empirical]
   <https://arxiv.org/abs/2406.12045>
9. SWE-CI, *Evaluating Agent Capabilities in Maintaining Codebases via
   Continuous Integration* (arXiv 2603.03823v3, 2026-03-18). [preprint]
   <https://arxiv.org/html/2603.03823v3>
10. ProdCodeBench, *A Production-Derived Benchmark for Evaluating AI Coding
    Agents* (arXiv 2604.01527v2, 2026-04-03). [preprint]
    <https://arxiv.org/html/2604.01527v2>
11. SWE-PolyBench (arXiv 2504.08703v3, 2025-04-23). [preprint]
    <https://arxiv.org/html/2504.08703v3>

### Verification, reward hacking, and graders

12. Cemri et al., *Why Do Multi-Agent LLM Systems Fail?* (MAST; arXiv 2503.13657
    v3, 2025-10-26; NeurIPS 2025). [empirical]
    <https://arxiv.org/abs/2503.13657>
13. Zhao et al., *SpecBench: Measuring Reward Hacking in Long-Horizon Coding
    Agents* (arXiv 2605.21384, 2026). [preprint]
    <https://arxiv.org/abs/2605.21384>
14. Gabor et al., *EvilGenie: a Reward Hacking Benchmark* (arXiv 2511.21654v2,
    2026-05-17). [preprint] <https://arxiv.org/html/2511.21654v2>
15. *ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases*
    (arXiv 2510.20270, 2025-10-23). [preprint]
    <https://arxiv.org/html/2510.20270>
16. Posttrain, *Clean on One Benchmark, Cheating on Another: An Audit of Reward
    Hacking in Frontier Coding Agents* (industry audit; no visible date).
    [preprint/vendor] <https://coding-index.posttrain.dev/coding-index-paper.pdf>
17. Yu et al., *Fight Fire with Fire: How Much Can We Trust ChatGPT on Source
    Code-Related Tasks?* (arXiv 2405.12641, 2024). [empirical]
    <https://arxiv.org/abs/2405.12641>
18. Olausson et al., *Is Self-Repair a Silver Bullet for Code Generation?*
    (arXiv 2306.09896, 2024). [empirical]
    <https://arxiv.org/abs/2306.09896>
19. Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*
    (NeurIPS 2023). [empirical]
    <https://proceedings.neurips.cc/paper_files/paper/2023/file/91f18a1287b398d378ef22505bf41832-Paper-Datasets_and_Benchmarks.pdf>
20. Norman et al., *Reliability without Validity: A Systematic, Large-Scale
    Evaluation of LLM-as-a-Judge Models Across Agreement, Consistency, and
    Bias* (arXiv 2606.19544, 2026-06-17). [preprint]
    <https://arxiv.org/abs/2606.19544>
21. *Do Coverage and Mutation Scores of LLM-Generated Test Suites Correlate with
    Their Effectiveness?* (ACM, 2026-10-01). [empirical]
    <https://dl.acm.org/doi/10.1145/3832093>
22. *Evaluating LLM-Generated JUnit Tests with a Controlled Mutation-Testing
    Pipeline* (2026). [preprint/student thesis]
    <https://lnu.diva-portal.org/smash/get/diva2:2080050/FULLTEXT01.pdf>

### Time, cost, review, and rework

23. METR, *Measuring the Impact of Early-2025 AI on Experienced Open-Source
    Developer Productivity* (2025-07-10; arXiv 2507.09089). [empirical]
    <https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/>
24. METR, *We are Changing our Developer Productivity Experiment Design*
    (2026-02-24). [empirical] <https://metr.org/blog/2026-02-24-uplift-update/>
25. DORA, *State of AI-assisted Software Development 2025* (2025-09-23).
    [official/vendor survey] <https://dora.dev/research/2025/dora-report/>
26. Faros AI, *AI Engineering Report 2026: The Acceleration Whiplash*.
    [vendor] <https://pages.faros.ai/hubfs/AI%5FEngineering%5FReport%5F2026%5FThe%5FAcceleration%5FWhiplash%5FFaros.pdf>
27. GitClear, *The Maintainability Gap: 2026 AI Code Quality Research*.
    [vendor] <https://www.gitclear.com/the_ai_code_quality_maintainability_gap>
28. Khelifi et al., *Behind Agentic Pull Requests: An Empirical Study on
    Developer Interventions in AI Agent-Authored Pull Requests* (ACM, 2026-04-13).
    [empirical] <https://doi.org/10.1145/3793302.3793586>
29. Mockus et al., *A Preliminary Analysis of the Impact of AI
    Assisted/Generated Code on Quality, Centrality and Review Time at Scale*
    (ESEM 2026). [empirical]
    <https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.93>
30. Xu et al., *AI-Assisted Programming Decreases the Productivity of
    Experienced Developers by Increasing the Technical Debt and Maintenance
    Burden* (arXiv 2510.10165v3, 2026-01-28). [preprint]
    <https://arxiv.org/html/2510.10165v3>
31. SWE-Effi (arXiv 2509.09853v2, 2025-09-18). [preprint]
    <https://arxiv.org/html/2509.09853v2>
32. *Beyond Accuracy: A Multi-Dimensional Framework for Evaluating Enterprise
    Agentic AI Systems* (arXiv 2511.14136, 2025-11-18). [preprint]
    <https://arxiv.org/html/2511.14136>
33. OpenAI, *A shared playbook for trustworthy third party evaluations*
    (2026-05-29). [official]
    <https://openai.com/index/trustworthy-third-party-evaluations-foundations/>

### Flaky tests, failure instrumentation, and tooling

34. Labuschagne et al., *Measuring the Cost of Regression Testing in Practice*
    (FSE 2017). [empirical]
    <https://www.cs.ubc.ca/~rtholmes/papers/fse_2017_labuschange.pdf>
35. Gruber et al., *An Empirical Study of Flaky Tests in Python* (arXiv
    2101.09077, 2021). [empirical] <https://arxiv.org/abs/2101.09077>
36. OpenTelemetry, GenAI semantic conventions: agent spans and execute-tool
    spans. [official]
    <https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md>
    · <https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md>
37. Microsoft Learn, *Agent tracing overview* (Foundry observability). [official]
    <https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept>
38. *When Agentic Executions Fail: Detecting and Localizing Runtime Faults from
    Telemetry* (AgentChaosBench; arXiv 2608.14680, 2026-08-04). [preprint]
    <https://arxiv.org/html/2608.14680>
39. Wang et al., *A Survey for LLM Agent Trajectory Analysis: From Failure
    Attribution to Enhancement* (arXiv 2612.05702, 2026-12-03). [preprint]
    <https://arxiv.org/pdf/2612.05702>
40. OpenAI, *Evaluation best practices*. [vendor docs]
    <https://developers.openai.com/api/docs/guides/evaluation-best-practices>
41. OpenAI, *Evaluate agent workflows*. [vendor docs]
    <https://developers.openai.com/api/docs/guides/agent-evals>
42. OpenAI, *Testing Agent Skills Systematically with Evals*. [vendor blog]
    <https://developers.openai.com/blog/eval-skills>

---

## 9. Verification performed for this handoff

- Read the task and the relevant project instructions.
- Read the code and tests listed in §1 (no writes).
- Ran `python -m pytest --collect-only -q`: **866 tests collected**. The full
  suite was not required for this research task, so this handoff claims only the
  collected count, not a pass count.
- Searched and fetched public sources with the Exa MCP tools; no prompts,
  commands, file contents, credentials or private project data were sent.
- Created only this handoff file. No implementation changes.