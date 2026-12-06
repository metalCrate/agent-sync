# UPSTREAM-001 handoff: Three-model setup for the delegate-qwen skill

Task: `Docs/Tasks/UPSTREAM-001-delegate-models.md`
Date: 2026-12-06
Status: **Complete — all 4 acceptance criteria pass.** One deviation during execution (permission denial, resolved by explicit user approval; see below).

## Changed files

### 1. `C:\Users\PC\.claude\skills\delegate-qwen\SKILL.md`

Encoding preserved: UTF-8 with BOM, LF line endings (verified before and after).

**Edit A — "Available models" list (was lines 12–15, now lines 12–14):**

Before:
```markdown
- qwen4-max: complex implementation and review
- glm-5.4: alternative flagship coding agent
- deepseek-v4-pro-0813: complex reasoning
- deepseek-v4.1-flash-1017: routine coding and exploration
```

After:
```markdown
- deepseek-v4.1-flash-1017: default; bounded fixes, regression tests, routine refactoring, repository exploration
- qwen4-max: difficult, well-specified implementation that spans multiple files
- glm-5.4: independent review, a second diagnosis, or a fresh attempt when the first model stalls
```

`deepseek-v4-pro-0813` no longer appears anywhere in the file (it occurred only in this list).

**Edit B — "Delegation procedure" step 2 (was line 37):**

Before:
```markdown
2. Select an appropriate model.
```

After:
```markdown
2. Select a model by role: deepseek-v4.1-flash-1017 by default;
   qwen4-max for difficult, well-specified multi-file implementation;
   glm-5.4 for independent review, a second diagnosis, or a fresh
   attempt when the first model stalls.
```

**Edit C — "External launcher" section, inserted after "Use absolute paths when possible." (was line 60):**

Before: no such instruction existed.

After (added lines):
```markdown
Always pass the selected model explicitly with -Model;
never rely on the launcher's default.
```

Not modified: frontmatter, "When to delegate", approval flow (steps 3–11), task/handoff requirements, security rules, responsibility section, and the example command (which already used `deepseek-v4.1-flash-1017`).

### 2. `C:\Users\PC\.claude\tools\Open-QwenAgent.ps1`

Encoding preserved: no BOM, CRLF (verified before and after). Line 2 only:

Before:
```powershell
    [string]$Model = "qwen4-max",
```
After:
```powershell
    [string]$Model = "deepseek-v4.1-flash-1017",
```

### 3. `C:\Users\PC\.claude\tools\Start-QwenAgent.ps1`

Encoding preserved: no BOM, CRLF (verified before and after). Line 2 only:

Before:
```powershell
    [string]$Model = "qwen4-max",
```
After:
```powershell
    [string]$Model = "deepseek-v4.1-flash-1017",
```

Authentication setup, provider URL, and environment variable handling untouched. No `ValidateSet` or other restrictions added; `[string]$Model` still accepts any explicit value.

### 4. `Docs/Handoffs/UPSTREAM-001.md` (this file, new)

## Verification commands and real output

Neither launcher was executed. No model was called. No API key was read or printed. No git commits were made.

### Criteria 2–4: PowerShell 5.1 parse, parsed default, forwarding

Command (run from Git Bash; `ParseFile` only parses, it does not run the scripts):

```
powershell.exe -NoProfile -Command '
$files = @("C:\Users\PC\.claude\tools\Open-QwenAgent.ps1","C:\Users\PC\.claude\tools\Start-QwenAgent.ps1")
foreach ($f in $files) {
  $t=$null; $e=$null
  $ast=[System.Management.Automation.Language.Parser]::ParseFile($f,[ref]$t,[ref]$e)
  Write-Output ("FILE: " + $f)
  Write-Output ("ParseErrors: " + $e.Count)
  foreach ($err in $e) { Write-Output ("  " + $err.Message) }
  $p = $ast.ParamBlock.Parameters | Where-Object { $_.Name.VariablePath.UserPath -eq "Model" }
  Write-Output ("Model default: " + $p.DefaultValue.Extent.Text)
}
Write-Output "--- Open-QwenAgent.ps1 forwarding lines ---"
Select-String -Path "C:\Users\PC\.claude\tools\Open-QwenAgent.ps1" -Pattern "Launcher|Model" | ForEach-Object { Write-Output ($_.LineNumber.ToString() + ": " + $_.Line) }
'
```

Actual output:

