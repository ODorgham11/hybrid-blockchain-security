# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and follows semantic versioning intent.

## [Unreleased]

### Added
- CI workflow for contracts, frontend, and backend checks.
- Security audit workflow for npm dependencies.
- A-to-Z scope, baseline health-check, security hardening, and release checklist docs.
- ClaimsProcessor backend authority rotation (`updateBackendSystem`).
- ClaimsProcessor invariant checks for claim and fraud inputs.

### Changed
- Backend API request validation bounds and standardized error handling.
- Backend notarizer audit-log path resolution for CWD-safe behavior.
- SQLite connection safety configuration in backend DB layer.
- Frontend Vite chunk strategy for better bundle segmentation.
- Backend Python dependency pins to resolve installability issues.
- Tests updated for ClaimsProcessor constructor and new security behavior.
