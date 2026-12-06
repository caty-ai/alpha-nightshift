← [Back to README](../README.md) ｜ 🇯🇵 [日本語版](reference.ja.md)

## Guard modes and evidence schema

All guard commands report or inherit exactly one of these mode values in their output JSON.

| Mode | Meaning |
|---|---|
| `LOCAL_ONLY_REMOTE_UNPROVEN` | Phase 1a: local checks only. No key or network access attempted. |

All Phase 1a evidence documents include the schema version field:

```json
{
  "schema": "alpha-nightshift/text-policy-evidence/v1",
  "mode": "LOCAL_ONLY_REMOTE_UNPROVEN",
  "write_mode": false,
  ...
}
```

---

## Preflight fields and write_mode

The preflight response is always a JSON object with two key fields:

- `write_mode`: boolean, always `false` in Phase 1a. Reports whether this configuration is permitted to mint write tokens or mutate remote state.
- `mode`: one of the guard mode values above.

Additional fields report each prerequisite status as `PROVEN`, `UNPROVEN`, or `UNSUPPORTED`:

- filesystem prerequisites (config paths, ownership, permissions)
- sandbox capability (macOS sandbox.sb renderability)
- identity and UID isolation
- remote GitHub App and installation readiness

In Phase 1a, `write_mode` is unconditionally false regardless of config content.

---

## Publisher policy shape and publication target

The publisher policy is a JSON file that specifies the GitHub App, repository, rulesets, and key material for publication.

### Inactive policy example

The checked-in `config/publisher-policy.example.json` is deliberately owner-incomplete:
- `mode`: "INACTIVE"
- `write_mode`: false
- App ID, installation ID, and account values: zero
- Key path, audit directory path, manifest path: null
- Rulesets: empty array
- Runtime seals: null

A live policy must be publisher-owned mode 0600 and bind the exact identity and paths:
- Publisher UID and repository numeric ID
- App ID and installation ID
- Ruleset IDs and effective rule baselines
- Key path (publisher-owned mode 0600)
- Audit directory (publisher-owned mode 0700)

Additionally seal:
- Scanner manifest path (publisher-owned mode 0600)
- SHA-256 digest, UID, and mode of fixed Bash, Git, jq, gitleaks, curl, openssl, and publisher program files

### Publish target branch pattern

The only allowed publish destination is a broker-generated branch matching this pattern:

```
refs/heads/night-bot/run-YYYYMMDD-NNNN-HEX8
```

Where:
- `YYYYMMDD` is the date
- `NNNN` is a four-digit sequence number
- `HEX8` is an eight-character hex string (e.g., `a1b2c3d4`)

Free-form publish, merge, mutation, and arbitrary command operations remain hard-disabled in both gateway and broker.

---

## Drift monitor verdict vocabulary

The drift-monitor reads an owner-sealed live config and verifies GitHub App permissions, webhook configuration, and installation identity. Terminal results are limited to:

| Verdict | Meaning |
|---|---|
| `MATCH` | All verified invariants match (App permissions, webhook state, installation identity, repository settings, tags, releases match policy baseline) |
| `DRIFT_DENY` | An exact mismatch was detected (policy/runtime/App/installation/ruleset/effective-rules/default-branch/private/tag/release invariants differ) |
| `MONITOR_UNVERIFIED` | Incomplete response, malformed data, pagination timeout, auth failure, revoke failure, or audit failure. Fail-closed. |

The residual value `rule_suite_result:"UNPROVEN_NO_ADMIN_READ"` is explicit because the App still lacks `Administration:read` permission. GitHub's public JWT API exposes webhook configuration, so URL-empty representation is machine-verified. The first live readback must still confirm GitHub's actual disabled-webhook representation.

The control "OAuth user authorization disabled" has no public read API and remains `UNPROVEN_MANUAL_OWNER_BASELINE` — must be checked manually by the owner.

---

## Scanner contract

The scanner accepts an absolute local Git repository path, exact base and candidate commit SHA, and an activation manifest. It performs:

