# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.5] - 2026-08-08

### Added

- Added SHA-256 checksum assets to GitHub releases
- Added a workflow screenshot to the README showing the launcher in VS Code

### Changed

- Clarified the README around installation, trust boundaries and the distinction from the official Kimi extension

### Security

- Updated transitive `js-yaml` and `undici` development dependencies to patched versions

## [0.1.4] - 2026-08-02

### Changed

- Documented the VS Code Marketplace and Open VSX installation paths, the `mikesoft.vscode-kimi-code-cli-launcher` extension id and the manual registry-publishing step
- Added verified VS Code Marketplace and Open VSX version badges to the README

## [0.1.3] - 2026-08-01

### Security

- Updated vulnerable transitive development dependencies and added a lockfile audit gate

### Changed

- Aligned VS Code type definitions and integration coverage with the minimum supported editor version
- Expanded CI coverage to Windows, Linux, macOS and the minimum supported VS Code release

## [0.1.2] - 2026-07-25

### Security

- The launch command is now read from user-level settings only. `configuration.get('cliCommand')` also resolves workspace and workspace-folder values, so a cloned repository shipping a `.vscode/settings.json` could choose the command sent to the terminal on the first toolbar click. The extension now inspects the setting and reads `globalValue`/`defaultValue`, matching the hardening the sibling launchers have carried since their first release.

## [0.1.1] - 2026-07-16

### Changed

- Updated the Marketplace icon with transparent outer corners while preserving the rounded background and luminous blue avatar
- Kept the adaptive light and dark toolbar icons unchanged

## [0.1.0] - 2026-07-16

### Added

- Editor toolbar command for opening Kimi Code CLI in a fresh side terminal
- Workspace-aware terminal directory selection
- Configurable launch command and terminal name
- Workspace Trust protection
- Luminous blue avatar artwork for toolbar and Marketplace surfaces
- Unit, metadata, integration, packaging and cross-platform CI validation

[Unreleased]: https://github.com/TheStreamCode/vscode-kimi-code-cli-launcher/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/TheStreamCode/vscode-kimi-code-cli-launcher/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/TheStreamCode/vscode-kimi-code-cli-launcher/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/TheStreamCode/vscode-kimi-code-cli-launcher/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/TheStreamCode/vscode-kimi-code-cli-launcher/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/TheStreamCode/vscode-kimi-code-cli-launcher/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/TheStreamCode/vscode-kimi-code-cli-launcher/releases/tag/v0.1.0
