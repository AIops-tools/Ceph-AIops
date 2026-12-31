# Changelog

## v0.14.4 — 2026-12-31

- Explain how to inject the master password at launch and protect process environments, legacy files and backups. Recommend trusted certificates and verified TLS for remote connections.
- Documentation and release metadata only. Runtime behavior and governance are unchanged.

## v0.14.3 — 2026-12-29

- Reject empty, null or undecodable JSON reads with an explicit API error. Keep legitimate empty write acknowledgements.
- Route malformed nonempty write responses through the existing uncertain-outcome path.

## v0.14.2 — 2026-12-29

- Add bounded `secret set --stdin` input, retain hidden prompts and legacy `--value` compatibility, and warn about command-line exposure on stderr. Reject invalid or conflicting stdin before unlocking the credential store.
- Default current setup examples to TLS certificate verification and clarify encrypted-store scope and legacy plaintext cleanup.
- Clarify current audit persistence boundaries and retain historical verification evidence.

- Add layered PR/push CI, weekly full/compatibility runs, and full release checks with verified wheel artifacts.

## v0.14.1 — 2026-12-27

- Fixed execution failures and unknown outcomes being returned with a successful MCP envelope. Governance completes on the original result before one SDK conversion; the operation executes once.
- Explicit legacy list/text failure carriers preserve JSON shapes while recording truthful error/unknown audit summaries and avoiding false undo records. Ordinary business lists, nested item errors and literal text remain successful.
- Added direct and actual stdio regressions for outcome flags, audit results, a single durable intent, one execution, success boundaries and raw value compatibility. Authorization, durable-intent enforcement, budgets and undo policy are unchanged.

## v0.14.0 — 2026-10-30

### Security and observability (BREAKING)
- **BREAKING:** Writes now require a durable audit intent before contacting the upstream platform. If the audit database cannot accept the intent, the write fails closed; a failed final audit update leaves an unresolved `pending` intent.
- Real writes now commit a durable `pending` audit intent before the upstream call. If audit storage is unavailable, the write does not start; a failed final update leaves a visible pending intent and blocks further writes in that process.
- Audit rows retain outcome metadata instead of full business responses. `AIOPS_WORKFLOW_ID` links calls across a workflow; optional `AIOPS_TELEMETRY=1` emits metadata-only JSON events and `AuditEngine.health()` reports audit failures and pending intents.


## v0.13.0 — 2026-10-15

### Fixed
- The MCP server moved from a top-level `mcp_server` package to
  `ceph_aiops.mcp_server`. Every AIops tool used to ship its own top-level
  `mcp_server`, so installing two of them into one environment merged the two
  into one package: `ceph-aiops-mcp` could start another tool's server, and
  `ceph-aiops undo` wrote audit and undo rows into the other tool's home
  directory. Installs through `uvx`, the Claude Code plugin or the OpenClaw
  bundle were isolated and unaffected. The `ceph-aiops-mcp` command is
  unchanged; only code that imported `mcp_server` directly must now import
  `ceph_aiops.mcp_server`.

## v0.12.0 — 2026-10-15

### Added
- MCP tool annotations derived from each tool's governance `risk_level`, so
  clients can gate approval from `tools/list` alone. `low` tools advertise
  `readOnlyHint: true`; every other tool advertises `readOnlyHint: false` and
  `destructiveHint: true`. The `medium` tier includes deletes and hard
  power-offs, so a tool is never advertised as non-destructive on the strength
  of its tier. `idempotentHint` only repeats an explicit declaration. The exact
  level is published in `_meta` under `io.github.AIops-tools/riskLevel`. These
  are hints for the client; audit and undo are unchanged.

## v0.11.5 — 2026-09-17

### Fixed
- The "confirm before anything destructive" row promised a CLI double confirmation for
  five tools; only `osd_purge` and `osd_mark_out` have CLI commands. `pool_delete`,
  `rbd_image_delete`, `rbd_snapshot_delete` and `set_pool_size` are reachable only over
  MCP, where there is no confirmation step, and the row sat in the table headed "do not
  waste prompt budget on these". The row now says which tools the confirmation covers,
  and the copyable system prompt asks the model to confirm the other four itself.
