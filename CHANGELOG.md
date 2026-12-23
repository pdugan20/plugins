# Changelog

All notable changes to this marketplace are documented in this file.

## [Unreleased]

## [3.12.0] - 2026-12-23

### Changed

- Updated Patrick Skills to [3.9.1](https://github.com/pdugan20/skills/releases/tag/v3.9.1) for Claude Code
  and Codex. `bootstrap-repository` suggests skills and plugins for a new repository, and
  `code-native-ui-ideation` has agents check every option before sharing it.

## [3.11.0] - 2026-12-23

### Changed

- Updated ClaudeLint to [1.1.0](https://github.com/pdugan20/claudelint/releases/tag/v1.1.0)
  for Claude Code and Codex. It can check that project skills name npm scripts and files that
  exist, and it accepts current Claude Code permission and sandbox settings. Update the project's
  `claude-code-lint` package separately to use the new rules.

## [3.10.1] - 2026-12-20

### Changed

- Updated ClaudeLint to [1.0.1](https://github.com/pdugan20/claudelint/releases/tag/v1.0.1)
  for Claude Code and Codex. The formatting skill lists the files it checks and explains
  how to preview changes. Update the project's `claude-code-lint` package separately for
  the fixes to workspace selection, file counts and batch performance.

## [3.10.0] - 2026-12-20

### Changed

- Updated ClaudeLint to 1.0.0 for Claude Code and Codex. Update the project's `claude-code-lint`
  package separately. Remove `--fast` and `--stats` from scripts and check rule overrides before
  upgrading. See the [v1 upgrade guide](https://claudelint.com/guide/upgrading-to-v1) for changes
  to warning limits, exit codes and autofixes.

## [3.9.1] - 2026-12-19

### Changed

- Updated ClaudeLint to 0.18.1 for Claude Code and Codex. The validation skills now ask the agent
  to check which instruction files the project targets and flag missing Codex coverage.

## [3.9.0] - 2026-12-19

### Changed

- Updated ClaudeLint to 0.18.0. It removes the skill names `validate-cc-md`, `format-cc` and
  `optimize-cc-md`, which 0.17.0 kept for one release. Use `validate-instructions`, `format-agent-files`
  and `optimize-instructions`.

## [3.8.0] - 2026-12-18

### Changed

- Updated Patrick Skills to 3.8.2 for Claude Code and Codex. It adds `compare-ui-pixels`, which compares
  UI screenshots pixel by pixel, and `hunt-bug-classes`, which hunts a codebase for one kind of bug and
  runs a repository's own scripts only when the repository is trusted or the session is sandboxed. Every
  skill description now opens with when to use the skill and when not to, and installs no longer include
  eval inputs or reference outputs.

## [3.7.0] - 2026-12-18

### Added

- ClaudeLint is available in the Codex marketplace: `codex plugin add claudelint@patrick-plugins`.

### Changed

- Updated ClaudeLint to 0.17.0 for Claude Code and Codex. Since 0.12.0 it checks Codex projects when
  `targets` includes `codex`: AGENTS.md files and Codex's instruction size limit, Codex hooks files and
  inline hooks, MCP servers in `.codex/config.toml`, Codex and portable plugin manifests, and
  `agents/openai.yaml`. It also checks scripts in a skill's `scripts/` folder, and its cache notices
  added and referenced files. The skills `validate-cc-md`, `format-cc` and `optimize-cc-md` are renamed
  `validate-instructions`, `format-agent-files` and `optimize-instructions`. The old names keep working
  until a later release.

## [3.6.1] - 2026-12-07

### Changed

- Updated ClaudeLint to 0.12.0. Since 0.9.0 it follows the current Claude Code schemas and
  warns about removed settings keys, validates and formats AGENTS.md files, validates Claude
  Approvals policy and classifier files, checks plugin `engines` ranges, flags prompt and agent
  hooks on `PreSkillShellCommand`, and fixes `claudelint init`.

### Fixed

- Updated the development Claude Code CLI that validates the catalog and runs install tests to
  2.1.332, which fixes a race in the Edit tool that allowed writes outside the workspace
  ([GHSA-5xjx-9qx6-jcrv](https://github.com/advisories/GHSA-5xjx-9qx6-jcrv)).

## [3.6.0] - 2026-11-01

### Changed

- Updated Patrick Skills to 3.5.0 for Claude Code and Codex. It adds `run-remote-dev-server` for private
  remote development previews, ships four labeled pilots (`capture-feature`, `review-deployment-constraints`,
  `animate-watercolor`, and `repair-photographic-assets`), and adds isolated Codex evals and reviewed
  skills.sh trust exceptions.

## [3.5.0] - 2026-09-16

### Changed

- Updated Patrick Skills to 3.3.0 for Claude Code and Codex.
- Added `tune-mobile-client-performance` for causal SwiftUI, Swift, React
  Native, and Expo performance diagnosis, and `integrate-app-intents` for
  Apple App Intents system integrations.
- `feature-delivery` now confirms that requested Superpowers or agent-team
  capabilities are available before it selects those execution modes.
- Added trust boundaries to `feature-spike`, `bootstrap-repository`, and
  `review-mintlify-docs`.

## [3.4.2] - 2026-09-13

### Changed

- Updated ClaudeLint to 0.9.0 for local-settings permission validation and
  current runtime dependencies. ClaudeLint now requires Node.js 22.13.0 or later.

### Fixed

- Patched the development Markdown linter's TOML parser to address malformed-input
  denial of service ([GHSA-7w5x-hrqm-74c2](https://github.com/advisories/GHSA-7w5x-hrqm-74c2)).

## [3.4.1] - 2026-09-13

### Changed

- Updated ClaudeLint to 0.8.2 for settings hook validation, corrected plugin
  update guidance, and current Claude Code schema coverage.

## [3.4.0] - 2026-07-31

### Changed

- Updated Patrick Skills to 3.0.0 for Claude Code and Codex.
- Added `bootstrap-repository` for proportional Swift, Expo/React Native,
  Python, and web repository setup.
- Removed `production-hardening` after its repository-backed evaluation found
  no reliable lift over explicit hardening requests and project instructions.

## [3.3.0] - 2026-07-31

### Changed

- Updated Patrick Skills to 2.4.0 for Claude Code and Codex.
- Added UI video analysis, component-level design-system alignment, and
  repository-wide design-system health auditing.
- Extended code-native UI ideation with deliberate faithful, stretching, and
  divergent relationships to an existing design system.
- Removed the obsolete Mintlify migration-guide link from the marketplace
  README.

## [3.2.0] - 2026-07-30

### Changed

- Updated Patrick Skills to 2.3.0 for Claude Code and Codex.
- Added the `feature-spike` skill for bounded product-value and technical-feasibility decisions before production investment.
- Updated Patrick Skills and migration-guide links to their exact 2.3.0 release paths.

## [3.1.0] - 2026-07-30

### Changed

- Updated Patrick Skills to 2.2.0 for Claude Code and Codex.
- Expanded `feature-delivery` with evidence-first specification, cross-repository coordination, explicit execution modes, and staged rollout guidance.
- Updated Patrick Skills and migration-guide links to their exact 2.2.0 release paths.

## [3.0.0] - 2026-07-30

### Changed

- Updated Patrick Skills to 2.1.0 for Claude Code and Codex, adding the four hardened Mintlify documentation skills to the combined collection.
- Removed the standalone `mintlify-docs` entry from both marketplaces now that its skills are distributed by `patrick-skills`.
- Removed the unused Mintlify cross-marketplace dependency allowlist entry.
- Updated the marketplace installation smoke test to exercise only the packages that remain cataloged.
- Added a release runbook that prevents unpublished source pins and requires both runtime installation checks.

### Migration

- Install `patrick-skills@patrick-plugins`, then remove `mintlify-docs@patrick-plugins`.
- Use `scaffold-mintlify-site`, `review-mintlify-docs`, `generate-mintlify-reference`, and `write-mintlify-changelog`; the old `review-docs`, `document-reference`, and `changelog-writer` names remain only in historical releases.

## [2.0.0] - 2026-07-30

### Changed

- Renamed the repository from `patrick-tools` to `plugins` and the marketplace identifier from `patrick-tools` to `patrick-plugins`.
- Renamed the `patrick-workflows` plugin to `patrick-skills` and pinned it to the canonical `pdugan20/skills` v2.0.0 release.
- Updated Mintlify Docs to 0.3.3 so its install guidance and release helper use the renamed marketplace.
- Updated ClaudeLint to 0.7.1 so its guided installer and documentation use the renamed marketplace.
- Reorganized the README around the shortest Claude Code and Codex installation paths.
- Added migration guidance for both retired marketplace identifiers and the retired skill plugin name.

## [1.0.1] - 2026-07-30

### Changed

- Updated Patrick Workflows to 1.1.0 for Claude Code and Codex.
- Replaced ClaudeLint's repository-validation role with Claude Code's official strict plugin validator; ClaudeLint remains available as a marketplace product.
- Made marketplace release validation derive its version from package metadata instead of hardcoding a release number.
- Added standard release and Node.js badges, a client-oriented installation guide, and direct links to every cataloged skill source.
- Replaced generated commit summaries with curated GitHub Release notes extracted from this matching changelog section.

## [1.0.0] - 2026-07-30

### Changed

- Renamed the repository and marketplace from `pdugan20-plugins` to `patrick-tools`.
- Pinned every plugin source to a matching release tag.
- Updated ClaudeLint to 0.7.0.

### Added

- Added Patrick Workflows 1.0.0 for Claude Code and Codex.
- Added Mintlify Docs 0.3.2 with direct Skills CLI installation and hardened release checks.
- Added cross-runtime catalog validation, install smoke tests, spelling checks, workflow-security analysis, and scheduled link validation.

[unreleased]: https://github.com/pdugan20/plugins/compare/v3.6.1...HEAD
[3.6.1]: https://github.com/pdugan20/plugins/compare/v3.6.0...v3.6.1
[3.6.0]: https://github.com/pdugan20/plugins/compare/v3.5.0...v3.6.0
[3.5.0]: https://github.com/pdugan20/plugins/compare/v3.4.2...v3.5.0
[3.4.2]: https://github.com/pdugan20/plugins/compare/v3.4.1...v3.4.2
[3.4.1]: https://github.com/pdugan20/plugins/compare/v3.4.0...v3.4.1
[3.4.0]: https://github.com/pdugan20/plugins/compare/v3.3.0...v3.4.0
[3.3.0]: https://github.com/pdugan20/plugins/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/pdugan20/plugins/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/pdugan20/plugins/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/pdugan20/plugins/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/pdugan20/plugins/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/pdugan20/plugins/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/pdugan20/plugins/releases/tag/v1.0.0
