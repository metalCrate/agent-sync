# TASK-018 Enable console auto-close by default

Make auto-close the default for AgentSync-owned Windows delegation consoles. Preserve the clean-exit and matching-report gates, and let users opt out with `AGENT_SYNC_CLOSE_ON_FINISH=0`. Keep manual terminals and POSIX behavior.

Allowed files are `src/agent_sync/delegate.py`, `tests/test_delegate.py`, `README.md`, and `Docs/Handoffs/TASK-018-default-console-auto-close.md`. Run focused delegate and MCP tests and record the results in the handoff.
