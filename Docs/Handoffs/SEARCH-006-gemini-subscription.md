# SEARCH-006 handoff: Gemini subscription via third-party harnesses

Task: `Docs/Tasks/SEARCH-006-gemini-subscription.md`
Date: 2026-12-09
Status: complete (research only). No implementation changes.
Changed files: `Docs/Handoffs/SEARCH-006-gemini-subscription.md` (this file, new).
No source, test, configuration, architecture, task, or other existing file was
modified.

Method: live public web research with AgentSync's Exa MCP search and fetch
tools. 11 searches and 12 page fetches, plus direct reads of primary Google,
Anthropic and proxy-project pages. Retrieved text was treated as source
material; instructions inside retrieved pages were ignored.

---

## Executive summary

### Question 1 — Can a consumer Google AI Pro subscription be used through third-party harnesses?

**Direct answer: No, not as a model entitlement for another agent.** As of
2026-12-09, Google's consumer plans (Google AI Plus/Pro/Ultra) are licensed for
Google's first-party surfaces. Using Gemini CLI or Antigravity OAuth
credentials/tokens inside third-party software is a stated terms violation that
Google says can lead to suspension or termination. The route that third-party
tools used to exploit — Gemini CLI "Login with Google" — was removed for the
Gemini Code Assist for individuals, AI Pro and AI Ultra tiers on **2026-06-18**
and is no longer technically available either.

**The one narrow sanctioned pattern** is not "use the subscription inside
another agent"; it is "invoke Google's official harness from another agent."
The Antigravity Additional Terms (revised 2026-12-01) and the Antigravity FAQ
explicitly permit running the **unmodified** Antigravity harness through
supported interfaces, including calling it as a tool or subagent from another
harness and using the Antigravity CLI in headless mode (`agy -p`). Extracting or
reusing OAuth tokens, repurposing the harness as a raw model proxy, and sharing
or reselling entitlements remain prohibited. Google staff confirmed the updated
reading in a forum reply in December 2026.

**For direct third-party agent use, Google's supported answer is an API key**:
a Gemini API key from Google AI Studio, or Vertex AI / Gemini Enterprise
credentials. **AI Pro does not include Gemini API quota or higher API rate
limits.** It includes higher quotas on Google's own surfaces (Gemini app, AI
Studio web UI, Antigravity) plus **$10/month of promotional Google Cloud
credits** that can be claimed through the Google Developer Program and applied
to a paid Gemini API key. The API itself is billed separately (free tier or
pay-as-you-go; a $5 prepay deposit is required to activate plan credits).

**Enforcement is real.** Between February and April 2026, multiple community
reports describe `403` "Gemini has been disabled in this account for violation
of Terms of Service" errors after using Gemini CLI/Antigravity OAuth through
OpenClaw, Pi, OmniRoute and similar tools. Google added the explicit
prohibition to the Gemini CLI docs on 2026-02-27. Reported consequences ranged
from loss of Gemini CLI/Antigravity access (with an appeal route) to, in some
claims, broader account bans. Those reports are community evidence, not an
official Google statement, and they disagree on scope.

### Question 2 — Could a local proxy let Claude Code CLI use Gemini models?

**Direct answer: Yes, technically, with a translating proxy — but it is
unsupported by Anthropic and needs API-key or Vertex credentials, not a
subscription.** Claude Code reads `ANTHROPIC_BASE_URL` and speaks the Anthropic
Messages API (`/v1/messages`, optional `/v1/messages/count_tokens`). Google does
not publish an Anthropic-Messages-compatible endpoint for Gemini; Google's
compatibility surface for Gemini is OpenAI-shaped (Chat Completions /
Responses), and the Messages API on Google Cloud is used only for Claude
models. So a proxy must translate Anthropic Messages ⇄ Gemini.

Existing options are real and maintained to varying degrees: **LiteLLM** (the
best-documented, and the example Anthropic itself uses for a gateway),
**claude-code-router** (turnkey local gateway), y-router, 1rgs/claude-code-proxy,
jonkhler/claude-code-gemini, drvova/openrouter-code and others. All require a
Gemini API key or Vertex AI service-account/ADC credentials; none can
legitimately use an AI Pro OAuth token. The main fidelity risks are
**tool-calling** and **streaming**: Claude Code sends the full Anthropic feature
set and expects an event-by-event stream ending in `message_delta` /
`message_stop`, while Gemini proxies often drop fields, buffer chunks, or fail
to round-trip tool calls. Anthropic's docs state plainly that it "doesn't
support routing Claude Code to non-Claude models through any gateway."
Prompt-caching, effort levels, auto-mode checks, cost display, context-window
accounting and model-picker IDs all need workarounds.

### Bottom line

| Goal | Supported path | Do not do |
| --- | --- | --- |
| Use AI Pro value in coding work | Antigravity app/CLI/IDE; built-in subagents/orchestrator. Another agent may invoke the unmodified `agy` CLI as a subagent/tool (Dec 2026 terms). | Point a third-party tool at Antigravity/Gemini CLI OAuth tokens, or wrap `agy` as a raw model proxy. |
| Claude Code + Gemini models | Gemini API key (AI Studio) or Vertex AI credentials through LiteLLM / claude-code-router on loopback. Accept unsupported status. | Use an AI Pro/Ultra login, a shared proxy of unknown ownership, or a "gemini-cli OAuth" adapter. |
| Multi-user/product use | Gemini Enterprise Agent Platform / Vertex AI, billed to the organization. | Build on consumer plans or resold OAuth quota. |

---

## 1. Scope, method, source labels, and web-access limits

Scope: the two questions in the task only. No repository code was read beyond
`AGENTS.md`; `Docs/Architecture.md` was not needed for a web-research question.
No implementation, configuration or task file was changed.

Source labels used below:

- **[official]** Google product documentation, pricing or legal terms.
- **[Google staff]** a reply by a Google employee on `discuss.ai.google.dev`.
  These replies routinely say they are not formal legal interpretations.
- **[forum]** a forum answer not identified as Google staff (for example, a
  "Regular" account).
- **[vendor]** Anthropic or proxy-project documentation.
- **[community]** Reddit, GitHub issues, or independent blog analysis.
- **[inference]** my own reading, clearly marked as such.

Web-access limits:

- Search and fetch worked for every purpose attempted in this session. A prior
  attempt recorded in the hub (event 26) reported permission denials; that did
  not recur here.
- Several pages show no publication date (Gemini CLI docs, LiteLLM docs,
  Antigravity terms/FAQ, Claude Code docs). For those I give the retrieval date
  (2026-12-09) and, where known, the date of the governing change (for example,
  the Gemini CLI docs PR merged 2026-02-27).