- Clears Git configuration and network/credential mechanisms
- Reads canonical objects by ID from the local Git store
- Applies representation and gitleaks-stdin gates to candidate-introduced commit/tree/blob objects
- Records deterministic local aggregates: object ID, type, size, and raw SHA-256

### Pinned gitleaks version

The scanner uses pinned **gitleaks 8.30.1**. The binary hash is verified on every CI run via SHA-256 checksum comparison:

```
ba52fb1bfabbcde42f032afad3d6e0b19dff8ed105229a16e7caa338bbc0e84f
```

Input path: `/opt/homebrew/Cellar/gitleaks/8.30.1/bin/gitleaks`

### Git-object stdin scanning

The scanner invokes gitleaks on Git objects via stdin:

```sh
gitleaks stdin --policy <policy> < <git-object-bytes>
```

This accepts the object's raw bytes and applies gitleaks policy without requiring file system access.

### MIME allowlist

The MIME allowlist is deliberately narrow. Only these types are accepted:

- `text/plain`
- `application/json`
- Recognized empty content

Denied types (fail-closed in Phase 1a):

- Binary archives (tar, zip, gzip, bzip2, xz)
- Executables (ELF, Mach-O, PE, shell scripts)
- Media (image, audio, video, font)
- Documents (PDF, Office, compressed)
- Opaque or alternate-charset encodings

Common source file types such as `text/x-shellscript` or `text/x-c` will be classified by the `file` command and denied, even if their bytes are valid UTF-8.

### Wrapper and checksum shapes

Whole-payload wrapper content is fail-closed:

- Base64-shaped content
- Hex-shaped content
- Percent-encoded content
- Base64url-shaped content (including sufficiently long kebab-case or underscore-separated tokens)
- Normalization-ambiguous content

Otherwise innocent encoded text, checksums, or wrapper-shaped source data can therefore false-deny in Phase 1a. Supporting those classes requires a separately reviewed representation policy.

### Text validation

Text validation (commit messages, titles, bodies, comments) applies structural checks:

- Valid NFC UTF-8 with no BOM, NUL, CR/CRLF
- No C0/C1 control characters or Unicode line separators
- No noncharacters or unassigned ambiguity
- No bidi controls or default-ignorable code points
- No Unicode format characters (`Cf`) or private-use characters (`Co`)

Conservative byte limits by kind:

| Kind | Maximum bytes | Line rule |
|---|---:|---|
| `title` | 512 | exactly one nonempty line; no LF |
| `commit_message` | 16,384 | nonempty; exactly one terminal LF |
| `body` | 65,536 | nonempty; exactly one terminal LF |
| `comment` | 32,768 | nonempty; exactly one terminal LF |

Text also passes the same pinned gitleaks 8.30.1 stdin policy as Git objects, preserving the same runner behavior (empty-ignore, inline-allow denial, full-byte diagnostic, redacted report, fail-closed).

---

## Revocation runbook

See [night-bot-revocation.md](night-bot-revocation.md) for the complete owner-driven containment procedure.

The runbook provides:
- Dry-run renderer (validates case metadata, prints exact action order without expanding tokens)
- Ordered owner actions (disable services, quarantine spool, revoke tokens, suspend App, revoke keys)
- Readback verification to confirm mutation is blocked
- Recovery procedure requiring fresh owner review and independent approval

---

## Text validation verdict schema

Text validation success emits:

```json
{
  "schema": "alpha-nightshift/text-policy-evidence/v1",
  "mode": "LOCAL_ONLY_REMOTE_UNPROVEN",
  "write_mode": false,
  "verdict": "PASS_LOCAL_ONLY",
  "kind": "body",
  "bytes": 123,
  "accepted_sha256": "...",
  "scanner_policy_sha256": "...",
  "gitleaks_version": "8.30.1",
  "gitleaks_sha256": "ba52fb1bfabbcde42f032afad3d6e0b19dff8ed105229a16e7caa338bbc0e84f"
}
```