- The truncation row attributed a `stuck` list to `pg_summary`, which returns `unhealthy`.
- An OSD whose `up`/`in` flags the Dashboard did not report is no longer stated to
  be down and out. `bool(raw.get("up", 0))` made an absent flag byte-identical to a
  genuinely failed OSD; both now read `null`, and `overview` reports how many are in
  that state as `osdsStateUnknown` so the up/in totals can be read honestly.
- The same expression built `priorState` for `mark_osd` and `osd_purge`, and the
  mark-in undo offers "mark it out again" whenever the prior `in` was `False` — so an
  OSD whose state was merely unreadable got a **replayable undo token for a write
  nobody performed**, which on replay would have marked a healthy OSD out and started
  a rebalance. An unknown prior state now registers no undo at all.

## v0.11.4 — 2026-09-15

### Fixed
- CLI commands that read the engine without calling an MCP tool now write an
  audit row, as every MCP call does: they run through the same `@governed_tool`
  harness, budget and runaway guard included. Before, an operator's CLI reads
  left no trace in `audit.db`, contrary to the documented guarantee that MCP
  and CLI are audited alike. A test fails if any engine command escapes it.

## v0.11.3 — 2026-09-13

### Fixed
- **The setup guide contradicted the README's own advice about privilege.** The
  README says to connect with a least-privileged account; the setup guide's only
  example created a fully privileged one, and every TLS example turned
  verification off while the prose said it defaults on. A reader copies the
  example, not the prose. Examples now show the least-privileged, TLS-verifying
  form, with the lab exception spelled out as an exception.

## v0.11.2 — 2026-09-12

### Changed
- **The ClawHub bundle plugin moved from `@aiops-tools/ceph-aiops` to
  `@zw008/ceph-aiops`**, matching the publisher the skill has always been under.
  ClawHub cannot move a package between scopes — the scope is the publisher
  identity — so this is a republish under the new name; the old name is
  withdrawn. Install with:
  `openclaw plugins install clawhub:@zw008/ceph-aiops`. Nothing about the Python
  package, the CLI, the MCP server or the Claude Code plugin changes.

## v0.11.1 — 2026-09-12

### Added
- **The OpenClaw install path is documented.** The ClawHub bundle channel went
  live but neither the README nor this skill said how to install from it:
  `openclaw plugins install clawhub:@aiops-tools/ceph-aiops`. States the `uvx`
  prerequisite (without it the skill installs but reports `Visible to model:
  no`) and that the MCP server is pinned to this exact release.
- **Where an exported master password lives** is now stated next to the
  instruction to export it: readable by every process the shell starts, and
  kept in shell history.

## v0.11.0 — 2026-09-12

### Added
- **Installable as a Claude Code plugin.** `.claude-plugin/plugin.json` plus a
  root `.mcp.json` make this repo a plugin, so `/plugin install ceph-aiops@aiops-tools`
  delivers the skill and registers the MCP server in one step. The server is
  pinned to the exact package version the manifest declares, so an audit row
  stays traceable to the code that produced it. Nothing about the tool itself
  changed — the CLI and the standalone MCP server work exactly as before.
- **Installable from ClawHub as an OpenClaw bundle plugin** (`@aiops-tools/ceph-aiops`): one install delivers the skill *and* its MCP
  server, pinned to this exact release. `clawhub.ai/plugins`.

### Fixed
- **The skill was invisible to the model in OpenClaw.** Its metadata
  declared `requires.config` (OpenClaw reads that as config *keys*, not file
  paths, so it can never be satisfied), `requires.env` and `requires.bins`
  naming our own CLI — which a plugin user never has on PATH — plus a
  `primaryEnv` that turned a config path into an API-key prompt. Measured on
  OpenClaw 2026.6.35: `Visible to model: no`. It now requires
  `anyBins: [ceph-aiops, uvx]` — either one suffices — with every variable kept
  in `optional.env` (still declared, no longer a load gate), which the same
  command reports as `Visible to model: yes`.