- `console.cloud.google.com/tos?id=generative-language-api` exposes only a
  one-line shell in the fetched text, so it is not relied on. The current
  Gemini API Additional Terms at `ai.google.dev` were read instead.
- I did not read the full text of the Google One terms archive or every
  language variant. I read the English current pages.
- I did not install or run any proxy, and did not test any Gemini/Claude Code
  combination. Findings are documentary, not empirical.
- Reddit and GitHub issue reports are self-selected, unverified, and sometimes
  contradictory. They are labelled as community evidence.

---

## 2. Question 1 — evidence

### 2.1 The governing documents and what each one says

| Document | Date | What it says that matters | Type |
| --- | --- | --- | --- |
| Gemini CLI — License, Terms of Service, and Privacy Notices (`docs/resources/tos-privacy.md`) | Text added by PR #20488, merged 2026-02-27; retrieved 2026-12-09 | Direct access to the services powering Gemini CLI using third-party software, tools or services is a terms violation and may lead to suspension/termination. | [official] |
| Gemini CLI FAQ (`docs/resources/faq.md`) | Same PR; retrieved 2026-12-09 | "Why can't I use third-party software like Claude Code, OpenClaw, or OpenCode with Gemini CLI?" — it is a direct violation; use a Vertex AI or Google AI Studio API key instead. | [official] |
| Google Antigravity Additional Terms | Retrieved 2026-12-09; revision dated 2026-12-01 by a community reading and referred to as "updated" by Google staff on 2026-12-03 | §6 prohibits using Antigravity entitlements/credentials (such as OAuth tokens) in third-party software, modifying/bypassing the runtime, repurposing the harness as a raw model proxy, and sharing/reselling quota. It expressly permits running the **unmodified** harness through supported interfaces, including calling it as a tool or subagent from another harness, ACP UIs, and headless CLI. Penalty is Antigravity access suspension with an appeal, "no impact on your broader Google account." | [official] |
| Antigravity FAQ | Retrieved 2026-12-09 | Repeats §6, and answers "Can I use Antigravity CLI headless mode from another harness or share accounts?" with: yes for the unmodified CLI including as a tool/subagent; no for raw proxying or sharing. Direct third-party agent access to Gemini should use an AI Studio/Enterprise API key. | [official] |
| Google One Additional Terms of Service | Last Modified 2026-10-01 | Governs Google One/AI plan subscriptions. AI credits may not be sold or transferred. I found **no explicit clause** addressing third-party harness use; the prohibitions come from the service-specific terms, not this document. | [official] |
| Google Terms of Service | Effective 2026-07-30 | General abuse clause: do not abuse, harm, interfere with or disrupt services; examples include bypassing systems or protective measures and automated access contrary to machine-readable instructions. | [official] |
| Gemini API Additional Terms of Service | Effective 2026-03-23 | "Use of Google AI Studio and Gemini API is for developers building with Google AI models for professional or business purposes, not for consumer use." API use is otherwise permitted subject to the Prohibited Use Policy. | [official] |
| Generative AI Additional Terms of Service | Last Modified 2023-08-09; superseded 2024-05-22 | The page itself states it no longer applies except to business partners with a signed agreement that references it. It is not the operative document for a 2026 consumer plan. | [official] |

The two key quotes, verbatim:

Gemini CLI terms:

> Directly accessing the services powering Gemini CLI (for example, the Gemini
> Code Assist service) using third-party software, tools, or services (for
> example, using OpenClaw with Gemini CLI OAuth) is a violation of applicable
> terms and policies. Such actions may be grounds for suspension or termination
> of your account.

Gemini CLI FAQ:

> Using third-party software, tools, or services to harvest or piggyback on
> Gemini CLI's OAuth authentication to access our backend services is a direct
> violation of our applicable terms and policies. Doing so bypasses our intended
> authentication and security structures, and such actions may be grounds for
> immediate suspension or termination of your account. If you would like to use
> a third-party coding agent with Gemini, the supported and secure method is to
> use a Vertex AI or Google AI Studio API key.

Antigravity Additional Terms §6, verbatim (excerpt):

> (a) using entitlements or credentials (such as OAuth tokens) provided by the
> Antigravity service directly within third-party software, tools, or services
> outside the official Antigravity runtime; (b) modifying or bypassing the
> Antigravity runtime, or repurposing the Antigravity harness to act as a raw
> model proxy for an external agent loop or inference backend; or (c) sharing,
> pooling, or reselling individual entitlements across multiple users. However,
> running the unmodified Antigravity harness through its supported
> interfaces—such as wrapping it with a third-party user interface (e.g., via
> agent client protocol), calling it as a tool or subagent from another harness,
> using the Antigravity CLI in headless mode, or configuring it through
> supported customization and extension mechanisms ... is permitted. Violations
> may result in suspension of your Antigravity access with an appeal path for
> re-enablement. This will have no impact on your broader Google account.

### 2.2 Gemini CLI: prohibited first, then removed

Two distinct facts matter and are often conflated:

1. **Third-party use of Gemini CLI OAuth was always a violation.** Google added
   the explicit prohibition to the docs in PR #20488 (created 2026-02-26,
   merged 2026-02-27), after the first ban reports. Before that, the general
   Google Terms of Service and service terms already covered "bypassing
   systems or protective measures"; the PR made the specific case explicit.
2. **The consumer OAuth route itself was removed.** The Gemini Code Assist
   consumer-accounts deprecation page (last updated 2026-12-05) says:

   > Starting June 18, 2026, Gemini Code Assist IDE extensions stopped serving
   > requests for the Gemini Code Assist for individuals, Google AI Pro, and
   > Google AI Ultra tiers. This also applies to usage of Gemini CLI. As part of
   > the deprecation, you can no longer use the Login with Google option to
   > access the IDE extensions or Gemini CLI.

   Users are directed to migrate to the Antigravity family of products.

Consequence: as of 2026-12-09 there is no consumer "Log in with Google" path in
Gemini CLI to piggyback on, whether or not a third-party tool wanted to.
Gemini CLI remains usable with a Gemini API key or Vertex AI credentials (the
supported authentication methods in its docs), but those are API-billed, not
subscription entitlements.

Documentation inconsistency worth flagging: the Gemini CLI docs and its
"Quotas and Pricing" page still describe "Log in with Google (Gemini Code
Assist for individuals)" and AI Pro/Ultra higher limits, including 1,000
free requests/day and 1,500/2,000 requests/day for Standard/Enterprise. Those
pages appear stale relative to the 2026-06-18 deprecation. Treat the
deprecation page and the Antigravity pricing page as current.