Neither success nor denial emits the proposed text itself.

---

## Review-lane adapter settings

| Setting | Default | Meaning |
|---|---|---|
| `GLM_KEY_FILE` | Required for GLM | Absolute path to a regular non-symlink file that is not group- or world-readable. Line 1 is either a bare key or `NAME=value` (no `export`, no quotes). A bare key must not contain `=`; use the `NAME=value` form otherwise. NAME must match `^[A-Z][A-Z0-9_]*$`; the nonempty key uses only letters, digits, `.`, `_`, and `-`. |
| `REVIEW_GLM_MODEL` | `glm-5.4` | GLM adapter model; must match `^[A-Za-z0-9._-]+$`. Set in the adapter environment; `run.sh` currently does not forward this override. |

Each review seat's model and effort are decided as follows: codex requests `gpt-6.2-astra` with `model_reasoning_effort=high`, and grok requests `grok-4.7` with `--effort high`. kimi requests `kimi-code/k3.1-pro` without an effort flag; the effort comes from the operator's Kimi config for that model alias, which must exist. glm requests `glm-5.4` by default with no effort field (this API has no effort level and reasoning is on by default), and rejects a response that is not exactly one JSON object whose `model` equals the request; the error names only a fixed class (`missing`, `invalid` or `different`), never the returned value. opus passes no model or effort flag to the Claude CLI, so both come from the CLI's configured defaults in the config directory it runs with (`REVIEW_CLAUDE_CONFIG_DIR`).

<a id="review-lane-rotation-settings"></a>

## Review-lane rotation settings

| Setting | Scope and example value | Meaning |
|---|---|---|
| `REVIEW_ROTATION_TARGETS` | lane; required whitespace-separated `name=/abs/path` entries | Ordered review target list. Each name must be unique and exactly match the basename of its whitespace-free absolute mirror path; mirrors must be non-bare worktree clones. |
| `REVIEW_ROTATION_STATE` | lane; required absolute path | JSON state file used to record each target's latest attempt and result (`run`, `missing-mirror`, or `refresh-failed`); its parent directory must already exist. |
| `REVIEW_ROTATION_REFRESH` | lane; `1` | Set to `1` to run `GIT_TERMINAL_PROMPT=0 git pull --ff-only --quiet` before review, or `0` to use the current mirror HEAD without refreshing. |
| `REVIEW_ROTATION_RUN` | lane; `lanes/review/run.sh` | Review-lane script invoked after target selection; primarily useful for testing or an operator-controlled wrapper. |

Because lane commands run under `env -i`, every rotation and review setting must be embedded in the `LANE_CMD_2` string, as shown in `config/nightshift.conf.example`. Operators must use whitespace-free paths to non-bare worktree clones and run `mkdir -p "$REPO_ROOT/state/lanes"` before enabling rotation: `rotate.sh` does not create the state parent. Targets with no attempt sort first, then targets rotate by oldest lexicographic `NIGHT_ID`, with list order breaking ties; state is written ahead of the review exec, so a same-night rerun consumes its second slot and an interrupted lane still consumes its turn. A selected missing or invalid mirror is recorded as `missing-mirror`, burns its slot, and fails the lane once per rotation cycle without silently selecting another repository. A stalled refresh is bounded only by the lane timebox, and its turn has already been consumed.

---

<a id="health-lane-settings"></a>

## Health-lane settings

`lanes/health/run.sh` tests a local clone of the selected repository's committed HEAD, without writing to the source checkout. The dispatcher supplies the required `LANE_DIR` and `NIGHT_ID`; embed every `HEALTH_*` setting in the `LANE_CMD_n` string because lanes run under `env -i`.

