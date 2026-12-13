# Changelog

All notable public updates to the **Crenox Pro** platform will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.1-rc.2] - 2026-12-13 (Release Candidate)

### Fixed
- **Workstation Sync Credential Retention**: Prevented `crenox sync` executed outside a Git repository from clearing `device_token` in the global workstation configuration.
- **License Activation Re-Keying**: Preserved `agent_key` and controller settings across unlicensed initialization, restarts, and live license activation (`/api/v1/license/renew`).
- **Windows `-auto-tls` Installer Syntax**: Fixed `/install.ps1` parameter default emission to valid PowerShell boolean syntax (`$true` / `$false`).
- **Context Redaction**: Extended terminal and historical scan context masking to redact split and concatenated token literals completely.
- **Fresh Repository Hook Integrity**: Eliminated false-positive `TAMPER_DETECTED` events on the first commit of newly initialized or cloned repositories already protected by active global Git hooks.
- **YAML Policy Contact Preservation**: Preserved `notifications.<rule>.contact` end-to-end across YAML import/export, policy sync, and blocked-commit output.
- **CLI & API Parity**: Added the required `--token` flag to blocked-commit bypass hints, aligned missing-flag exit codes to `2` (`USAGE`), stopped HTML closing tags from extending matched secret tokens, removed duplicate PascalCase keys from history scan and purge backup JSON responses, and cleaned CLI help text.

### Security & Performance
- **Workstation Role Verification**: Added cryptographic signing and integrity verification for workstation RBAC seat roles during enrollment and synchronization.
- **Hardware Migration Enforcement**: Aligned enrollment token issuance with hardware migration grace window verification (`403 NODE_LOCK_EXPIRED` after expiry).
- **Step-Up Authentication Enforcement**: Enforced administrator password re-verification (`X-Crenox-Admin-Password` header or `POST` `password` field, returning `403 STEP_UP_AUTH_REQUIRED` otherwise) for `/api/v1/config/allowlist/reveal` and `/api/v1/config/export?unmasked=true`.
- **OTA & Air-Gapped Hardening**: Added `CRENOX_OTA_OFFLINE=true` zero-outbound mode, SemVer-ordered channel resolution (`stable`/`beta`), writable `<db-dir>/agents/` staging for hardened `systemd` units, and direct sealed-binary upload support in the web console without requiring a separate detached signature.
- **CSV Export Hardening**: Switched `/api/v1/audit/export?format=csv` to strict RFC 4180 CSV encoding with spreadsheet formula-injection neutralization.
- **Executive Report Improvements**: Cached the weekly HTML report template once per process, computed compliance score and interception efficacy dynamically from audit telemetry, and reported accurate heap memory metrics.

---

## [1.0.1-rc.1] - 2026-12-01 (Release Candidate)

### Added
- **Historical Test Coverage Flag (`--include-tests`)**: Added `--include-tests` to `crenox scan --history` to explicitly include test directories and files during repository audits regardless of default `skip_test_files: true` policy settings.
- **Policy Streaming Threshold (`max_file_size_bytes`)**: Wired `scan_engine.max_file_size_bytes` across YAML templates, API policy configuration, and runtime evaluation. On licensed workstations, files exceeding this threshold automatically switch to 64 KB constant-memory streaming rather than being skipped; unlicensed evaluation mode continues enforcing the `512 KB` staged quota.
- **Expanded Normalization & Signature Coverage**: Added hexadecimal escape and raw hex decoding, numeric HTML entity decoding, same-line string concatenation assembly, JWK private key detection (while keeping public JWKS endpoints clean), and updated Microsoft Teams `webhookb2` signatures.

### Changed
- **False-Positive Mode & Path Exclusions**: Unified `false_positive_mode: "strict"` behavior across staged, worktree, and streaming `ScanReader` paths, and refined `exclude_paths` (such as `locales/` and `i18n/`) to suppress generic keyword noise while still catching high-confidence credentials.
- **Policy Validation & Upgrade Continuity**: Enabled bounded regex character classes and quantifiers (`[]`, `{}`, `+`) in `allowlist.patterns`, preserved upgrade defaults cleanly from `v1.0.0`, and refined multi-call fleet session continuity and hook health verification.