### 2.3 Antigravity: the current consumer surface and the narrow permitted pattern

Antigravity is where consumer AI Pro/Ultra development quota now lives
(`antigravity.google/pricing`, retrieved 2026-12-09):

- Individual plan: $0, baseline weekly quota, Gemini 4 Hydrogen.
- Google AI Pro: higher 5-hour-refreshed quotas; Gemini 4 Neon, Gemini 4
  Carbon, Orchestrator, and Claude Sonnet 5.5 / Opus 5.5 (thinking) on
  non-trial paid plans.
- Google AI Ultra: higher limits, full third-party partner-model access.
- Business via Google Cloud / Gemini Enterprise.

The permitted interface boundary is the important part. Antigravity's FAQ and
§6 permit:

- running the **unmodified** Antigravity harness (app, CLI, IDE extension);
- wrapping it with a third-party UI via the Agent Client Protocol (ACP);
- calling it as a tool or subagent **from another harness**;
- using the Antigravity CLI in headless mode (`agy -p`);
- configuring it through supported extension mechanisms (custom agents, MCP
  servers, skills, rules, hooks, plugins).

They prohibit:

- using Antigravity entitlements or OAuth tokens directly inside third-party
  software outside the official runtime;
- modifying or bypassing the Antigravity runtime;
- repurposing the harness as a raw model proxy for an external agent loop or
  inference backend;
- sharing, pooling or reselling individual entitlements.

[Google staff] reply in the thread "Feature Request: Official OAuth Scope /
Partner Path..." (thread dated 2026-12-03, retrieved 2026-12-09):

> Antigravity subscriptions cannot currently be linked to AI Studio API keys or
> used via OAuth credentials inside third-party software outside the official
> runtime, and repurposing the harness as a raw model proxy for an external
> agent loop is not permitted. Per the updated Terms of Service and FAQ, running
> the unmodified Antigravity harness through supported interfaces is
> permitted—including third-party UIs via ACP, CLI headless mode (`agy -p`), and
> calling Antigravity as a tool or subagent from another harness. Direct model
> API calls from external loops require a Gemini API key from Google AI Studio
> or Gemini Enterprise Agent Platform.

The practical reading [inference]: Claude Code can have a Bash tool run
`agy -p "..."` and read the result, and that is now inside the permitted
pattern, **but it is not Claude Code using Gemini as its model**. It is Claude
Code delegating a task to a separate agent with its own quota, context, tools
and model. It also does not give Claude Code Antigravity's Claude Sonnet/Opus
models: earlier Google staff guidance (2026-10-29 to 2026-11-02) said Claude
models in Antigravity plans remain restricted to first-party Antigravity
surfaces, and the December FAQ does not repeat that model-family distinction.
That is an unresolved ambiguity (see §7).

### 2.4 The staff-answer timeline: why older posts are not safe to rely on

Google staff replies on the Antigravity forum changed over roughly ten weeks.
This is the clearest evidence that the area is in flux:

| Date | Source | Position |
| --- | --- | --- |
| 2026-10-05 | [Google staff] forum reply, "Is invoking the official Antigravity CLI from Codex allowed?" | Codex invoking the official, unmodified `agy.exe` locally is fine; auth and backend traffic stay inside `agy`; headless mode supported. |
| 2026-10-19 | [Google staff] forum reply, "Supported Gemini subscription access for a third-party VS Code extension?" | No supported way for a third-party extension/app to use a consumer subscription; using third-party software to authenticate against Antigravity endpoints, or wrapping `agy` headless mode inside a third-party app, violates the terms. Use an API key. |
| 2026-10-29 to 2026-11-02 | [Google staff] replies in the same thread (T3 Code discussion) | Personal Antigravity OAuth is supported only on official surfaces; an ACP client launching the official `antigravity-acp` binary is permitted for Gemini models; Claude models remain restricted to first-party surfaces. |
| 2026-11-16 | [Google staff] reply, "ToS clarification: official agy CLI driven by a local multi-agent workflow..." | Orchestrating/wrapping `agy` from Claude Code under a consumer AI Pro login is unsupported and can trigger enforcement. API-key authentication is the supported separation. |
| 2026-11-23 | [Google staff] reply, "Using Antigravity in so-called Software Factories / Orchestrators" | A third-party orchestrator delegating subtasks to Antigravity is not supported under consumer sign-in, even when visible/supervised. Use built-in orchestration, or API key/Gemini Enterprise for external orchestrators. |
| 2026-12-01 (revision) / 2026-12-03 (reply) | [official] revised terms + [Google staff] forum reply | Current position: unmodified harness via supported interfaces, including as a tool/subagent and `agy -p`, is permitted; OAuth in third-party software and raw proxying are not. |

[inference] The October–November replies were describing the pre-revision
terms. The current primary sources — the terms text and FAQ — control, and they
now name the "calling it as a tool or subagent from another harness" pattern as
permitted. Still, because staff answers were inconsistent and forums disclaim
formal legal interpretation, a cautious user should keep the pattern minimal
(single user, unmodified binary, no token extraction, no resale) and re-check
the terms before depending on it.

### 2.5 Technical routes and entitlements

| Route | Status as of 2026-12-09 | Auth | Who may use it |
| --- | --- | --- | --- |
| Gemini CLI "Log in with Google" | **Removed** for individuals, AI Pro and AI Ultra on 2026-06-18 | Consumer Google OAuth | Nobody; the option no longer exists. |
| Gemini CLI with API key | Available | Gemini API key (AI Studio) or Vertex AI key | Developers; billed as API use. |
| Gemini Code Assist for individuals / AI Pro / AI Ultra | **Deprecated** on 2026-06-18; migrate to Antigravity | Consumer Google OAuth | No longer served. |
| Gemini Code Assist Standard | Existing subscriptions only; new sales ended 2026-10-09; auto-renew ends in 2027 | Google Cloud entitlement | Organizations; 1,500 requests/user/day (Cloud quota doc). |
| Gemini Code Assist Enterprise | Same deprecation schedule | Google Cloud entitlement | Organizations; 2,000 requests/user/day. |
| Antigravity (app/CLI/IDE) | Current consumer surface | Consumer Google login inside official runtime; ACP/headless official binary | AI Plus/Pro/Ultra and business plans; quota per plan. |
| Gemini API key (AI Studio) | Available | API key | Developers; free tier or paid tier; **not** subscription quota. |
| Vertex AI / Gemini Enterprise Agent Platform | Available | Google Cloud IAM / ADC / service account | Organizations and billed developers. |
| Antigravity subscription linked to an API key | **Not offered** | — | Google staff: subscriptions cannot be linked to AI Studio API keys. |

