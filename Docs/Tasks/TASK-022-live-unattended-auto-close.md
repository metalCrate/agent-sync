# TASK-022 Verify live unattended console auto-close

Using DeepSeek Flash on QwenCloud, report one short completed job in unattended mode. The agent should run only `agent-sync finish "unattended hello world"` and give a brief final response. It must not change files, launch another agent, or attempt to close its window. The report is the agent's output.

The integrator may use an isolated stdio MCP session and a local test harness under `.agent-sync/runtime`. Independently observe the completion event, Claude/launcher process exit, exit code if available, and whether the console process disappears without keyboard input. Record the evidence in Docs/Handoffs/TASK-022-live-unattended-auto-close.md. Do not edit source, configuration, or architecture.
