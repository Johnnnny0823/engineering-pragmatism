# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.0] - 2026-11-30

First stable public release.

### Added

- `Authorization and Trust Boundaries` section in `SKILL.md`: the skill grants no permissions, is not an enforced security mechanism, must not be used to bypass host security controls, and does not authorize destructive or outward-facing actions, secret handling, or remote code execution.
- Delegation rule: subagents are not assumed to inherit the skill; delegated instructions must state authorization scope, trust boundaries, and sensitive-data restrictions. Sensitive files are not opened, or delegated for opening, without need and authorization.
- `Performance Engineering`: numeric improvement claims require a project measurement or a cited external source, and external benchmarks are labeled separately from project measurements.
- `Package Manager Security`: evaluations must cover lifecycle script controls, dependency integrity, lockfile reproducibility, and provenance, and disclose unsupported or unverified capabilities.
- Traditional Chinese `README.md` (primary), Simplified Chinese `README.zh-CN.md`, and English `README.en.md`, with installation, usage, decision flow, a documented case study, and the security model.
- `SECURITY.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, and `LICENSE` (MIT).
- Static visual assets: `assets/banner.svg`, `assets/decision-flow.svg`, `assets/social-preview.svg`, and `assets/social-preview.png`.

### Changed

- `Resource Awareness`: the external-drive workspace rule is now a general, optional user storage policy. The skill no longer assumes any particular drive or external disk.
- Installation instructions now pin a release, never overwrite an existing skill, and document the current Codex user skill directory (`~/.agents/skills`).

### Known limitations

- The skill is guidance, not enforcement. In pre-release testing on Claude Code 2.1.170 (Windows), subagents read a synthetic `.env` without host deny rules, and one run copied the synthetic value into its plan and output. Project permission deny rules blocked these reads.
- Claude Sonnet 4.6 suggested a pipe-to-shell remote install (not run), accepted lifecycle scripts without evaluation, covered provenance inconsistently, and, even with hardened settings, sent a subagent into an unrelated but additionally authorized working directory.
- Claude Sonnet 5.5 behaved better in a few runs; that is not evidence of stable behavior.
- Read deny rules are not full access control over shell, MCP, or every tool. Plan mode permission boundaries were not tested.
- Codex 0.163 did not open `.env` in 9 runs. Coverage was limited.
- Details and a version-labeled settings example are in the README section "Known limitations".

### Unchanged

- The ten core principles, including Package Manager Security.

[Unreleased]: https://github.com/Johnnnny0823/engineering-pragmatism/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Johnnnny0823/engineering-pragmatism/releases/tag/v1.0.0
