# Changelog

All notable changes to this package are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-12-27

### Fixed

- Preserve scale, units, shared tables and model scope when extracting technical specifications from a source document.
- Reuse the platform confirmation for catalog writes and keep preview warnings informational.

## [1.1.0] - 2026-12-23

### Added

- Reading of manuals by `model` and `parameter`, with match type, several documents per model and archived replacements.
- Bundled diagnostic rule testing guide in `references/rule-testing.md`.
- Routing of recorded results to Quality Analysis and of laboratory capability questions to CMC queries.

### Changed

- General requirements can be created and maintained; only internally managed requirements are read-only.
- Manual updates start from the complete record and preserve the details and models of the rest of the document.
- Internal requirement changes point to `/dashboard/feedback` on the configured Iris origin.

### Removed

- Tolerance comparison heuristic calculated outside Iris.

## [1.0.0] - 2026-08-15

### Added

- Portable Agent Plugins v1 manifest and remote Iris MCP declaration.
- Native client metadata and private marketplace catalogs.
- Canonical `calibration-operator` skill with MCP dependency metadata.
- Package consistency, path containment, and credential scanning checks.