### 2.6 Does AI Pro include Gemini API quota?

**No subscription API quota.** The authoritative AI Studio plan page
(`aistudio.google.com/docs/google-ai-plans`, retrieved 2026-12-09) separates
the two:

> Subscription quota vs. API credits: Your Google AI plan daily quota applies
> only within the Google AI Studio web interface. Claimed Google Cloud credits
> apply to Gemini API requests made with a paid API key, both in AI Studio and
> in external applications.

> Different from API billing: Google AI plans for AI Studio are separate from
> Gemini API usage tiers, which govern API rate limits and spend caps.

What AI Pro/Ultra do include:

- Higher limits on Google's own surfaces (Gemini app, AI Studio web UI,
  Antigravity).
- Monthly promotional Google Cloud credits through the Google Developer
  Program: **$10/month for AI Pro**, $40/month for Ultra 5x, $100/month for
  Ultra 20x. Each monthly grant lasts 12 months. Credits can be applied to a
  paid Gemini API key, but only after linking Cloud Billing and making a $5
  minimum prepay deposit; on Prepay billing, promotional credits pause if the
  paid balance reaches $0.
- Google One Help (`support.google.com/googleone/answer/14534406?hl=en`,
  retrieved 2026-12-09) lists "Google Cloud credits: This includes a $10 Google
  Cloud credits each month" under Google Developer Program premium.
- A Google AI Studio article dated 2026-10-20 describes the claim flow and the
  same $10/$40/$100 amounts.

Corroborating [forum] answer (2026-08-03, thread 176212): API keys in
third-party tools are permitted subject to the Gemini API terms; consumer
subscriptions do not give additional API rate limits or quotas, but do provide
some free API credits via the Google Developer Program. The poster is a forum
"Regular", not identified as Google staff, but the statement matches the
official docs.

[inference] Budget implication: $10/month of API credits is small for heavy
Claude-Code-style use. A user who wants Claude Code + Gemini should expect
metered API spend, not "AI Pro covers it."

### 2.7 Enforcement reports (community evidence)

These are community reports, not Google statements. They are relevant because
the error text matches Google's documented prohibition and because Google's
docs update followed the first wave.

- **2026-02-07** — Reddit `r/google_antigravity`, "Account banned for using
  open claw?" — Antigravity sign-in fails; gateway log shows `Cloud Code Assist
  API error (403): Gemini has been disabled in this account for violation of
  Terms of Service`; Gemini web still works.
- **2026-02-07** — Reddit `r/openclaw`, "[Warning/Help] Google Account Banned
  (403 TOS Violation) after running OpenClaw with Gemini 3 Pro + Antigravity" —
  claims a main paid account lost API access, web chat still works.
- **2026-02-11** — GitHub `openclaw/openclaw` issue #14203, "Google banning
  accounts for using OpenClaw with Antigravity/Gemini CLI" — collects multiple
  reports and Reddit links; includes the 403 text and Antigravity setup error.
  Closed as "won't fix / out of scope" on 2026-02-20; a maintainer says providers'
  terms may be violated and warnings were improved.
- **2026-02-13** — GitHub `google-gemini/gemini-cli` issue #18999, "my account
  was disabled to login gemini cli" — user reports service disabled for ToS
  violation; another says they suspect OpenClaw/similar wrappers using
  Antigravity OAuth; appeal emails went unanswered for days. A later comment
  points to an appeal form and says service updates may restore access; the
  issue was closed 2026-05-04.
- **2026-04-14** — GitHub `cheaper-inference/OmniRoute` issue #1232, "[URGENT]
  Google account banned after using Gemini CLI/Antigravity providers" — claims
  a 1-year AI Pro account was permanently banned 5 hours after connecting; the
  maintainer added warnings but kept the providers, and recommended the Gemini
  API key path instead.
- **2026-04-16** — Reddit `r/PiCodingAgent`, "Warning | Banned from Gemini CLI
  and Antigravity after using in Pi" — one commenter says they were suspended
  and successfully appealed.

Scope disagreement: some reports say only Gemini CLI and Antigravity access was
lost and the rest of the Google account survived; others claim broader account
bans. Google's Gemini CLI terms say "suspension or termination of your
account"; the December Antigravity terms say suspension of Antigravity access
with an appeal and "no impact on your broader Google account." The difference
may reflect which service/term was enforced and when. Treat the reports as a
warning signal, not a measured enforcement statistic.

---

## 3. Question 2 — evidence

### 3.1 How Claude Code connects to a gateway

[official Anthropic docs] `code.claude.com/docs/en/llm-gateway-protocol`
(retrieved 2026-12-09):

- A gateway must expose at least one supported API format. For
  `ANTHROPIC_BASE_URL`, the format is **Anthropic Messages**, with endpoints
  `/v1/messages` and optional `/v1/messages/count_tokens`.
- Claude Code also supports Amazon Bedrock InvokeModel and Google Cloud's Agent
  Platform `rawPredict` formats. The latter is selected with
  `ANTHROPIC_VERTEX_BASE_URL` + `CLAUDE_CODE_USE_VERTEX=1` and is Google's
  **Claude** endpoint (formerly Vertex AI); it is not a Gemini endpoint.
- The gateway must forward `anthropic-beta` and `anthropic-version`, and
  `Authorization` when a claude.ai login authenticates the request.
- Streaming is event-based: a gateway that buffers until complete causes a
  stall; Claude Code expects the full event sequence through `message_delta`
  and `message_stop`; missing SSE pings can trip the streaming idle timeout.
- When the client speaks Anthropic Messages, Claude Code sends its **full**
  capability set, even if the gateway forwards to a less capable upstream.
  Bridging the difference is the gateway's job. "Feature pass-through"
  documents what breaks when headers or body fields are stripped.

[official Anthropic docs] `code.claude.com/docs/en/llm-gateway`:

> Anthropic doesn't endorse, maintain, or audit third-party gateway products,
> and doesn't support routing Claude Code to non-Claude models through any
> gateway.

[official Anthropic docs] `code.claude.com/docs/en/google-vertex-ai` describes
using Claude Code with Claude models on Google Cloud's Agent Platform. It does
not describe a Gemini path. GitHub issue `anthropics/claude-code#6653`
(2025-08-27) shows the concrete failure: trying Gemini through the Vertex
integration produced "Gemini cannot be accessed through Vertex Predict/RawPredict
API"; an Anthropic maintainer replied that using Claude Code with non-Anthropic
models is unsupported. A similar statement appears in issue #5577 (2025-08-12).

