# REVIEW-FIX-001 — Adversarial review of the uncommitted review-finding fixes

Reviewer: external delegated agent (read-only review).
Scope: the uncommitted changes named in `Docs/Tasks/REVIEW-FIX-001-adversarial.md`
only; unrelated work in the same files (PermissionRequest/prompts, `hooks.py`,
`hub_web.py`, `prompts.*`, installer `PermissionRequest` event/timeout) was
ignored. No files other than this handoff were modified; nothing was committed
and no further delegation was made.

## Method and reproduction limits

- Reviewed `git diff` for `delegate.py`, `hub.py`, `app.js`, `cli.py`,
  `completion.py`, `installer.py` and the new/changed tests, then traced the
  callers and data model (`review.py`, `core.py`, `db.py`, `main_session.py`).
- **No test was executed.** `python -m pytest ...` (and `python -m ...`
  generally) was denied by the session's don't-ask permission mode, twice.
  Required tests for this review are "none"; the claims below are static but
  every failure path is deterministic from the code. They are marked
  "not executed" where a run would have been the natural confirmation.
- Read-only shell inspection (`git diff`, `grep`, `sed`, `ls`) was used.

## Findings, ordered by severity

| # | Severity | Area | One-line summary |
|---|----------|------|------------------|
| F1 | High | 3 | `wait --timeout` validation breaks the existing `tests/test_completion.py::test_cli` (`--timeout 0` now exits 2, test expects 1); the new test file says the conflict is recorded in a handoff that does not exist. |
| F2 | Medium | 2 | `_backfill_reports` looks up reviews by `delegation:<id>`, but review events reference `review:<id>` / `completion-event:<id>` — the review half of the backfill is dead code. |
| F3 | Medium | 1 | Blanket `_SECRET_PREFIXES` strip functionally needed, non-secret variables (`SSH_AUTH_SOCK`, `SSH_AGENT_PID`, `GPG_TTY`, `AWS_PROFILE`, `AWS_REGION`, `GOOGLE_CLOUD_PROJECT`, …); `_SECRET_EXEMPT` is empty. |
| F4 | Medium | 1 | Credential names still leak: `PGPASSWORD`, `MYSQL_PWD`, `DB_PASS`, `KAGGLE_KEY`, `*_JWT`, `AUTHORIZATION`/`HTTP_AUTHORIZATION`, `GIT_CONFIG_VALUE_*`, URL-embedded credentials; another provider's `key_env` leaks if its name does not match the regex. |
| F5 | Medium | 2 | Backfill is uncached and runs every overview poll; up to 24×2 `LIKE '%"…"%'` scans of the unindexed `events.references` column per project per 5 s. |
| F6 | Low | 2 | Backfilled `report_count` is capped at 24 (the per-delegation query limit), so the UI can say "24 reports recorded" for a delegation with more. |
| F7 | Low | 2 | Backfill runs after ranking/truncation: a delegation whose report is outside the window and whose lock state is `ended` can still be dropped by the 24-row cap (and recovered rows are not re-ranked by report recency). |
| F8 | Low | 4 | `_remove_ours` cannot preserve an empty container it filled during `install`: pre-install `"Stop": []` / `"hooks": {}` do not survive an install→uninstall cycle, contrary to FIX-002 acceptance criterion 2; the added tests sidestep this sequence. |
| F9 | Low | 4 | `_rollback_opt_out` does not restore the previous opt-out value; it hardcodes the inverse. An uninstall that fails while the client was already opted out clears that opt-out. |
| F10 | Low | 3 | Finite-but-huge `--timeout` passes validation but `args.timeout * 60` overflows to `inf`, recreating the never-times-out bug (e.g. `--timeout 1e308`). |
| F11 | Low | 3 | `(\S.*?)` silently ignores a declaration whose first path character is Unicode whitespace (e.g. NBSP after the colon): old code matched it (and errored loudly), new code treats it as "no declaration". |
| F12 | Nit | 4 | `install` catches only `OSError` around `_atomic_write`; a non-OSError write failure (e.g. `UnicodeEncodeError` from a lone surrogate) leaves the opt-out cleared with no rollback and no domain error. |

