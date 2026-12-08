# TASK-011D Harden the read-only web hub

Implement defensive fixes to the three findings surfaced from TASK-011C. Docs/Architecture.md D29 and TASK-011 are binding. Preserve Windows and POSIX behavior, stdlib-only runtime, and read-only loopback serving.

1. Validate event-history cursor integer bounds before SQLite. Map invalid input to the existing structured error.
2. Require a fresh per-server secret for JSON APIs so loopback alone does not grant access. Keep the existing browser launch and --no-open workflows working. Prefer bootstrapping with a URL fragment carried to the API in a header. Keep secrets out of HTTP request URLs, logs and API responses. Keep Host/Origin checks and preserve the CLI snapshot contract.
3. Cache project resolution for the server with an explicit refresh policy. Bound filesystem work per overview poll independently of the size of historical delegation state. Live status should still refresh without event revisions. Document any visibility or refresh tradeoffs.

Allowed files are src/agent_sync/hub_web.py, hub.py, data/web/app.js, tests/test_hub_web.py, README.md, and Docs/Handoffs/TASK-011D-web-hub-hardening.md. Preserve earlier changes and the legacy CLI. Run targeted functional tests in the existing isolated fixtures and node --check if available. Use defensive unit/functional checks only. Do not construct exploits or probe other services. Do not change architecture, commit, publish, or delegate. Write the named handoff with results and limitations, then run agent-sync finish.