```
FILE: C:\Users\PC\.claude\tools\Open-QwenAgent.ps1
ParseErrors: 0
Model default: "deepseek-v4.1-flash-1017"
FILE: C:\Users\PC\.claude\tools\Start-QwenAgent.ps1
ParseErrors: 0
Model default: "deepseek-v4.1-flash-1017"
--- Open-QwenAgent.ps1 forwarding lines ---
2:     [string]$Model = "deepseek-v4.1-flash-1017",
12: $Launcher = "$HOME\.claude\tools\Start-QwenAgent.ps1"
14: if (-not (Test-Path -LiteralPath $Launcher)) {
33:     "`"$Launcher`""
34:     "-Model"
35:     "`"$Model`""
49: Write-Host "Model: $Model"
```

- Criterion 2 (parse without errors): **PASS** — 0 parse errors in both scripts.
- Criterion 3 (parsed default): **PASS** — `"deepseek-v4.1-flash-1017"` in both.
- Criterion 4 (forwarding): **PASS** — the `$Arguments` array passed to `Start-Process powershell.exe -File $Launcher` still contains `"-Model"` followed by `` "`"$Model`"" `` (lines 33–35); this block was not modified.

### Criterion 1: distinct model IDs in SKILL.md

Command:

```
python -I -c "
import pathlib, re
text = pathlib.Path(r'C:\Users\PC\.claude\skills\delegate-qwen\SKILL.md').read_bytes().decode('utf-8-sig')
ids = sorted(set(re.findall(r'(?:deepseek-v[0-9][\w.\-]*|qwen[0-9][\w.\-]*|glm-[0-9][\w.\-]*)', text)))
print('Distinct model IDs:', ids)
print('Exactly the three required:', set(ids) == {'deepseek-v4.1-flash-1017', 'qwen4-max', 'glm-5.4'})
"
```

Actual output:

```
Distinct model IDs: ['deepseek-v4.1-flash-1017', 'glm-5.4', 'qwen4-max']
Exactly the three required: True
```

- Criterion 1: **PASS**.

### Encoding / line-ending preservation

Command (run before editing and again after all edits; post-edit output shown):

```
python -I -c "
import pathlib
for p in [r'C:\Users\PC\.claude\skills\delegate-qwen\SKILL.md', r'C:\Users\PC\.claude\tools\Open-QwenAgent.ps1', r'C:\Users\PC\.claude\tools\Start-QwenAgent.ps1']:
    b = pathlib.Path(p).read_bytes()
    print(p)
    print('  BOM:', b[:3] == b'\xef\xbb\xbf', '| CRLF:', b.count(b'\r\n'), '| bare LF:', b.count(b'\n') - b.count(b'\r\n'), '| bytes:', len(b))
"
```

Actual post-edit output (per-file checks):

```
SKILL.md            BOM: True  | CRLF: 0  | bare LF: 115
Open-QwenAgent.ps1  BOM: False | CRLF: 50 | bare LF: 0
Start-QwenAgent.ps1 BOM: False | CRLF: 119 | bare LF: 0
```

Pre-edit baseline: SKILL.md BOM + LF (110 LF), Open-QwenAgent.ps1 no BOM + 50 CRLF, Start-QwenAgent.ps1 no BOM + 119 CRLF. BOM and line-ending style unchanged in all three files; SKILL.md LF count changed only by the net line-count difference of the edits.

## Deviations and issues

1. **Permission denial, resolved by user approval.** The first attempt at Edit A (replacing the "Available models" list) was denied by the Claude Code auto-mode permission classifier, which flagged editing an out-of-repo agent instruction file. Edits B and C to the same file and both launcher edits were permitted. I stopped, reported the inconsistent intermediate state, and asked the user; the user explicitly approved applying Edit A ("Yes, apply it"), after which it succeeded. No workaround was attempted.
2. **Intermediate failed check (resolved).** Before Edit A was approved, the model-ID check failed (`deepseek-v4-pro-0813` still present), as expected. A first post-edit check also printed `False` due to an overly loose regex matching the provider/launcher names `QwenCloud` and `QwenAgent.ps1`; the corrected model-ID-specific regex (output above) passes. Recorded for transparency; the final state meets criterion 1.

## Limitations / unresolved issues

- The launchers were not run end-to-end (prohibited by the task), so runtime behavior of an actual delegated session with the new default was not exercised; verification is parse-level plus content inspection only.
- No other files under `C:\Users\PC\.claude` or `C:\Users\PC\.claude-qwen` were read or modified beyond the three target files. Nothing in the AgentSync repository was changed except this handoff.
