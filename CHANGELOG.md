# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.10] - 2026-12-20

### Changed

- Update `rand` from 0.10.4 to 0.10.5.
- Update `taiki-e/install-action` from v2.90.11 to v2.91.1 and
  `github/codeql-action` from v4.39.5 to v4.39.6.

## [0.1.9] - 2026-12-09

### Changed

- Update `chacha20` to 0.10.2, replacing the yanked 0.10.0 in the lock
  file.

### Security

- Update `serde_json` to 1.0.157, resolving RUSTSEC-2026-0649,
  RUSTSEC-2026-0650, and RUSTSEC-2026-0659.

## [v0.1.8] - 2026-12-06

### Added

- Add a `dvoratt(1)` user manual covering the TUI controls and session output.
- Add a Makefile as the canonical local verification task runner.
- Add repository guidance for coding agents in `AGENTS.md`.
- Add a `.cargo/config.toml` that denies cargo warnings locally, mirroring the
  CI's `CARGO_BUILD_WARNINGS` behavior.

### Changed

- Align CI workflows with github-actions-playbook v1.9: switch from
  `dtolnay/rust-toolchain` to the SHA-pinned
  `actions-rust-lang/setup-rust-toolchain@v2.0.0` (with `cache: false` and the
  singular `target` input), adopt the new self-repository
  `$/.github/...` reusable-workflow syntax, drop the now-unneeded
  `.github/zizmor.yml` superfluous-action suppressions, and update the poutine
  skip list accordingly.
- Move the application implementation into a library target with a thin binary
  launcher, enabling library and documentation tests.
- Reduce crate-level rustdocs to a short README link instead of duplicating the
  user documentation.
- Update the README and CI test script for the Makefile and library target.
- Bump dependencies (patch and minor updates).

### Removed

- Remove the `homepage` field from `Cargo.toml`, refused by Rust 1.101+.
- Remove the obsolete `DOCUMENTATION_UPDATE_SUMMARY.md` file.

## [v0.1.7] - 2026-06-02

### Changed

- Align CI workflows with playbook v1.1 canonical conventions
- Apply matrix job naming conventions
- Bump dependencies (patch and minor updates)
- Update README badges

## [v0.1.6] - 2026-05-14

### Changed

- Relicense from MIT to dual MIT OR Apache-2.0; add `LICENSE-APACHE` alongside
  the renamed `LICENSE-MIT`
- Rename workflows to playbook prefix scheme and align workflow/job/step
  names with the playbook
- Harmonize workflow style with the gcode-language-server reference and apply
  playbook conventions/hardening
- Trigger compatibility matrix on `compat/*` branches
- Drop doc-test step from `test_full.sh`
- Tune Renovate: run on Fridays only, set `minimumReleaseAge` to 3 days, and
  enable platform automerge
- Use idiomatic iterator patterns in `word_queue`
- Bump pinned GitHub Actions (taiki-e/install-action, renovatebot/github-action)
  via Renovate

### Added

- Concurrency groups per workflow type
- `.convco` configuration for release changelog section grouping

## [v0.1.5] - 2026-04-20

### Security

- Update rand 0.10.0 → 0.10.1 (RUSTSEC-2026-0097: unsound aliased mutable
  reference in ThreadRng)

### Changed

- Bump MSRV to 1.95 and edition to 2024
- Switch test runner from cargo test to cargo-nextest
- Harden all GitHub Actions workflows: SHA-pinned actions, least-privilege
  permissions, persist-credentials: false, cache poisoning guard, template
  injection fix, tag filter tightening
- Replace ncipollo/release-action with gh CLI
- Add build provenance attestation (Sigstore)
- Switch homebrew job from PAT to GitHub App token
- Add reusable supply chain workflows (cargo-audit, ci-security) with
  conditional and scheduled callers
- Add Renovate with daily runs, SHA pinning, and automerge for patch/minor

### Added

- `.github/workflows/cargo-audit.yml` reusable dependency audit
- `.github/workflows/ci-security.yml` reusable zizmor + poutine scans
- `.github/workflows/supply-chain-schedule.yml` scheduled caller
- `.github/workflows/renovate.yml` daily Renovate via GitHub App
- `.github/zizmor.yml` and `.github/poutine.yml` tool configuration
- `.github/CODEOWNERS`
- `.config/nextest.toml` with CI profile
- `renovate.json`

## [v0.1.4] - 2026-03-23

### Changed

- Bump GitHub Actions versions
- Replace cargo-audit CI step with cargo-pants
- Bump dependencies

### Added

- Comprehensive documentation for all modules and public items

### Fixed

- Replace placeholder dates in CHANGELOG with actual release dates

## [v0.1.3] - 2026-03-09

### Fixed

- Improved clippy configuration in CI workflows
- Removed outdated rustsec configuration from deny.toml

### Other

- Code formatting improvements
- Test fixes for private field access and non-deterministic tests

## [v0.1.2] - 2026-02-12

### Fixed

- Collapsed nested if statements into match arm guards for better code clarity

## [v0.1.1] - 2025-11-24

### Improved

- Enhanced code quality and idiomatic Rust patterns throughout the codebase

### Fixed

- Resolved void tests and non-deterministic test issues

## [v0.1.0] - 2025-02-05

### Added

- Initial release of Dvorak Typing Practice application
- Terminal-based UI using ratatui
- Multiple word lists for different difficulty levels
- Performance tracking with WPM calculation
- Problem word detection and automatic retry
- Struggle combination tracking
- Fastest/slowest word statistics

[Unreleased]: https://github.com/graelo/dvoratt/compare/v0.1.10...HEAD
[0.1.10]: https://github.com/graelo/dvoratt/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/graelo/dvoratt/compare/v0.1.8...v0.1.9
[v0.1.8]: https://github.com/graelo/dvoratt/compare/v0.1.7...v0.1.8
[v0.1.7]: https://github.com/graelo/dvoratt/compare/v0.1.6...v0.1.7
[v0.1.6]: https://github.com/graelo/dvoratt/compare/v0.1.5...v0.1.6
[v0.1.5]: https://github.com/graelo/dvoratt/compare/v0.1.4...v0.1.5
[v0.1.4]: https://github.com/graelo/dvoratt/compare/v0.1.3...v0.1.4
[v0.1.3]: https://github.com/graelo/dvoratt/compare/v0.1.2...v0.1.3
[v0.1.2]: https://github.com/graelo/dvoratt/compare/v0.1.1...v0.1.2
[v0.1.1]: https://github.com/graelo/dvoratt/compare/v0.1.0...v0.1.1
[v0.1.0]: https://github.com/graelo/dvoratt/releases/tag/v0.1.0
