# LIVE-QWEN-03 hello-world queue probe

Live AgentSync coordination test, not a code change. You are one of four independent DeepSeek Flash sessions submitted by Codex, which is watching provider overflow. Run everything from the project root and follow the steps in order.

1. Generate your own random integer, inclusive 100000 through 999999:

   ```bash
   python -c "import random; print(random.randint(100000, 999999))"
   ```

   Use the number this command prints. Do not hardcode a number, reuse another session's number, or read one from any file.

2. Create `Docs/Handoffs/LIVE-QWEN-03.md`. Its very first line must be exactly:

   ```text
   hello world <integer>
   ```

   Replace `<integer>` with your number: lowercase, single spaces, no quotes, no Markdown markup, no leading whitespace. After that line, briefly record your integer and the commands you ran.

3. Wait for the release marker before reporting. Only Codex creates `Docs/Handoffs/LIVE-QWEN.release`; never write, touch, or delete it yourself. From the project root run this single local Python timed poll (5-second interval, six-minute maximum):

   ```bash
   python -c "import os, time; p = 'Docs/Handoffs/LIVE-QWEN.release'; [time.sleep(5) for _ in range(72) if not os.path.exists(p)]; print('RELEASED' if os.path.exists(p) else 'EXPIRED')"
   ```

   It prints `RELEASED` once the marker exists, or `EXPIRED` after at most about 360 seconds of waiting. Do not skip, shorten, or extend the wait, and do not poll by any other means.

4. Append the wait outcome to your handoff: `RELEASED`, or `EXPIRED` with a note that the six-minute wait ended without the marker. Expiry is a normal outcome, not a failure; finish normally either way.

5. Report with exactly this command, using your handoff's first line as the double-quoted summary:

   ```bash
   agent-sync finish "hello world <integer>"
   ```

Expected handoff: Docs/Handoffs/LIVE-QWEN-03.md

Allowed files: `Docs/Handoffs/LIVE-QWEN-03.md` only. Do not edit code, tests, configuration, README, architecture, this task, other LIVE-QWEN handoffs, the release marker, or any other file. No commits, no `agent-sync publish`, no `agent-sync delegate`, no extra agents or subagents, no network or web tools. The only AgentSync command you run is the final `agent-sync finish`.
