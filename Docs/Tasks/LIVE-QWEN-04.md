# LIVE-QWEN-04 hello-world queue and in-session subagent probe

Live AgentSync coordination test, not a code change. You are one of four independent DeepSeek Flash sessions submitted by Codex, which is watching provider overflow. Run everything from the project root and follow the steps in order.

1. Generate your own random integer, inclusive 100000 through 999999:

   ```bash
   python -c "import random; print(random.randint(100000, 999999))"
   ```

   Use the number this command prints. Do not hardcode a number, reuse another session's number, or read one from any file.

2. Create `Docs/Handoffs/LIVE-QWEN-04.md`. Its very first line must be exactly:

   ```text
   hello world <integer>
   ```

   Replace `<integer>` with your number: lowercase, single spaces, no quotes, no Markdown markup, no leading whitespace. After that line, briefly record your integer and the commands you ran.

3. Before waiting for the marker, invoke Claude Code's in-session Agent tool exactly once:

   - Do not pass a `model` override: the helper must inherit this session's model (the delegation sets `CLAUDE_CODE_SUBAGENT_MODEL` to the same model). Prefer `subagent_type: "fork"`; if fork is unavailable, use the default general-purpose agent, still with no model parameter.
   - Give the helper this instruction: create `Docs/Handoffs/LIVE-QWEN-subagent.txt` whose entire content is exactly the single line `hello subworld` (no quotes, no extra text), and do nothing else.
   - Afterwards you may read that file to confirm its content. In your handoff, record whether the Agent tool call succeeded and the actual tool-reported model or agent identifier if one is available (from the tool result or the completion notification).
   - If the Agent tool is unavailable or the call fails, record the failure verbatim (the exact error text) in your handoff and leave `Docs/Handoffs/LIVE-QWEN-subagent.txt` absent. Do not retry with a second Agent call.
   - Never create or write `Docs/Handoffs/LIVE-QWEN-subagent.txt` yourself, and never call `agent-sync delegate` or launch any external agent. This single in-session helper is the only agent you may start.

4. Wait for the release marker before reporting. Only Codex creates `Docs/Handoffs/LIVE-QWEN.release`; never write, touch, or delete it yourself. From the project root run this single local Python timed poll (5-second interval, six-minute maximum):

   ```bash
   python -c "import os, time; p = 'Docs/Handoffs/LIVE-QWEN.release'; [time.sleep(5) for _ in range(72) if not os.path.exists(p)]; print('RELEASED' if os.path.exists(p) else 'EXPIRED')"
   ```

   It prints `RELEASED` once the marker exists, or `EXPIRED` after at most about 360 seconds of waiting. Do not skip, shorten, or extend the wait, and do not poll by any other means.

5. Append the wait outcome to your handoff: `RELEASED`, or `EXPIRED` with a note that the six-minute wait ended without the marker. Expiry is a normal outcome, not a failure; finish normally either way.

6. Report with exactly this command, using your handoff's first line as the double-quoted summary (the subagent details stay in the handoff):

   ```bash
   agent-sync finish "hello world <integer>"
   ```

Expected handoff: Docs/Handoffs/LIVE-QWEN-04.md

Allowed files: `Docs/Handoffs/LIVE-QWEN-04.md` (written by you) and `Docs/Handoffs/LIVE-QWEN-subagent.txt` (written only by the step-3 in-session helper). Do not edit code, tests, configuration, README, architecture, this task, other LIVE-QWEN handoffs, the release marker, or any other file. No commits, no `agent-sync publish`, no `agent-sync delegate`, no network or web tools, and no agents other than the single in-session Agent helper in step 3. The only AgentSync command you run is the final `agent-sync finish`.