Area 2's `_web_entry` `"database"` key and the `app.js` skip-link handler: **no
substantiated findings** (see area 2).

---

## Area 1 — `delegate.py` credential stripping

### F3 (Medium) — over-broad prefixes strip harmless, needed variables

`src/agent_sync/delegate.py:577-579` (`_SECRET_PREFIXES`), used by
`_is_secret_name` (`:584-587`) and applied at `:599-609`.

Concrete failing scenario (non-native provider, the normal qwen/deepseek/glm
route; also `main_session.py:205`, which passes `delegated=False` but still gets
the filter):

- `SSH_AUTH_SOCK` and `SSH_AGENT_PID` start with `SSH_` → removed. `git fetch`
  / `git push` over an SSH remote can no longer use the user's ssh-agent (and
  passphrase-protected keys fail). This affects both delegated agents and the
  user's own `agent-sync start` session on a third-party route.
- `GPG_TTY` / `GPG_AGENT_INFO` start with `GPG_` → removed. `git commit -S` can
  fail with "Inappropriate ioctl for device" or lose the agent TTY.
- `AWS_PROFILE`, `AWS_REGION`, `AWS_DEFAULT_REGION`, `AWS_CONFIG_FILE`,
  `AWS_SHARED_CREDENTIALS_FILE`, `AWS_ENDPOINT_URL` start with `AWS_` → removed.
  `AWS_PROFILE` is not a secret, and losing it silently switches the agent's
  `aws`/`terraform` commands to a different (possibly more privileged) default
  identity — a correctness/safety regression, not just a broken tool.
- `GOOGLE_CLOUD_PROJECT`, `GCP_PROJECT`, `AZURE_CONFIG_DIR`, `GITHUB_REPOSITORY`,
  `GH_HOST`, `HF_HOME`, `HF_ENDPOINT` are likewise removed.

The table right above `_is_secret_name` explicitly reserves
`_SECRET_EXEMPT = set()` for "Names that match the patterns above but are
harmless and needed" (`:580-581`), but it is empty, so none of the above can be
exempted. `AUTHORITY`, `PATH`, `AUTHOR_NAME` and the proxy variables
(`HTTPS_PROXY`, `NO_PROXY`, …) are **not** stripped (checked against the regex
and prefixes): `AUTH` only matches a whole `_AUTH_`/`AUTH_` segment, so
`AUTHORITY` is safe; lowercase and Windows-cased names are handled by
`upper()`; the route's own `key_env` is correctly kept (`:601`). Those checks
pass — the problem is only the prefix rule.

Reproduced: not executed (python denied); substantiated by direct reading of
`_is_secret_name`, `_SECRET_PREFIXES` and the loop at `:597-609`.

### F4 (Medium) — common credential names still leak

Same code (`_SECRET_NAME_RE` at `:573-576`): names are matched only when one of
the listed words is a whole `_`-delimited segment (or exact name) or when the
whole name starts with one of `_SECRET_PREFIXES`.

Concrete examples that are **kept** and therefore handed to the third-party
provider (a delegated agent can print its environment):

- `PGPASSWORD` — the standard libpq password variable; `PASSWORD` is preceded
  by `G`, so the `(?:^|_)` boundary fails. (Regex-tested by inspection.)
- `MYSQL_PWD`, `DB_PASS`, `SMTP_PASS` — `PWD`/`PASS` are not in the list.
- `KAGGLE_KEY`, `STRIPE_KEY` — `_KEY` alone is not `API_KEY`/`ACCESS_KEY`/
  `PRIVATE_KEY`/`SESSION_KEY`.
- `CI_JOB_JWT`, `*_JWT` — not listed.
- `AUTHORIZATION`, `HTTP_AUTHORIZATION` — `AUTH` is followed by `O`, so the
  `AUTH` alternative fails; this is a credential-bearing name in some
  serverless/CGI environments.
