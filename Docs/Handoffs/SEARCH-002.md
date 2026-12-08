# SEARCH-002 Web search handoff

AgentSync packages a Claude Code MCP configuration for Exa search and fetch.
Third-party sessions launched through delegate or start load it by default,
including resumed main sessions. Claude Code runs the connector under its
normal tool permissions. Set AGENT_SYNC_DISABLE_WEB_SEARCH=1 to opt out.

- Full test suite reported 856 passed and 10 skipped.
- Launcher and session tests reported 148 passed and 3 skipped.
- A fresh wheel installed into an isolated directory found the bundled config.
- The live hosted search and fetch calls returned public source content.
- Claude Code advertised both tools to a mock model endpoint, performed a
  live search tool call, and forwarded the result to that endpoint.
- An interactive QwenCloud DeepSeek session was not used for the smoke test.