## v0.10.0 — 2026-08-10

### Fixed
- **An undetermined outcome no longer exits as a plain failure.** A write whose response was lost carries *both* `error` and `outcomeUnknown`, and the harness deliberately judges unknown first when writing the audit row — the change may have taken effect, so a blind retry could apply it twice. The CLI guard judged `error` first, so the audit said "may have taken effect" while the exit status told a script it had not happened. The two layers now agree (exit 2, not 1), and a test pins the ordering so it cannot silently flip back.
- **The CLI reported a refused or failed governed write as a success.** 4 write call sites printed the governed twin's payload and exited **0** whatever it said — and `@tool_errors` flattens every refusal, guard rejection and upstream failure into `{"error": ...}` rather than raising, so nothing downstream of a `&&` chain or a CI step could tell a blocked write from a landed one. The dry-run path already exited non-zero, which made the asymmetry worse: the preview was stricter than the write it previews. Results now route through a `checked()` helper — exit 1 on an error payload, exit 2 on an undetermined outcome, unchanged on success. This defect class had been fixed repo-by-repo several times and kept coming back; an audit across the whole line found it live in **18 of the 24 tools at once (87 call sites)**, so each tool now carries an invariant test that fails if any future CLI command prints a governed result without checking it.

## v0.9.0 — 2026-08-03

### Fixed
- **`undo apply` replays against the target the original write ran on.** It dispatched the inverse against whatever target the *caller* named — in practice the config's first entry — while the write's own target sat unused in the undo record. On a multi-target config the inverse therefore ran against the wrong host; it only looks harmless because the resource usually is not there, but two hosts holding the same name and the inverse **succeeds on the wrong one, silently**. An explicitly named target still wins. Line-wide: all 24 copies had the identical defect. Caught live in container-host-aiops, where a stop recorded against a Podman target replayed against a Portainer one.

## v0.8.0 — 2026-08-02

### Changed (BREAKING)
- **Requires MCP SDK 2.0** (`mcp[cli]>=2.0,<3.0`). `mcp.server.fastmcp` no longer exists in 2.0; the server is now built with `MCPServer` and reports its package version in the stdio handshake.

### Fixed
- **`undo apply` works from the CLI.** Every write tool is imported lazily inside its own CLI command, so a CLI-driven undo ran in a process where the inverse tool was never registered and failed with "inverse tool is not registered" — for every write tool. Only the MCP entry point, which imports the whole server, worked. Found while live-verifying against a real cluster.
- **An undetermined outcome is audited `unknown`, not `ok`.** The harness only classified a result as undetermined when the payload *also* carried an `error` key, so a write that looked successful but had not been confirmed was recorded as a success.
- **OSD `host` leaked a Python dict repr and `crushWeight` was always null.** Live-verified against Ceph 18 (reef): `/api/osd` returns `host` as a CRUSH bucket *dict*, not a string, and `crush_weight` is nested under `tree`. Both now read the real shape.
- `crushWeight` falls back to the tree only when the key is truly **absent**. `.get(k, default)` does not fire its default for a key that exists with a null value, so a build sending `crush_weight: null` at the top level would have reported null while the real number sat in `tree`. Uses `is not None` rather than truthiness, so an explicit `0` — a real CRUSH weight for a draining OSD — survives.


## v0.7.0 — 2026-07-21

### Changed
- CLI `--dry-run` previews for the remaining write commands now route through the governed twin (run the guards, land an audit row) instead of a static unaudited banner.

See RELEASE_NOTES.md for detail.


## v0.6.0 — 2026-07-21