- `GIT_CONFIG_VALUE_0`/`GIT_CONFIG_KEY_0` — can carry an `http.extraheader`
  bearer or `url.insteadOf` credential (the GitHub-Actions token channel).
- `DATABASE_URL`, `PIP_INDEX_URL`, `UV_INDEX_URL`, `MONGODB_URI` — any embedded
  `user:password@` value; the filter is name-only.
- Another configured provider's key under a name the regex misses (e.g.
  `LOCAL_KEY`): `_KEY_ENV_RE` (`:55`) accepts it, and only the *current* route's
  `key_env` is force-kept, so the other provider's key is passed through. The
  task's description "keeping only the route's own `key_env`" is therefore not
  actually enforced for keys whose name does not look secret.

Reproduced: not executed; substantiated by regex/prefix inspection and by
`_KEY_ENV_RE`/`_require_key` (`:55`, `:1312-1321`).

Impact note (intent question, not a separate finding): the filter is gated on
`not provider.get("native")`, not on `delegated`, so `main_session.py:205`
(`agent-sync start`) now also loses these variables for non-native routes. The
comment at `:570-572` talks about "a delegated agent's Bash tool"; if the main
session was meant to keep its environment, this is an unintended behavior change
(and F3 is then only a delegated-agent issue). Worth confirming with the
author.

Out-of-scope but adjacent: native providers (including `agy`, which PLAN-004
calls native) bypass the filter entirely, so the same environment reach the
provider there. That matches the task's "non-native" wording, so it is listed
as a limitation, not a finding.

---

## Area 2 — `hub.py` backfill / `_web_entry`, `app.js` skip link

### F2 (Medium) — the review half of `_backfill_reports` can never match

`src/agent_sync/hub.py:546-552`:

```python
reviews = sync.events_referencing(
    f"delegation:{row['id']}", event_type=review.REVIEW_EVENT_TYPE, limit=1
)
```

Review events do not carry a `delegation:` reference. `review.py:18-26`
states this explicitly, and `record_review` writes exactly
`review:<id>`, `reviewed-base:`, `reviewed-head:`, `review-outcome:`,
`completion-event:<id>` (`review.py:384-394`); the CLI reaches reviews only
through `review.record_review` (`cli.py:1042-1048`). `events_referencing`
matches one exact JSON-array element with `LIKE '%"…"%'`
(`core.py:709-740`), so `"delegation:<id>"` never matches and the loop body
only runs if some unrelated `finding_reported` event happens to carry a
`delegation:` element — and `_review_from_event` would return `None` for that
event anyway.

Concrete failing scenario: a delegation whose report **and** review are both
older than the newest 24 events of their kinds (the exact case the backfill
exists for) shows its recovered report but no review block
(`app.js:360`), even though the review exists and `_attach_reviews` would
attach it. This is silent data loss in the UI, not an error. The correct
lookup is `review:<id>` (newest per delegation, matching `_attach_reviews`'
"newest review wins" rule) or, even more precise,
`completion-event:<recovered report event_id>` as `_latest_review_for`
already does (`hub.py:1076-1088`).

No new test covers this: `test_overview_old_delegation_keeps_its_report`
(`tests/test_hub_web.py:365-382`) only checks the report.

Reproduced: not executed; substantiated by the review-event reference list and
the exact-element LIKE matcher.

### F5 (Medium, performance) — uncached per-poll `LIKE` scans

`_web_project_snapshot` calls `_backfill_reports` unconditionally when the DB is
healthy (`hub.py:1034-1035`), outside the revision-keyed cache. For every row
without a report (up to `WEB_SECTION_LIMIT` = 24) it runs one
`events_referencing` query, plus a second one when a report is found
(`hub.py:535-548`). That query is
`WHERE "references" LIKE '%…%' ORDER BY event_id DESC LIMIT ?`
(`core.py:730-738`), and the schema indexes only `events(author_session_id)`
(`db.py:66`): every call is a full `events` scan. The hub browser polls every
5 s (`app.js:24`), so a project with several ended delegations whose reports fell
out of the window pays up to 48 table scans per poll forever, even when the
revision (and therefore every cached section) is unchanged. The module
docstring's bounded-poll argument (`hub.py:19-28`) covers the lock directory and
keyset reads, but not this new per-poll read. Severity depends on history size;
on a large `state.db` this can be noticeable CPU/IO. A report-less row is also
re-queried even though the answer cannot change (the DB is append-only).