| Setting | Default | Meaning |
|---|---|---|
| `HEALTH_TARGET_SOURCE` | Unset | Absolute path to a non-bare Git checkout; takes precedence over rotation. The source path's basename becomes the findings' `repo`. |
| `HEALTH_ROTATION_LANE` | Unset | Sibling lane name matching `^lane_[0-9]+$`, such as `lane_1`. Required unless an explicit source is supplied. Reads that lane's root `rotation.json`, requiring the current `NIGHT_ID`, a nonempty `selected`, and an absolute `path`; the `refresh` value is recorded in `health.json` but never used for decisions. |
| `HEALTH_ROTATION_STATE` | Unset | Optional absolute path to the review-rotation state JSON. When selecting through rotation, requires `.targets[selected].last_attempt == NIGHT_ID` and reports `rotation-missing-mirror` when `.targets[selected].last_result == "missing-mirror"`; the file is read only. |
| `HEALTH_TEST_CMD` | Unset | Explicit command executed with `/bin/bash -c` in the clone. Mutually exclusive with `HEALTH_SUITE_GLOB`. |
| `HEALTH_SUITE_GLOB` | Unset | Glob relative to the clone root, for example `tests/*.test.sh`; each matching regular file runs separately with `/bin/bash`. Mutually exclusive with `HEALTH_TEST_CMD`. |
| `HEALTH_TIMEBOX_SEC` | `1800` | Positive integer seconds per command or suite. Expiry terminates the whole command process tree and produces no finding for the timed-out command. |

Without an explicit command or suite glob, detection tries a `Makefile` containing a `test:` target (a `test:=` variable assignment does not count; runs `make test`), then `tests/run.sh`, then `tests/run_tests.sh` (both via `/bin/bash`). Each failed command or suite emits one `test-failure` in `findings.jsonl`; reruns truncate that file. Logs live under `evidence/`, with SHA-256 and byte counts for every log in `evidence/manifest.json`.

Exit `0` means tests ran, even when failures were found. Exit `3` means NO-INPUT, with a `health: NO-INPUT reason=...` summary: `no-test-runner`, `no-suites-matched`, `rotation-evidence-missing` (including invalid or other-night evidence), `rotation-missing-mirror` (the state file records `missing-mirror` for the night, or the selected path is absent, not a Git repository, or bare), or `rotation-state-mismatch`. Exit `1` means a configuration/infrastructure error or timeout. When the evidence manifest cannot be written, a run that would otherwise exit `0` or `3` (NO-INPUT) exits `1` with `result=error reason=evidence-unwritable`. `refresh=skipped` alone is not a failure: `rotate.sh` writes it both for a missing mirror and for `REVIEW_ROTATION_REFRESH=0`, so a healthy unrefreshed night runs normally. The health lane must be numbered **after** its rotation lane; for `HEALTH_ROTATION_LANE=lane_1`, use `LANE_CMD_2` or later and keep lane numbers contiguous.

Once `LANE_DIR` is known, `health.json` is written even for NO-INPUT, configuration errors, and timeouts. It contains `{night_id, repo, source, commit, selection, runner, result, reason, refresh, suites, failures, elapsed_sec, commands}`. `refresh` is the rotation evidence's `refresh` string, or `null` for an explicit source. `selection` is `explicit` or `rotation`; `runner` is `explicit-cmd`, `suite-glob`, `make-test`, `tests-run`, `tests-run_tests`, or `null`; `result` is `ran`, `no-input`, `timeout`, or `error`; `reason` is a string or `null`. Each `commands` entry is `{target, exit_code, elapsed_sec, log}`.

---

<a id="org-consistency-settings"></a>

## Org-consistency settings

The public operator surface below is synchronized with `config/nightshift.conf.example`. Positive-integer settings fail closed when malformed; `OC_L3_WEEKDAY` additionally accepts only ISO weekdays `1` through `7`.

