# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Report CDS Anubis challenge pages as an explicit upstream availability error.
- Correct the authentication documentation: CDS has no verified API audience or
  client-credentials integration for the legacy search endpoint.

## [0.1.2] - 2026-05-10

### Added
- Update `uv.lock` with the latest version of dependencies
- update dependencies
## [0.1.1] - 2026-03-31

### Added
- Official CERN SSO (Keycloak) support for authentication using Client Credentials grant.

### Removed
- Removed legacy session cookie workaround and related code.
- Removed legacy `CDS_SESSION_COOKIE` environment variable parsing.

## [0.1.0] - Initial Release

### Added
- Initial build of `cds-mcp`.