Reproduced: not executed; substantiated by the query text, the missing index,
the poll interval, and the cache bypass.

### F6 (Low) — `report_count` is capped at the per-delegation query limit

`hub.py:535-545`: the report events are fetched with
`limit=WEB_SECTION_LIMIT` (24) and `report_count` becomes `len(found)`. A
delegation with more than 24 old reports reports "24 reports recorded"
(`app.js:355-356`) instead of the true count. (The windowed path also
undercounts, so this is not a regression, but the backfill's per-delegation
count is capped even when all reports are available.)

### F7 (Low) — backfill runs after ranking and truncation

`hub.py:1033-1035`: `_web_delegations` ranks and truncates to 24
(`:411-424`, `:568-570`) before `_backfill_reports` sees the rows. A delegation
whose report is outside the window and whose lock state is `ended` is rank 2
("rest"), so when there are 24 live/reported rows it is dropped before the
backfill can recover it; the fix only helps rows that survive ranking (as the
new test's `started_lock_held` does). Recovered rows also keep their rank-2
position instead of being re-ranked by report recency, so the documented order
("most recently reported") is not restored for them. This is an incomplete fix
rather than a new regression: the row was dropped before too.

### No findings — `_web_entry` `"database"` key

`hub.py:939` adds `entry.get("database")`; every entry produced by
`_empty_project`/`_web_project_snapshot` has the key (`str` or `None`), the
contract test was updated (`tests/test_hub_web.py:213-216`), and the only
browser consumer renders it with `textContent` (`app.js:541-545`). No
correctness, error-handling or injection issue found; exposing the path is
consistent with the already-exposed roots and the loopback/token model.

### No findings — `app.js` skip-link handler

`app.js:967-979` prevents the default `#main` navigation, sets
`tabindex="-1"` and focuses `<main>`; the hash (and therefore the `#t=` token
used by `bootstrapToken`, `app.js:29-34`) is preserved, and
`refreshForTokenChange` (`:864-874`) correctly treats an unchanged token as an
unrelated hash change. The skip link is the only `href="#…"` in the shipped
pages (checked). The handler is bound only after `init()` runs, but with
`defer` + `DOMContentLoaded` that is before any realistic activation. No
substantiated bug found. (A modifier-click on the link is swallowed by
`preventDefault`, a UX nit only.)

---

## Area 3 — `cli.py` wait/publish, `completion.py` regex

### F1 (High) — the new `--timeout` validation breaks an existing test

`src/agent_sync/cli.py:1316-1325` now raises `UsageError` for
`timeout <= 0`/non-finite; `cli.main` maps `UsageError` to exit 2
(`cli.py:1383-1384`). `tests/test_completion.py:83-89`
(`test_cli`) still runs `wait ID --timeout 0` and asserts
`returncode == 1` and `"No report yet"` in stdout. With the fix it is exit 2
(`error: wait: --timeout must be a positive number of minutes`), so the test
fails deterministically. This test is selected by FIX-001's own required
command (`-k "cli or completion or wait or publish"`), so the FIX-001 work did
not meet its own test gate.

The new test file acknowledges the conflict in its module docstring
(`tests/test_fix001_cli_completion_edges.py:10-12`) and says it "is recorded in
Docs/Handoffs/FIX-001-cli-completion-edges.md" — but that handoff file does not
exist, and the existing test was not updated (FIX-001 allowed only new tests).
The conflict is therefore recorded nowhere.

Reproduced: not executed (pytest denied); deterministic from the code path
(`parse → _dispatch → UsageError → _fail(…, 2)`).

### F10 (Low) — huge finite timeouts still overflow to `inf`

`cli.py:1319` checks `math.isfinite(args.timeout)` in **minutes**, then
`:1324` passes `args.timeout * 60`. For `args.timeout > float_max / 60`
(≈2.995e306), the product is `inf` (IEEE float overflow is silent in Python),
`completion.wait` then evaluates `elapsed >= inf` forever (`completion.py:249`),
and a started delegation never times out — exactly the class of bug the fix
targets. Concrete: `agent-sync wait ID --timeout 1e308` passes validation and
never returns while the lock is held. Absurd input, hence Low; validating the
seconds value (or `args.timeout <= MAX_MINUTES`) closes it.

Reproduced: not executed; standard float arithmetic.

### F11 (Low) — Unicode whitespace after the colon stops matching entirely

`src/agent_sync/completion.py:39` now requires `(\S.*?)`. Python's `\S` in a
str pattern excludes Unicode whitespace, including U+00A0 (non-breaking space,
explicitly covered by the `\s` docs), while `[ \t]*` does not consume it.
Concrete failing input: `Expected handoff: Docs/Handoffs/H.md` (copy/paste
from rendered HTML/Word). Old regex matched it with the group
`" Docs/…"` and `finish` failed loudly in `_resolve_handoff`; the new regex
returns no match, `_declared_handoff` returns `None`, and `finish` publishes a
legacy report with no handoff reference — silent evidence loss for a
declaration that is not actually empty. The intended fix ("whitespace only is
no declaration") is otherwise correct: all-` \t` bodies, CRLF and a BOM behave
as tested, and an empty declaration no longer hides a later valid one.

Reproduced: not executed; regex semantics.

### `publish --details/--system` with FILE

`cli.py:1249-1256`: `args.file` (the positional FILE) with `--details` or
`--system` now raises the existing "use either FILE or --type/--summary" usage
error; stdin (`-`) is covered too. `--system`/`--details` default to `None`
(`cli.py:291-295`), so ordinary `publish FILE` and
`publish --type/--summary/--details/--system --file …` keep working; no
regression found. Nit only: `publish --details x` with no FILE and no
type/summary now reports "--type and --summary are required together" rather
than naming the missing FILE — accurate enough.

---

## Area 4 — `installer.py` ordering and `_remove_ours`

### F8 (Low) — pre-existing empty containers do not survive install→uninstall

`installer.py:232-239`: `_remove_ours` deletes an event list only when
`removed_here` is true, and deletes `hooks` only when `removed_any` is true —
correct for a file that already had our entries. But `_merge` (`:162-197`)
fills every event list, including one the user had as `[]`, so at uninstall time
`removed_here` is true for that event and the list is deleted.

Concrete failing sequence (FIX-002 acceptance criterion 2):

```
{"hooks": {"Stop": []}}                # user file
→ install → {"hooks": {"Stop": [{"hooks":[agent-sync]}], ...}}
→ uninstall → {}                       # "Stop": [] is gone, not preserved
```

Same for a user `{"hooks": {}}`: install fills it, uninstall deletes it. The
pure-function tests (`tests/test_installer.py:1320-1336`) pass because they
never install first; the end-to-end test (`:1343-1354`) overwrites `Stop` with
`[]` *after* install (deleting our entry manually), so it also never exercises
the pre-existing-empty-container sequence. The stated rule ("already empty
before our removal") is technically met, but the acceptance criterion as
worded ("pre-existing empty `Stop: []` / `hooks: {}` survive an uninstall") is
not. Low impact (semantically empty data), but it is an unverified acceptance
claim.

Reproduced: not executed; deterministic from `_merge` + `_remove_ours`.

### F9 (Low) — rollback does not restore the previous opt-out value

`installer.py:256-263` (`_rollback_opt_out`), called with `True` after a failed
install (`:302`) and with `False` after a failed uninstall (`:359`, `:362`). The
helper's docstring says "restore the previous opt-out", but the code never
reads the previous value; it writes the inverse of the step it is undoing.

- Install failure with no prior opt-out records `disabled: [client]` instead of
  restoring "absent". This is arguably the FIX-002 objective (do not let
  startup silently install after an explicit install failed), but it is not a
  restore and it permanently disables startup auto-setup for that client until
  another explicit install; the docstring is misleading.
- More substantive: an uninstall that fails while the client was *already*
  opted out (e.g. a stale `setup_opt_out.json` plus a copied/restored hooks
  file, or a retry after a rollback itself failed) will run
  `set_setup_opt_out(True)` (a no-op) and then the rollback
  `set_setup_opt_out(False)`, **clearing the user's standing opt-out** even
  though nothing was uninstalled. The next startup setup may then merge hooks
  again.

Reproduced: not executed; deterministic from `set_setup_opt_out`'s XOR logic
(`:445-454`) and the hardcoded rollback argument.

### F12 (Nit) — rollback only covers `OSError`

`install` wraps `_atomic_write` with `except OSError` (`:298-303`).
`_atomic_write` (`:146-159`) can raise `UnicodeEncodeError` (a `ValueError`) for
a settings value containing a lone surrogate — `json.loads('{"x":"\\ud800"}')`
is accepted, and `ensure_ascii=False` + UTF-8 write then fails. In that case the
opt-out has already been cleared, no hooks are written, no rollback runs, and
the caller gets a raw `UnicodeEncodeError` (the CLI still prints `error:` via
its generic `ValueError` handler). Exotic, hence Nit; catching
`(OSError, ValueError)` (or `Exception`) around the write would make the
ordering safe for every failure.

Checked and found correct: the ordering change itself (opt-out recorded before
the hook file, hooks untouched when recording fails, clear `AgentSyncError`
instead of an OSError traceback), the `AgentSyncError`/`OSError` split in
`uninstall`, the Windows locked-file paths (`os.replace` failure → rollback →
`AgentSyncError`, temp file removed), and the empty-container logic for files
that did not contain our entries.

---

## Area 5 — do the new tests fail without the fix?

Static analysis only (pytest denied). "Fails without fix" means the assertion
would not hold against the pre-fix code at `HEAD`.

| New test | Fails without the fix? | Why |
|---|---|---|
| `tests/test_delegate.py::TestClaudeEnv::test_third_party_env_drops_secrets` (507) | Yes | Pre-fix env still contains `GITHUB_TOKEN`, `AWS_SECRET_ACCESS_KEY`, `OTHER_API_KEY`, `MY_PASSWORD`. |
| `tests/test_hub_web.py::test_overview_old_delegation_keeps_its_report` (365) | Yes | Pre-fix `row["report"] is None` (the row is first because of the held lock) and `project["database"]` raises `KeyError`. |
| `tests/test_installer.py::TestOptOutOrdering::test_uninstall_malformed_opt_out_leaves_hooks_untouched` (1226) | Yes | Pre-fix uninstall removes and writes hooks before `set_setup_opt_out` raises; `path.read_bytes() == before` fails. |
| `…test_uninstall_locked_opt_out_leaves_hooks_untouched` (1247) | Yes | Pre-fix hooks are already removed and the raw `OSError` (not `AgentSyncError`) propagates. |
| `…test_install_locked_opt_out_leaves_hooks_untouched` (1271) | Yes | Pre-fix hooks are written before the `OSError`; both assertions fail. |
| `…test_install_write_failure_restores_opt_out` (1284) | Yes | Pre-fix `OSError` is uncaught (`pytest.raises(AgentSyncError)` fails) and the opt-out stays cleared. |
| `…test_uninstall_write_failure_restores_opt_out` (1302) | Yes | Pre-fix the raw `OSError` escapes; no rollback exists. |
| `TestRemoveOursEmptyContainers` pure tests (1320, 1324, 1328) | Yes | Pre-fix `_remove_ours` deletes empty event lists and an emptied `hooks` object. |
| `…test_hooks_object_removed_only_when_we_emptied_it` (1337) | Yes | Pre-fix output is the same for the removed case — actually passes pre-fix; it is a guard, not a discriminator. |
| `…test_uninstall_preserves_user_empty_containers` (1343) | Yes | Pre-fix deletes the `Stop`/`UserPromptSubmit` empty lists. |
| `tests/test_fix001_cli_completion_edges.py` wait-invalid cases (39-46) | Yes | Pre-fix: `nan`/`inf` block until the subprocess timeout (120 s, then `TimeoutExpired`); `0`/`-1` exit 1 instead of 2. |
| …`test_positive_timeout_still_times_out` / `…finds_report` / `test_default_timeout_is_still_four_hours` | No (guards) | Pre-fix behavior already matches. |
| `TestPublishFileFlagEdges` FILE+flag cases (80-99) | Yes | Pre-fix FILE+`--details`/`--system` is silently ignored (exit 0), stdin case exits 1, expected 2. |
| …`test_details_without_type_summary_is_usage_error` (101) | No (guard) | Pre-fix already exits 2 via the "give FILE" branch. |
| …`test_file_alone_still_publishes` / `test_details_and_system_still_work_with_flags` | No (guards) | Same behavior pre-fix. |
| `TestEmptyHandoffDeclarationEdges` (124-153) | Mostly yes | Bodies with trailing ` \t` fail pre-fix (group is `" "`); the body `"Expected handoff:\n"` (no trailing whitespace) returns `None` pre-fix too, so that one parametrization is a guard. `test_real_declaration…` passes both. |
| `test_finish_with_empty_declaration_is_legacy`, `test_cli_finish_with_empty_declaration_succeeds` (155-175) | Yes | Pre-fix `_declared_handoff` returns `" "` and `_resolve_handoff` raises. |

Coverage gaps in the new tests (relevant to the findings above):

- No test for the review half of `_backfill_reports` (F2), the per-poll cost
  (F5), `report_count` > 24 (F6), or the truncation interaction (F7).
- The delegate test only covers names chosen to match the regex; it does not
  assert SSH/GPG/AWS/GOOGLE exemptions (F3) or the missed spellings such as
  `PGPASSWORD` (F4), so the filter's two main weaknesses are untested.
- No test for pre-existing empty containers across the install→uninstall
  sequence (F8), or for a pre-existing opt-out surviving a failed uninstall
  (F9).
- No test covers `app.js` at all (no JS test harness), so the skip-link fix is
  only justified by inspection.

---

## Acceptance criteria check (REVIEW-FIX-001)

1. "The handoff lists substantiated findings ordered by severity, or states
   that none were found per numbered area above." — **Met**: 12 findings
   ordered by severity, each with file:line, scenario and reproduction status;
   area 2's `_web_entry` key and `app.js` skip link explicitly report no
   findings.

## Limitations and unresolved issues

- No tests could be executed: `python -m pytest` (and `python -m`) was denied by
  the session's permission mode. All test-failure claims are static and
  deterministic, but not empirically confirmed in this environment.
- F5's severity depends on real event-table sizes; it should be measured on a
  large `state.db` before deciding whether to cache the backfill or to use the
  report's `completion-event:<id>` reference.
- F2's impact depends on how often a project has both a report and a review
  outside the newest-24 windows; it is exactly the scenario the backfill was
  added for, so the fix is currently half-effective.
- F3/F4 interact: adding `SSH_AUTH_SOCK`, `SSH_AGENT_PID`, `GPG_TTY`,
  `GPG_AGENT_INFO`, `AWS_PROFILE`, `AWS_REGION`, `GOOGLE_CLOUD_PROJECT` to
  `_SECRET_EXEMPT`, and extending the regex with `PASSWORD`-without-boundary
  forms, `PWD`, `PASS`, `_KEY$`, `JWT`, and `AUTHORIZATION`, would address the
  concrete cases without weakening the route-key rule (subject to deciding
  whether the main session should keep its environment at all).
- Architecture (`Docs/Architecture.md`) was consulted; no reviewed fix
  contradicts it. FIX-001's and FIX-002's own handoff files
  (`Docs/Handoffs/FIX-001-cli-completion-edges.md`,
  `Docs/Handoffs/FIX-002-installer-optout-order.md`) are absent, so the
  conflicts/limitations the new tests reference are not recorded there.