| Setting | Scope and example value | Meaning |
|---|---|---|
| `OC_FRESHNESS_ENFORCE` | daytime digest; `0` | Set to `1` when the lane is enabled to report a missing or stale org-consistency report in the morning digest. |
| `OC_REPORT_DIR` | daytime digest / `oc-suggest`; unset | Report directory override. When unset, it follows the org-consistency directory under the Nightshift state directory. |
| `OC_REPORT_MAX_AGE_DAYS` | daytime digest / `oc-suggest`; `3` | Maximum report age before the freshness sensor warns. |
| `OC_SUGGEST_REPO` | lane and `oc-suggest`; `caty-ai/alpha-nightshift-dev` | Repository used for daytime issue filing and for lane-level self-health attribution. |
| `OC_STATE_DIR` | lane; required absolute path | Non-symlink state root containing mirrors, plans, reports, journals, and the findings ledger. |
| `OC_L2_MAX_REPOS` | lane; `3` | Per-night repository cap for the combined `OC-E`/`OC-F`/`OC-G` queue. |
| `OC_H_MAX_REPOS` | lane; `2` | Independent per-night repository cap for `OC-H`. |
| `OC_L3_MAX_REPOS` | lane; `3` | Repository cap for a scheduled `OC-I`/`OC-J` run; selection rotates by least recent attempt. |
| `OC_L3_WEEKDAY` | lane; `7` | ISO weekday on which L3 is planned (`1` is Monday and `7` is Sunday), derived from `NIGHT_ID`. |
| `OC_EXCLUDE_REPOS` | lane; empty | Comma-separated repository names or `owner/name` values excluded from the target set. |
| `OC_LANG_POLICY` | lane; `4` | Fallback README language policy when the registry does not declare one. `4` means English, Japanese, Simplified Chinese, and Thai; comma lists and semicolon-separated repository overrides are also accepted. |
| `OC_AGENT_DOC_GLOBS` | lane; empty | Comma-separated additional globs for agent-instruction documents beyond the built-in names. |
| `OC_LEFT_SCOPE_WINDOW_NIGHTS` | lane; `30` | Number of nights a finding may remain outside the current target set before it becomes left-scope-expired. |
| `OC_ZERO_STREAK_NIGHTS` | lane; `5` | Consecutive zero-extraction nights that trigger an informational self-health finding. |
| `OC_STALE_ESCALATE_NIGHTS` | lane; `3` | Consecutive stale-target or stale-mirror nights that trigger self-health. |
| `OC_PROMPT_MAX_BYTES` | lane; `262144` | Maximum encoded prompt size per model-seat invocation. Oversized work is recorded as `NOT-RUN` with reason `prompt-too-large`. |
| `OC_SEAT_TIMEOUT_SEC` | lane; `900` | Positive per-invocation timeout for each read-only model seat. |
| `OC_SEAT_CMD` | lane; required for L2/L3 | Full command used by `seat.sh`; it receives the prompt on stdin and runs from a scratch working directory. |

Lane commands are intentionally launched under `env -i`. A top-level assignment in `nightshift.conf` is therefore **not inherited by the lane**: every lane-scoped `OC_*` value must be embedded inside the `LANE_CMD_3` command string, as shown in `config/nightshift.conf.example`. The daytime freshness settings are the exception because the dispatcher and `oc-suggest` read them outside the isolated lane process. Keep `LANE_CMD_n` entries contiguous; dispatch stops at the first missing number.

---

## Digest lane artifacts

Directly below the lane statistics, the digest reads each night’s `lane_*/rotation.json` and `lane_*/health.json` in lane-number order. Rotation appears as `review rotation: <selected> (previous <previous_last_attempt|none>, refresh <refresh>)`; health appears as `health: <repo> runner=<runner|none> result=<result> failures=<failures>/<suites>`, with ` reason=<reason>` appended when non-null. Null previous attempts and runners display as `none`. Missing artifacts produce no lines; unreadable files, invalid JSON or field types, missing required keys, and symlinked files display `review rotation: unreadable (<lane_name>)` or `health: unreadable (<lane_name>)`. A symlinked lane directory displays both unreadable lines if either artifact exists beneath it; otherwise it is ignored.

<a id="lane-status-settings"></a>

## Lane status settings

The morning digest can call an operator-controlled lane-status reporter and render its JSON result. Positive-integer settings fail closed when malformed. Reporter acquisition and contract failures remain visible in the digest but do not make the digest fail.