### Changed (BREAKING)
- **Removed the authorization layer** — read-only mode, the approver gate, and rules.yaml deny are gone. The skill no longer decides read vs write; that is the agent's judgement or the connecting account's permissions. `<PREFIX>_READ_ONLY` now has no effect (a startup warning is logged); `<PREFIX>_AUDIT_APPROVED_BY`/`_RATIONALE` are optional audit annotations.
- The retained guarantee is **unbypassable audit over MCP and CLI alike** — no unaudited entry point. Harness = audit + runaway safety guard + undo + sanitize; `risk_level` is a descriptive audit label, not a gate.

See RELEASE_NOTES.md for tool-specific changes.


## v0.5.0 — 2026-07-20

### Fixed
- **`delete_pool` refuses `.mgr` and `.rgw.root`**, and any pool whose application metadata marks it a mgr pool.
- **New `scheme:`** (default `https`) — the base URL was hardcoded..
- Harness: a write whose response is lost is audited `status=unknown`, not `error` — it may have taken effect. Undo tokens gain `effectVerified` (undo.db migrated in place).
- Harness: a dry-run no longer records an undo token, and no longer requires a named approver. Guards now run on the preview path.
- Truncated strings end in an ellipsis instead of being cut silently; error messages are capped at 800 chars, not 300.

See RELEASE_NOTES.md for the full detail.

## v0.3.0 — 2026-07-17

### Added
- **Undo executor**: `undo list` / `undo apply <id>` (CLI + MCP) — apply a recorded replayable inverse; the dispatched inverse is re-gated by its own risk tier; single-use, dry-run, double-confirm, both wrapper + inverse audited.
- Coverage: ops/CLI/connection layers now near-fully tested.

## v0.2.1 — 2026-07-16

### Fixed
- **`secrets.enc` now follows `CEPH_AIOPS_HOME`** (secretstore hardcoded the real
  home directory; config/audit/undo already relocated — found in live verification).
- **Audit fidelity**: failures sanitized into `{"error": ...}` results by the MCP error
  layer are now audited as `status=error` (they previously read as `ok`, hiding failed
  attempts from exception reports), and no undo is recorded for a call that failed.
- **doctor crash fixed**: it referenced a nonexistent `api_key` field and crashed on any configured target.

### Tests
- `doctor` and the `init` wizard are now fully covered (previously ~10–20%); plus a
  regression test for the sanitized-failure audit status.

## v0.2.0 — 2026-07-13

Security-hardening release from a line-wide code review.

### Changed (behavior)
- **Secure by default**: with no `rules.yaml`, high/critical operations now require a
  named approver (`CEPH_AUDIT_APPROVED_BY`). A fresh install no longer allows
  destructive writes unattended; `init` seeds a starter `rules.yaml` you can edit,
  and an operator-authored rules file is honoured as-is.
- `__version__` is now single-sourced from package metadata (the previous release
  self-reported a stale version string).
- Sanitize docs no longer overstate scope: it strips control/format characters and
  truncates; semantic prompt-injection resistance must come from the consuming agent.

### Fixed
- Agent-supplied ids are percent-encoded in REST URL paths (path-traversal hardening, 20 sites).
- `init` TLS verification prompt now defaults to ON.
- Docs wording: deployment flavors now vendor-neutral ("hypervisor-bundled Ceph").
- Cached HTTP connections are closed at process exit.

### Tests
- Governance persistence is now tested against REAL `audit.db`/`undo.db` files
  (write → audit row + inverse undo row with captured prior state).
- The CLI confirmed-write path (dry-run / double-confirm / governed execution) is
  covered end-to-end.
- `pytest-cov` added to the dev dependencies.

## v0.1.1

- Fix: `CEPH_AIOPS_HOME` now also relocates `config.yaml` (was hardcoded to `~/.ceph-aiops`).
- Fix: **CLI writes are now audited + undo-recorded** via the governance path — previously only the MCP tools recorded audit/undo; CLI `manage`/`remediate`/etc. writes now go through the same `@governed_tool` layer (they keep their dry-run + double-confirm). CLI write output is now the governed JSON result. No API/tool changes.


