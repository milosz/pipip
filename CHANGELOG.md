# Changelog

All notable changes to this project are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-06

### Added

- Release notes on target detail pages, rendered from Markdown with a safe
  subset of HTML and shown alongside version metadata.
- `GET /api/apps/{name}/notes?version=<version>` endpoint for reading the stored
  release notes of a specific version.
- Full-width row for the Markdown snippet in the badge catalog.

### Changed

- Renamed the project from Argus to pi-pip!.
- Increased the stored release notes limit from 10,000 to 128000 characters.
- Removed status labels from the badge catalog.
- Simplified the README.

### Security

- Release notes are sanitized with `nh3` before rendering, removing scripts,
  event handlers, and unsafe URL schemes.