| Setting | Scope and example value | Meaning |
|---|---|---|
| `LANE_STATUS_CMD` | daytime digest; unset | Shell command run by `/bin/bash -c`. Use an absolute path to an operator-controlled wrapper. Unset or empty omits the section and prints `lane status: not configured` in the footer. |
| `LANE_STATUS_TIMEOUT_SEC` | daytime digest; `120` | Positive timeout in seconds, limited to seven digits. |
| `LANE_STATUS_MAX_ROWS` | daytime digest; `10` | Positive per-list row cap, limited to seven digits. Header counts remain uncapped. |

The reporter must print exactly one JSON object to stdout and exit zero. The run completes only when every descendant process has exited; a reporter that leaves a background child running past `LANE_STATUS_TIMEOUT_SEC` is reported as `timeout` even if it printed valid JSON, so reporters must not leave background processes. Unknown fields are ignored. `errors` and `truncated` are optional and count as empty arrays when absent:

```json
{
  "ci_red": [{"repo":"example/alpha","scope":"main","branch":"main","workflow":"ci","conclusion":"failure","since":"2026-09-04T01:00:00Z"}],
  "lanes": [{"repo":"example/alpha","kind":"issue","number":42,"title":"Choose rollout","owner":"human","stale":false,"reason":"decision needed","state":"hold"}],
  "roster": {"repos":["example/alpha"]},
  "errors": [{"repo":"example/alpha","message":"synthetic error"}],
  "truncated": ["LIST TRUNCATED: example/alpha pulls"]
}
```

The top-level object requires array-valued `ci_red` and `lanes`, plus `roster.repos` as an array of strings. When present, `errors` and `truncated` must be arrays. A top-level failure makes the section unavailable. Rows are checked independently against this closed contract; malformed rows are excluded and counted before filtering or capping:

| Array | Field | Type | Closed values | Printed |
|---|---|---|---|---|
| `ci_red` | `repo` | string | — | yes |
| `ci_red` | `scope` | string | `main`, `pr`, `branch` | no; selects default-branch rows with `main` |
| `ci_red` | `branch` | string | — | yes |
| `ci_red` | `workflow` | string | — | yes |
| `ci_red` | `conclusion` | string | — | no |
| `ci_red` | `since` | string | — | yes |
| `lanes` | `repo` | string | — | yes |
| `lanes` | `kind` | string | `pr`, `issue` | no |
| `lanes` | `number` | integer JSON number | — | yes |
| `lanes` | `title` | string | — | yes |
| `lanes` | `owner` | string | `human`, `alpha`, `unknown` | no; selects the human-owned list |
| `lanes` | `stale` | boolean | — | no; selects the stale list |
| `lanes` | `reason` | string | — | yes |
| `lanes` | `state` | optional string | — | no |

The command runs from per-run scratch space under the night's state directory with `env -i`. Its only environment variables are a minimal `PATH`, quarantined `HOME`, scratch `TMPDIR`, `LANG`, `TERM=dumb`, `NIGHT_ID`, `GIT_CEILING_DIRECTORIES`, and `GH_CONFIG_DIR`. File-based `gh` authentication is available only through `GH_CONFIG_DIR`; `GH_TOKEN`, `GITHUB_TOKEN`, and other caller variables are not passed. The minimal `PATH` excludes version-manager shims, so use an absolute wrapper that establishes any required interpreter environment. The reporter contract permits no network access except through `gh` and no writes outside the state directory; this is an operator contract, not an operating-system sandbox boundary.

---

## Local gateway interface

The gateway accepts only these operations:

- `status`: report current configuration state
- `inspect`: examine objects without mutation
- `preflight`: verify prerequisites (local only)
- `scan`: run Git-object scanner
- `validate_text`: check commit message or text locally
- `publish_status`: report publication attempt status
- `publish_branch`: invoke broker (only after all safety gates pass)

Free-form publish, merge, mutation, and arbitrary command operations are hard-disabled.