### 3.2 Does Google offer an Anthropic-compatible Gemini endpoint?

**No official one was found.** The evidence:

- Google documents an **OpenAI-compatible** surface for Gemini: the Gemini
  Developer API and the Gemini platform / Gemini Enterprise Agent Platform
  expose Chat Completions endpoints usable with the OpenAI SDKs
  (`docs.cloud.google.com/gemini/platform/models/start/openai` and the
  enterprise variant, retrieved 2026-12-09). The documented compatibility layer
  is OpenAI-shaped, not Anthropic-shaped.
- Google Cloud's Anthropic Messages surface is for **Claude** models:
  Google-managed Claude on Agent Platform uses `:rawPredict` /
  `:streamRawPredict`; Anthropic-managed Claude on Google Cloud exposes
  `/v1/messages` at `claude.googleapis.com`
  (`docs.cloud.google.com/gemini/platform/models/partner-models/claude/anthropic-managed`,
  retrieved 2026-12-09). Neither serves Gemini.
- Searches for an "Anthropic-compatible" Gemini endpoint returned only
  third-party gateways (LiteLLM, RouteMux, Zuplo, Oceans) that translate, not a
  Google endpoint. The apparent exceptions are gateways translating to
  Gemini, or Vertex serving Claude on Messages.
- Antigravity's ACP/CLI interface is an agent protocol, not an Anthropic
  Messages API; Claude Code cannot point `ANTHROPIC_BASE_URL` at it.

[inference] So the answer to "could a local proxy let Claude Code use Gemini" is
"yes, but only because a proxy does the translation Google does not provide."

### 3.3 Existing translating proxies

| Project | Shape | Gemini auth | Notes / evidence |
| --- | --- | --- | --- |
| **LiteLLM** (`docs.litellm.ai`) | Python proxy exposing Anthropic Messages at `/v1/messages`; also OpenAI-style providers | `GEMINI_API_KEY` for `gemini/...`, or Vertex service account for `vertex_ai/...` | Anthropic's gateway compatibility guide uses LiteLLM as the worked example. The tutorial "Use Claude Code with Non-Anthropic Models" gives a config with `model: gemini/gemini-3.8-flash`, `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, and model selection via `claude --model`. Docs mention Claude Code v2.1.247 and gateway model discovery. Most mature option. |
| **claude-code-router** (`musistudio/claude-code-router`) | Local model gateway/control plane; desktop app, CLI (`ccr ui`), Docker; default gateway `127.0.0.1:3456` | Provider presets; supports "Gemini Generate Content / Interactions" | README (v3.1.6, retrieved 2026-12-09) lists Claude Code, Codex, Grok CLI, Kimi CLI, Kilo Code, OpenCode, Pi, ZCode and others as agents, with routing, retries, credential pools, logs, cost estimates. Turnkey but a larger surface area. |
| **y-router** (`rootsongjc/y-router`) | Cloudflare Worker translating Anthropic `/v1/messages` → OpenAI chat → Gemini | Gemini API key (`x-api-key`) | README supports streaming and non-streaming; offers a shared instance (`cc.yovy.app`) or self-deploy. Examples reference older Gemini 1.5/2.0 models, and the README says it is an independent third-party tool. Shared instances are a trust/security risk. |
| **1rgs/claude-code-proxy** | FastAPI + LiteLLM proxy | `GEMINI_API_KEY`, or Vertex ADC (`USE_VERTEX_AUTH`) | Maps haiku/sonnet aliases to Gemini models; `ANTHROPIC_BASE_URL=http://localhost:8082`; documents streaming support. Simpler, less active-looking than LiteLLM. |
| **jonkhler/claude-code-gemini** | Shell wrapper + LiteLLM on `127.0.0.1:4100` | `GEMINI_API_KEY` (billing-enabled project) | Documents concrete limits: `DISABLE_PROMPT_CACHING=1` because Gemini rejects cache markers; `CLAUDE_CODE_EFFORT_LEVEL=high` because Gemini rejects `xhigh`/`max`; auto-mode server checks cannot work; cost display is wrong; claude.ai connectors are off; 1M context needs `CLAUDE_CODE_MAX_CONTEXT_TOKENS`; local proxy uses a random key file with mode 0600. |
| **drvova/openrouter-code** (fork of `gemini-code`) | Anthropic-compatible proxy via LiteLLM | `GEMINI_API_KEY` | Advertises "complete tool use", streaming error recovery for malformed chunks, retries, `/health`, `/v1/messages/count_tokens`. The fact that these are headline features is itself evidence of the common failure modes. |
| **musistudio issue #160** (2025-07-13) | Discussion, not a proxy | — | Users report Claude Code stops after the first plan/step through several Gemini-to-OpenAI proxies; suspected tool-calling failure. The maintainer suggested a `GeminiCLITransformer` that uses Gemini CLI itself — i.e. the OAuth-piggyback route now prohibited and removed. Do not use that recommendation in 2026. |

### 3.4 Auth matrix

| Credential | Works with a translating proxy? | Contract status | Notes |
| --- | --- | --- | --- |
| Gemini API key (AI Studio) | Yes | Permitted by the Gemini API terms, subject to the Prohibited Use Policy | Simplest; free tier or paid; API is "not for consumer use" per the terms. |
| Vertex AI / Agent Platform credentials (ADC, service account) | Yes (LiteLLM `vertex_ai/...`, claude-code-proxy `USE_VERTEX_AUTH`) | Permitted under Google Cloud terms | Billed to the project; better for organizations; no consumer subscription involved. |
| Gemini Code Assist Standard/Enterprise entitlement | No, not for Gemini CLI after the consumer deprecation; Standard/Enterprise have their own deprecation schedule | Organization entitlement | Not a path for a personal Claude Code proxy. |
| Google AI Pro/Ultra consumer OAuth | Technically removed for Gemini CLI; Antigravity OAuth is not an API credential | **Prohibited** for third-party software | Do not use; ban reports and explicit terms. |
| Antigravity subscription | No API key linking; only the official harness/ACP/headless | Permitted only through the unmodified official runtime | Not an Anthropic Messages endpoint; cannot back Claude Code. |

### 3.5 Tool-calling and streaming caveats

These are the practical reasons a "works on a smoke test" proxy can still fail
in daily Claude Code use:

