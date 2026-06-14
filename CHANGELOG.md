# Changelog

All notable changes to this skill are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
The released version is mirrored in the `metadata.version` field of
[`skills/feat-or-shared/SKILL.md`](skills/feat-or-shared/SKILL.md).

## [Unreleased]

## [0.1.0] — 2026-06-14

Initial release.

### Added

- `feat-or-shared` skill: decide where a file or piece of logic belongs in any
  app organized for testing — an entrypoint, a feature, or a shared layer (pure
  logic / boundary adapter / framework glue) — and justify the verdict in terms
  of the test seam it protects. Stack-neutral (web, backend, mobile, CLI),
  agent-neutral, and advisory.
- **Socratic (interactive) mode** that walks the user through the gates one at a
  time before revealing the verdict, and an **autonomous mode** that emits a
  direct verdict with the tree it walked. Both work in the project's own folder
  names by mapping the structural roles to the repo's conventions.
- [`BLUEPRINT.md`](skills/feat-or-shared/BLUEPRINT.md) — the two seams (entrypoint
  and I/O), the five roles, the two laws (shared moves down not sideways;
  entrypoints are thin), the gate-by-gate decision tree, and the "is this a
  feature?" check.

[Unreleased]: https://github.com/dtun/feat-or-shared/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/dtun/feat-or-shared/releases/tag/v0.1.0