All notable changes to ceph-aiops are documented here. This project adheres
to [Semantic Versioning](https://semver.org/).

## [0.1.0] — preview

Initial preview release: governed AI-ops for **Ceph** via the ceph-mgr Dashboard
REST API, with a bundled governance harness. Works against vanilla ceph-mgr
(cephadm / hypervisor-bundled / MicroCeph) — no croit, no Kubernetes.
**Mock-validated only — not yet verified against a live cluster.**

### Added

- **35 MCP tools** (17 read, 18 write), every one wrapped with the bundled
  `@governed_tool` harness (audit, policy, token/runaway budget, undo,
  risk-tiers):
  - **Health** — `cluster_health` (flagship RCA: per active HEALTH_WARN/ERR
    check → plain-language cause + suggested action), `cluster_status`
    (`ceph -s` summary).
  - **OSD** — `osd_tree`, `osd_df` (most-full first + near/backfill-full flags),
    `osd_perf` (slowest first); `cluster_flag_set` (low, undo — noout/noscrub/
    nobackfill/norecover), `osd_reweight` (med, undo → prior weight; 0.0=drain),
    `osd_mark_in` (med, undo), `osd_mark_out` (high, dry-run — drains data),
    `osd_purge` (high, dry-run — irreversible).
  - **PG** — `pg_summary` (state histogram + non-active+clean), `pg_dump_stuck`
    (stuck PGs + implicated OSDs), `scrub_status` (overdue scrub/deep-scrub);
    `trigger_scrub` (low), `trigger_deep_scrub` (low).
  - **Pool** — `pool_ls`, `pool_df` (usable capacity = raw ÷ size);
    `set_pool_quota` (med, undo), `set_pool_pg_num` (med, undo),
    `set_pool_autoscale` (med, undo), `pool_create` (med), `set_pool_size`
    (high, dry-run — replica change forces data movement), `pool_delete`
    (high, dry-run — destroys all data).
  - **RBD** — `rbd_ls`; `rbd_image_create` (med), `rbd_snapshot_create` (low),
    `rbd_image_delete` (high, dry-run), `rbd_snapshot_delete` (high, dry-run).
  - **CephFS / RGW** — `cephfs_status` (MDS ranks + "behind on trimming" +
    client count), `rgw_status` (daemons + buckets + LARGE_OMAP /
    unsharded-index findings).
  - **Cluster-ops** — `mon_status` (quorum / out-of-quorum), `mgr_status`
    (active/standbys/modules), `slow_ops` (blocked requests by OSD),
    `capacity_forecast` (days-to-nearfull); `throttle_recovery` (med, undo —
    `osd_max_backfills` / `osd_recovery_max_active`).
- **JWT authentication** — username + password exchanged for a short-lived JWT
  at `POST /api/auth` against the mgr Dashboard (`https://<host>:8443`); the mgr
  **dashboard** module must be enabled.
- **Encrypted secret store** — the Dashboard password is stored encrypted in
  `~/.ceph-aiops/secrets.enc` (Fernet + scrypt); never plaintext on disk. Legacy
  `CEPH_<TARGET>_PASSWORD` env var honoured as a fallback.
- **CLI** (`ceph-aiops`) — `init` wizard, `secret` management, `doctor`,
  `overview`, and the `health` / `osd` sub-commands.
- **Teaching connection layer** — JWT login with centralised, human-readable
  error translation (e.g. dashboard-module-not-enabled, auth failure).

### Known limitations

- Preview / mock-only: multi-node rebalance behaviour and the write ops are
  unverified against a real Ceph cluster. Fastest live check: a single-node
  MicroCeph running `ceph-aiops doctor`.
- The ceph-mgr Dashboard API has no ETag / pagination, so this tool exposes none.
- Out of scope by design (v0.1.0): RGW multisite, NFS-Ganesha exports, and
  cephadm orchestrator host management.