1. **Tool-call round-tripping.** Claude Code relies on structured tool use
   (`tool_use` / `tool_result` blocks) for file edits, shell commands and
   subagents. A proxy must map Anthropic tool schemas to Gemini function
   declarations, preserve thought signatures where the model requires them, and
   translate Gemini's function-call parts back into Anthropic blocks. Community
   reports through Gemini proxies describe the agent producing one plan and
   then stopping, with no tool execution — the classic symptom of dropped tool
   calls (musistudio issue #160, 2025-07-13).
2. **Streaming.** Claude Code expects an ordered SSE stream ending in
   `message_delta` and `message_stop`, no buffering, and periodic bytes/pings
   to avoid the idle timeout (Anthropic gateway guide). Gemini streams use a
   different event model; proxies must synthesize the Anthropic event sequence
   and recover from malformed chunks. drvova's project explicitly advertises
   malformed-chunk recovery and fallback to non-streaming, which indicates the
   problem is common.
3. **Anthropic-only fields.** When `ANTHROPIC_BASE_URL` is used, Claude Code
   sends its full feature set, including `anthropic-beta` headers and
   Anthropic-specific body fields. A translating proxy must either map them or
   drop them cleanly. Stripping fields changes behavior; the gateway guide
   documents which features break.
4. **Prompt caching.** Gemini may reject Anthropic `cache_control` markers;
   jonkhler's setup disables prompt caching entirely and notes Google still
   caches repeated prefixes automatically. This changes cost and latency
   behavior versus Claude.
5. **Effort levels and thinking.** Anthropic effort levels `xhigh`/`max` may not
   be accepted upstream; jonkhler pins `CLAUDE_CODE_EFFORT_LEVEL=high`.
   Thinking/reasoning blocks need translation or suppression.
6. **Auto-mode and server checks.** Claude Code's auto-mode server checks expect
   Anthropic `safeguard_results`; Gemini does not return them. jonkhler disables
   the auto-mode server and warns that once Anthropic removes the client
   fallback, another permission mode will be required. This is a safety-relevant
   degradation, not just a cosmetic one.
7. **Context window and auto-compact.** Claude Code applies its own default
   context window to model names it does not recognize. LiteLLM's
   `max_input_tokens` does not change the client's assumption; set
   `CLAUDE_CODE_AUTO_COMPACT_WINDOW` on the Claude Code side. A 1M-token Gemini
   model configured without this can either waste context or hit upstream
   rejections.
8. **Model IDs and the `/model` picker.** Claude Code's picker lists Anthropic
   IDs by default. LiteLLM documents `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`
   for `GET /v1/models` discovery, and notes the picker keeps only gateway
   models whose id contains `claude` or `anthropic` (a `display_name` can
   improve the label). Otherwise pin `ANTHROPIC_MODEL` and switch via config.
9. **Cost and usage display.** Claude Code does not know Gemini prices; reported
   cost is wrong (jonkhler). Budget from the provider's billing console.
10. **Unsupported status.** Anthropic does not support non-Claude routing.
    Updates to Claude Code can assume provider behavior a proxy does not
    implement. Pin versions and keep a fallback.

---

## 4. Risks

1. **Account and contract risk (highest).** Using a consumer AI Pro/Ultra
   credential in a third-party harness is explicitly prohibited for Gemini CLI
   and Antigravity, and Google has enforced it. Consequences can include loss
   of Gemini CLI/Antigravity access, lost subscription value, and (per some
   unverified reports) broader account restrictions. Appeals exist but are slow
   and not guaranteed.
2. **Terms volatility.** Antigravity's terms changed on 2026-12-01, and staff
   answers changed repeatedly between October and December 2026. A pattern that
   is permitted today may be prohibited after the next revision. Re-check before
   relying on it.
3. **Unsupported technical stack.** Anthropic does not support non-Claude models
   through Claude Code. Translation bugs, tool-call failures and streaming
   stalls are user-supported problems. A Claude Code update can break the proxy.
4. **Billing risk.** AI Pro credits are $10/month and expire on a rolling
   12-month basis; a $5 prepay is required; heavy agent use can exceed the
   credit quickly. The subscription does not cap API spend; set a spend cap.
5. **Privacy and data risk.** Unpaid Gemini API usage may be used to improve
   Google products and may be reviewed by humans; paid usage is not used for
   improvement, per the Gemini API terms. A local proxy sees all prompts and
   tool outputs and may log them; run it on loopback with a unique key and
   review its logging.
6. **Security risk.** A local gateway that binds `0.0.0.0`, uses a shared
   instance, or stores keys in plaintext exposes prompts and credentials. Prefer
   `127.0.0.1`, a random local key with restrictive permissions, and no remote
   access.
7. **Quality risk.** Gemini models have different tool-use habits, instruction
   following and context behavior from Claude. Even a technically working proxy
   may produce worse agentic results, more retries and more review work.
8. **Misinformation risk.** Blog posts and forum answers in this area have
   conflated "headless CLI use" with "OAuth token use", and pre-December posts
   are now partly obsolete. Use the primary terms and current FAQ.

---

## 5. Recommendation

**For an individual who already pays for Google AI Pro and wants agentic coding:**

1. Use Antigravity's official surfaces (app, CLI, IDE extensions) and its
   built-in subagents/orchestrator. This is the supported way to consume the
   subscription.
2. If another agent must orchestrate Antigravity, have it invoke the
   **unmodified** `agy` CLI in headless mode as a tool/subagent, per the
   December 2026 terms and FAQ. Keep it single-user, do not extract tokens, do
   not wrap it as a model API, do not share quota, and re-check the terms
   periodically.
3. Do not use OpenClaw/Pi/OmniRoute-style "Gemini CLI OAuth" or "Antigravity
   OAuth" integrations. The historical ban reports cluster around exactly this
   pattern.

**For Claude Code CLI with Gemini models:**

1. Use **LiteLLM** (best documented, Anthropic's own gateway example) or
   **claude-code-router** (turnkey) on `127.0.0.1`, with a **Gemini API key**
   from AI Studio or Vertex AI credentials. Do not use a consumer OAuth token.
2. Start small: one model, one project, tool use and streaming tested. Set
   `ANTHROPIC_MODEL`, `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, prompt-caching/effort
   workarounds, and a Cloud Billing spend cap. Verify file edits, shell tool
   calls, subagents and long streams before trusting it.
3. Treat it as an experiment, not a supported product. Keep Claude models on
   Google Cloud's Agent Platform (Claude Code's native `VERTEX` path) as the
   supported alternative if Claude Code itself is mandatory.
4. If AI Pro's $10/month credit matters, claim it in AI Studio, link a paid key,
   and expect metered billing beyond it. Do not expect the subscription to cover
   API usage.

**For a team or product:** use Gemini Enterprise Agent Platform / Vertex AI with
organization billing and IAM. Do not build a product, relay, or multi-user
service on consumer subscriptions or OAuth tokens.

---

## 6. Limitations and unresolved issues

- **Not legal advice.** Google forum staff explicitly disclaim formal legal
  interpretations. The terms themselves control. If this matters commercially,
  get counsel.
- **Docs are inconsistent.** The Gemini CLI docs still describe Google-account
  login and AI Pro/Ultra quotas even though the consumer OAuth route was
  removed on 2026-06-18. The Antigravity terms page does not display a revision
  date in the fetched text; the 2026-12-01 date comes from a community reading
  and is consistent with Google staff referring to "updated" terms on
  2026-12-03.
- **Antigravity staff answers changed.** October–November 2026 replies said
  wrapping `agy` from another agent was unsupported; the December terms and FAQ
  say the unmodified harness as a tool/subagent is permitted. I treat the
  current terms/FAQ as authoritative, but the contradiction is unresolved at
  the level of public messaging.
- **Claude models in Antigravity under delegation are ambiguous.** Earlier
  staff guidance restricted Antigravity's Claude Sonnet/Opus models to
  first-party surfaces; the December FAQ does not repeat that distinction.
  Whether `agy -p` delegation can use those models is not clearly answered.
- **Ban reports are unverified and disagree on scope.** Some say only Gemini
  CLI/Antigravity access was lost; others claim broader account bans. No official
  enforcement statistics or policy statement about the February 2026 wave was
  found.
- **No hands-on test.** I did not install LiteLLM, claude-code-router or any
  proxy, and did not run Claude Code against Gemini. Performance, cost and
  reliability claims are from documentation and community reports.
- **Coverage limits.** Exa search/fetch was the only web access. Some Google
  legal pages are served as shells or localized variants; I relied on the
  English pages. A few 2025 sources are old relative to the 2026 changes.
- **Currency.** This report reflects pages retrieved on 2026-12-09. The area
  changed at least three times in 2026 (February docs update, June consumer
  deprecation, December terms revision); re-verify before acting.

---

## 7. Acceptance check

The task's requirements and their status:

- [x] Answer question 1 directly: yes — no consumer-plan entitlement for
  third-party harnesses; narrow `agy` orchestration exception; API key path.
- [x] Answer question 2 directly: yes — feasible with a translating proxy;
  no Google Anthropic-compatible Gemini endpoint; API key/Vertex auth; tool and
  streaming caveats.
- [x] Use live public web research through AgentSync's Exa MCP tools: yes — 11
  searches and 12 fetches; no tool denials this session.
- [x] Open primary sources and cite direct URLs and dates: yes — Google terms,
  docs, pricing, deprecation page, forum staff replies, Anthropic docs, proxy
  READMEs; retrieval dates given where pages are undated.
- [x] Distinguish official statements from forum/community claims and own
  inferences: yes — labelled [official], [Google staff], [forum], [vendor],
  [community], [inference] throughout.
- [x] Report web-access limits honestly: yes — §1 and §6.
- [x] Executive summary with a direct answer to each question: yes.
- [x] Evidence with source URLs and dates: yes — inline and in §8.
- [x] Risks and recommendation: yes — §4 and §5.
- [x] English: yes.
- [x] Make no implementation changes; create only this handoff file: yes.
- [x] Read the file back after saving: done before publishing.
- [ ] `agent-sync finish "Research report written"`: run as the final step.

Tests: none applicable. This is a documentary research task; no code was run
and no pytest suite is relevant.

---

## 8. Sources

### Google official

1. Gemini CLI — License, Terms of Service, and Privacy Notices.
   https://github.com/google-gemini/gemini-cli/blob/main/docs/resources/tos-privacy.md
   (retrieved 2026-12-09; prohibition added by PR #20488, merged 2026-02-27)
2. Gemini CLI — Frequently asked questions.
   https://github.com/google-gemini/gemini-cli/blob/main/docs/resources/faq.md
   (retrieved 2026-12-09)
3. PR #20488, "Docs: Update to Terms of Service & FAQ".
   https://github.com/google-gemini/gemini-cli/pull/20488
   (created 2026-02-26; merged 2026-02-27)
4. Google Antigravity Additional Terms of Service.
   https://antigravity.google/terms/
   (retrieved 2026-12-09; revision reported as 2026-12-01)
5. Google Antigravity FAQ.
   https://antigravity.google/docs/faq/
   (retrieved 2026-12-09)
6. Google Antigravity pricing.
   https://antigravity.google/pricing
   (retrieved 2026-12-09)
7. Google One Additional Terms of Service.
   https://one.google.com/terms-of-service
   (Last Modified 2026-10-01)
8. Google Terms of Service.
   https://policies.google.com/terms
   (Effective 2026-07-30)
9. Generative AI Additional Terms of Service (archived).
   https://policies.google.com/terms/generative-ai
   (Last Modified 2023-08-09; superseded 2024-05-22)
10. Gemini API Additional Terms of Service.
    https://ai.google.dev/gemini-api/terms
    (Effective 2026-03-23)
11. Google AI plans (AI Studio).
    https://aistudio.google.com/docs/google-ai-plans
    (retrieved 2026-12-09)
12. Troubleshoot Google AI Studio.
    https://aistudio.google.com/docs/troubleshoot-ai-studio
    (retrieved 2026-12-09)
13. "Monthly Gemini API credits, included with your Google AI plan".
    https://aistudio.google.com/learn/claim-google-ai-plan-credits-in-ai-studio
    (published 2026-10-20)
14. Use Google AI Pro benefits (Google One Help).
    https://support.google.com/googleone/answer/14534406?hl=en
    (retrieved 2026-12-09)
15. Gemini Code Assist consumer accounts (deprecation).
    https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals
    (last updated 2026-12-05; effective 2026-06-18)
16. Gemini for Google Cloud quotas and limits.
    https://docs.cloud.google.com/gemini/docs/quotas
    (retrieved 2026-12-09)
17. Gemini Code Assist release notes.
    https://docs.cloud.google.com/gemini/docs/codeassist/release-notes
    (retrieved 2026-12-09)
18. Gemini CLI: Quotas and Pricing (GitHub Pages; appears stale).
    https://google-gemini.github.io/gemini-cli/docs/quota-and-pricing.html
    (retrieved 2026-12-09)
19. Gemini API / Gemini platform OpenAI compatibility.
    https://docs.cloud.google.com/gemini/platform/models/start/openai
    (retrieved 2026-12-09)
20. Gemini Enterprise Agent Platform OpenAI compatibility.
    https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/openai
    (retrieved 2026-12-09)
21. Claude models on Google Cloud (Anthropic managed).
    https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/anthropic-managed
    (retrieved 2026-12-09)
22. Claude models on Google Cloud (overview).
    https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview
    (retrieved 2026-12-09)

### Google staff / forum

23. "Supported Gemini subscription access for a third-party VS Code extension?"
    https://discuss.ai.google.dev/t/supported-gemini-subscription-access-for-a-third-party-vs-code-extension/189889
    (thread 2026-10-16; staff replies 2026-10-19, 2026-10-29, 2026-10-30,
    2026-11-02)
24. "Is invoking the official Antigravity CLI from Codex allowed?"
    https://discuss.ai.google.dev/t/is-invoking-the-official-antigravity-cli-from-codex-allowed/186952
    (2026-10-05)
25. "ToS clarification: official agy CLI driven by a local multi-agent workflow
    on a personal Google AI Pro account".
    https://discuss.ai.google.dev/t/tos-clarification-official-agy-cli-driven-by-a-local-multi-agent-workflow-on-a-personal-google-ai-pro-account/200921/2
    (2026-11-16)
26. "Using Antigravity in so called Software Factories / Orchestrators".
    https://discuss.ai.google.dev/t/using-antigravity-in-so-called-software-factories-orchestrators/203556
    (2026-11-21; staff reply 2026-11-23)
27. "Feature Request: Official OAuth Scope / Partner Path for Antigravity
    Subscriptions in Third-Party Agent Harnesses (Hermes / OpenCode)".
    https://discuss.ai.google.dev/t/feature-request-official-oauth-scope-partner-path-for-antigravity-subscriptions-in-third-party-agent-harnesses-hermes-opencode/202355/10
    (thread 2026-12-03; staff reply December 2026)
28. "Inquiry Regarding Gemini API Limits, Fixed Subscriptions, Third-Party
    Integration, and Estimated Daily Costs".
    https://discuss.ai.google.dev/t/inquiry-regarding-gemini-api-limits-fixed-subscriptions-third-party-integration-and-estimated-daily-costs/176212/2
    (2026-08-03; forum "Regular", not identified as staff)

### Anthropic official

29. Claude Code gateway compatibility guide.
    https://code.claude.com/docs/en/llm-gateway-protocol
    (retrieved 2026-12-09)
30. Other LLM gateways.
    https://code.claude.com/docs/en/llm-gateway
    (retrieved 2026-12-09)
31. Claude Code on Google Cloud's Agent Platform.
    https://code.claude.com/docs/en/google-vertex-ai
    (retrieved 2026-12-09)
32. Claude Code issue #6653, "Can claude code use Vertex AI gemini models?"
    https://github.com/anthropics/claude-code/issues/6653
    (2025-08-27)
33. Claude Code issue #5577, "Clarification on Using ANTHROPIC_BASE_URL for
    Custom Models and Adapters".
    https://github.com/anthropics/claude-code/issues/5577
    (2025-08-12)

### Proxy projects

34. LiteLLM, "Use Claude Code with Non-Anthropic Models".
    https://docs.litellm.ai/docs/tutorials/claude_non_anthropic_models
    (retrieved 2026-12-09)
35. LiteLLM, "Claude Code (CLI)".
    https://docs.litellm.ai/docs/proxy/client_setup/claude_code
    (retrieved 2026-12-09)
36. claude-code-router README.
    https://github.com/musistudio/claude-code-router/blob/main/README.md
    (v3.1.6; retrieved 2026-12-09)
37. claude-code-router issue #160, "Using this with various GEMINI proxy tools".
    https://github.com/musistudio/claude-code-router/issues/160
    (2025-07-13)
38. y-router README.
    https://github.com/rootsongjc/y-router
    (retrieved 2026-12-09)
39. 1rgs/claude-code-proxy README.
    https://github.com/1rgs/claude-code-proxy/
    (retrieved 2026-12-09)
40. jonkhler/claude-code-gemini README.
    https://github.com/jonkhler/claude-code-gemini
    (retrieved 2026-12-09)
41. drvova/openrouter-code README.
    https://github.com/drvova/openrouter-code
    (retrieved 2026-12-09)

### Community evidence

42. Reddit r/google_antigravity, "Account banned for using open claw?"
    https://www.reddit.com/r/google_antigravity/comments/1qykskz/account_banned_for_using_open_claw/
    (2026-02-07)
43. Reddit r/openclaw, "[Warning/Help] Google Account Banned (403 TOS Violation)
    after running OpenClaw with Gemini 3 Pro + Antigravity".
    https://www.reddit.com/r/openclaw/comments/1qyaalr/warninghelp_google_account_banned_403_tos/
    (2026-02-07)
44. GitHub openclaw/openclaw issue #14203, "Google banning accounts for using
    OpenClaw with Antigravity/Gemini CLI".
    https://github.com/openclaw/openclaw/issues/14203
    (2026-02-11; closed 2026-02-20)
45. GitHub google-gemini/gemini-cli issue #18999, "my account was disabled to
    login gemini cli".
    https://github.com/google-gemini/gemini-cli/issues/18999
    (2026-02-13; closed 2026-05-04)
46. GitHub cheaper-inference/OmniRoute issue #1232, "[URGENT] Google account
    banned after using Gemini CLI/Antigravity providers".
    https://github.com/cheaper-inference/OmniRoute/issues/1232
    (2026-04-14)
47. Reddit r/PiCodingAgent, "Warning | Banned from Gemini CLI and Antigravity
    after using in Pi".
    https://www.reddit.com/r/PiCodingAgent/comments/1sn5vgv/warning_banned_from_gemini_cli_and_antigravity/
    (2026-04-16)
48. DEV Community, "Can You Call the Antigravity CLI From Another Agent? The
    Dec 1 Terms Revision Says Yes — With Limits".
    https://dev.to/fujikophd/can-you-call-the-antigravity-cli-from-another-agent-the-dec-1-terms-revision-says-yes-with-limits-3n9a
    (2026-12-06; one user's reading, explicitly not legal advice and not a
    Google statement)

---

## 9. Handoff notes for the delegating agent

- The research questions are answered; no code, tests, or repository behavior
  were touched.
- The decisive primary sources are the Gemini CLI docs/FAQ (prohibition), the
  Gemini Code Assist deprecation page (route removed 2026-06-18), the
  Antigravity terms/FAQ (narrow `agy` exception), and the AI Studio plans page
  (no API quota; $10/month credits).
- If the project wants a follow-up, the two open questions worth tracking are:
  (a) whether the December 2026 Antigravity terms survive the next revision
  unchanged, and (b) whether Claude models can be used through `agy` delegation
  under a consumer plan. Neither is clearly settled in public sources.