---

## [1.0.1-beta] - 2026-11-18 (Pre-Release)

### Added
- **Offline Workstation Leases (`offline_lease_hours`)**: Centrally configurable offline authorization windows (`1–8760` hours, default `72`) governed via Engine Settings, REST API, and YAML policy.
- **Repository Exemption Context**: Bypass submissions and approvals retain originating repository and branch metadata across console reviews and audit records.
- **Recovery & Preflight Tooling**: Added `crenox hook verify --heal`, controller public-key preflight (`GET /api/v1/fleet/public-key`), custom installer directories (`--dir` / `-Dir`), and inactive token cleanup (`POST /api/v1/fleet/tokens/purge`).

### Changed
- **Protection v1.1 & Fleet Continuity**: Upgraded workstation integrity enforcement, seat-preserving upgrades and multi-runner unlimited-token downloads, Git `worktreeConfig` compatibility, clean authorized `hook uninstall`, full CSV/JSON audit exports, and in-place controller upgrades from `v1.0.0`.

### Security
- **Authentication & Session Hardening**: Enforced OIDC `id_token` nonce verification, hardened endpoint authorization boundaries, and stabilized offline audit queue delivery.

---

## [1.0.0] - 2026-11-11

### Added
- **General Availability**: Official enterprise production release of Crenox Pro platform.
- **Workstation RBAC**: Centralized role enforcement restricting security hook configuration to authorized administrators.

### Changed
- **Engine Performance & Stability**: Enhanced scanning throughput and fleet node-binding stability across enterprise environments.

### Security
- **Tamper Resistance**: Hardened pre-commit verification and fail-closed protections across enrolled workstations.

---

## [0.0.1-beta] - 2026-10-24

### Added
- **Central Management Controller (`crenox-master`)**: REST API, administrative web console, strict hardware node-bound licensing enforcement with a 14-day hardware migration grace period, automatic database re-keying on license renewal, remote initial-setup token protection (`initial-setup.token`), and centralized policy distribution.
- **Workstation Security Agent (`crenox-agent` / `crenox`)**: Pre-commit, commit-msg, and merge hooks evaluating staged code buffers and filenames in memory prior to commit completion.
- **Detection Pipeline**: Pattern matching against built-in and custom signature rules, entropy evaluation, and contextual filtering.
- **Allowlist Controls**: Masking of sensitive tokens in management interfaces and audited step-up authorization for plaintext access.
- **Hook Integrity Verification**: Detection of configuration drift for Git hook settings (`core.hooksPath`) with automatic remediation.
- **Audit Logging**: Append-only, tamper-evident audit ledger with CSV and JSON export capabilities.
- **Enterprise Single Sign-On (SSO)**: OpenID Connect (OIDC) and reverse proxy authentication header support.
- **Exemption Lifecycle**: Supervised developer bypass requests with cryptographically signed authorizations.
- **Git History Redaction**: Historical commit scanning with worker pools, safety reference snapshots, and commit graph rebuilding.
- **Process Memory & Runtime Hardening**: Ephemeral credential ingestion, core dump suppression, and environment boundary enforcement.
- **Distribution & Updates**: Authenticated agent downloads via single-use tickets with target OS binary format verification, `X-Crenox-SHA256` headers, and dual-channel (`stable` and `beta`) signed OTA update manifests.

[1.0.1-rc.2]: https://github.com/crenoxhq/crenox-pro/blob/main/CHANGELOG.md
[1.0.1-rc.1]: https://github.com/crenoxhq/crenox-pro/blob/main/CHANGELOG.md
[1.0.1-beta]: https://github.com/crenoxhq/crenox-pro/blob/main/CHANGELOG.md
[1.0.0]: https://github.com/crenoxhq/crenox-pro/blob/main/CHANGELOG.md
[0.0.1-beta]: https://github.com/crenoxhq/crenox-pro/blob/main/CHANGELOG.md
