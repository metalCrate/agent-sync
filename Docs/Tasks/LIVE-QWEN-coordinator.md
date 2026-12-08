# Prepare the live QwenCloud queue and subagent test

Create four small independent task specs at `Docs/Tasks/LIVE-QWEN-01.md` through `LIVE-QWEN-04.md` for DeepSeek Flash. Codex will submit them to AgentSync. Do not start external agents yourself. Write a brief handoff at `Docs/Handoffs/LIVE-QWEN-coordinator.md` and report with `agent-sync finish`.

Each spec must instruct the assigned DeepSeek Flash session to generate its own random integer from 100000 through 999999, write exactly `hello world <integer>` as the first line of its matching `Docs/Handoffs/LIVE-QWEN-NN.md`, and report that line using `agent-sync finish`. Before reporting, the session must wait for Codex to create `Docs/Handoffs/LIVE-QWEN.release`. Use a simple local Python timed polling command, with a six-minute maximum, to allow Codex to inspect provider overflow. Make it clear that only Codex writes the release marker and that wait expiry should be recorded and then finish normally.

The fourth spec must also ask its DeepSeek Flash session to invoke Claude Code's in-session Agent tool once using the inherited model, asking the helper to write exactly `hello subworld` to `Docs/Handoffs/LIVE-QWEN-subagent.txt`. Ask the parent to record whether the Agent tool succeeded and include the actual tool-reported model or agent identifier if available. If the tool is unavailable, report the failure verbatim and leave the subagent file absent. The parent must not create that file itself or call AgentSync delegate. Run the helper before waiting for the marker.

Each task should allow only its own handoff and, for task 04, the subagent output. No code, configuration, architecture, extra agents, network tools, commits or publishing. Do not write the four test handoffs or release marker yourself.
