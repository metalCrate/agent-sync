# TASK-024 Empirical Prompting Practices for AgentSync Models

## Objective
Evaluate AgentSync's current prompting, context-injection, and delegation-task formats against empirical research and documented best practices for the models AgentSync orchestrates:
- Frontier Western models (Claude Opus/Sonnet, GPT/Codex, Gemini)
- Qwen4 (`qwen4-max`)
- DeepSeek (`deepseek-v4.1-flash-1017` / DeepSeek-V/R series)

## Relevant files (read-only)
- `Docs/Architecture.md` (especially D21–D25)
- `Docs/Handoffs/SEARCH-004-shared-context.md`
- `src/agent_sync/context.py`
- `src/agent_sync/hooks.py`
- `src/agent_sync/delegate.py`
- `src/agent_sync/data/delegate_skill.md`
- `src/agent_sync/data/codex_skill.md`
- `Docs/Tasks/TASK-021-review-unattended-delegation.md` (example task prompt)

## Constraints
- Read-only analysis: do NOT modify files, run commits, or delegate further.
- Cite concrete empirical studies, benchmarks (e.g., SWE-bench, Lost in the Middle, prompt structure / XML vs Markdown / negative-constraint studies, reasoning-model prompting), and exact file/line references in AgentSync.
- Distinguish clearly between verified empirical findings, model-family documentation, and architectural recommendations.
- Output the full structured report directly in your final response (concise, actionable, ordered by impact).
