# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] - 2026-12-18

### Breaking changes

- `exists()` now checks whether a value is defined using a nullish check (`value !== null && value !== undefined`) instead of a truthiness check. Falsy but defined values (`0`, `''`, `false`, `NaN`) now count as existing. The previous truthiness behavior was at odds with the documented purpose of the method.
- `is()` now accepts `unknown` for both arguments instead of `string | number` (widened, source-compatible).

### Fixed

- `contains()` no longer allocates a filtered intermediate array; it short-circuits with `Array.prototype.some()`.
- `exists()` no longer requires type-unsafe `@ts-ignore` workarounds from TypeScript consumers passing non-string values.
- Removed the broken `npm start` script, which referenced `ts-node` that was never installed.
- Husky pre-commit hook modernised for Husky 9 (removed deprecated `husky.sh` sourcing lines) and now runs lint + tests instead of a full build.

### Security

- `npm audit` is now clean for the dependency tree, by upgrading all development dependencies (ESLint 8 → 10 with flat config, Vitest 1 → 5, TypeScript 5.9, tsup 9, @types/node 26, typedoc 0.28, and others).
- Release workflow publishes to npm with `--provenance` and `id-token: write`, and no longer runs a mutating `npm audit fix` in CI.
- CodeQL workflow now uses the pinned `v4` release of `codeql-action` instead of `@main`.
- Removed the `git config` user setup steps from the release workflow (nothing was being committed).
- Removed Code Climate and Codecov integrations (`.codeclimate.yml`, release-workflow upload steps, README badges).

### Changed

- GitHub Actions updated to latest: `actions/checkout` v7, `actions/setup-node` v7, `github/codeql-action` v4; CI and release run on Node.js 26.
- Added a `lint` script (`eslint .`) with a flat-config ESLint setup, wired into the pre-commit hook and the `main` workflow.
- Package is now marked `sideEffects: false` for better tree-shaking.
