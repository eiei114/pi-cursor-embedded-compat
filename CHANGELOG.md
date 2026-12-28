# Changelog

## [0.2.10] - 2026-12-29

### Changed

- Dependabot: chore(deps-dev): bump the npm-dependencies group across 1 directory with 2 updates (#24).

## [0.2.9] - 2026-12-09

### Fixed

- Report the observed SHA-256 in failure diagnostics: `formatDiagnostic` now includes `observedSha256` on failure records that read target content (`signature_mismatch`, `verify_failed`, `write_failed`), so a maintainer sees the exact hash to register for new content. Resolution failures (`resolution_failed`, `unsupported_graph`) have no target content and keep omitting the field. The record stays a bounded single line with no source contents.

## [0.2.8] - 2026-12-09

### Changed

- Verify Pi SDK 1.8.0 compatibility (development and smoke pins, Windows `pi-sdk-behavior-v2` evidence) and keep the public Pi coding-agent peer range unchanged.

## [0.2.7] - 2026-12-05

### Fixed

- Document only the compatibility outcomes the shim can emit: drop the unreachable `not_applicable` action from `PATCH_ACTIONS`/`PatchAction` and align `README.md` and `docs/usage.md` on `patched`, `already_patched` and `upstream_fixed`, plus what to read when the target file was left untouched.

## [0.2.6] - 2026-11-07

### Changed

- Verify Pi SDK 1.5.0 compatibility and keep the public Pi coding-agent peer range unchanged.

## [0.2.5] - 2026-11-07

### Fixed

- Read the Pi SDK smoke-test versions from the exact development dependency pins so Dependabot updates do not fail against an obsolete hard-coded version.

## [0.2.4] - 2026-10-16

### Changed

- Pin Pi SDK development and smoke verification to 1.2.0; keep the public peer range unchanged.

## [0.2.3] - 2026-10-13

### Fixed

- Keep routine Pi SDK smoke runs from overwriting the committed platform-specific verification report.
- Report unsupported signatures without aborting Pi extension loading; verify the handled error path against the actual host.

## [0.2.2] - 2026-09-30

### Changed

- Update `@earendil-works/pi-*` dependencies to `0.99.1`.


## 0.2.1

- Routine patch refresh after a seven-day update interval; no behavior changes.

## 0.2.0

- Register the `pi-cursor-sdk 0.3.6` / `@cursor/sdk 1.0.31` dependency graph used by `pi-agent-bundles` v0.10.0, so Cursor lanes stop failing closed with `unsupported_graph`.
- Share one verified `@connectrpc/connect` 1.7.0 transform across registered graphs.
- Add registry integrity tests for unique graphs, hashes, and shared transforms.

## 0.1.0

- Initial guarded embedded Cursor compatibility shim for the DOT-1586 live dependency graph.
