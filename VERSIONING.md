# Versioning

These rules apply to every Computer MCP repository, and version rules live
only in VERSIONING. A repository whose rules differ, such as one with a written
exception, keeps a root `VERSIONING.md` that adopts these rules and states only
its differences. Each repository's release reference,
`Documentation/Reference/Release.md`, owns its version sources, release
procedure and checks, and links these rules instead of restating them.

## Versions

Versions follow [Semantic Versioning 2.0.0](https://semver.org/):

- While a component is `0.x`, fixes increment the patch number; new
  capabilities and incompatible changes increment the minor number.
- Prereleases use `-alpha.N`, `-beta.N` and `-rc.N`.
- `1.0.0` marks a stable public interface; from then on, incompatible changes
  increment the major number, compatible new capabilities increment the minor
  number, and fixes increment the patch number.
- Documentation, CI and cleanup changes alone do not require a release.

## Tags and release records

- New tags are signed annotated `vX.Y.Z` tags. Published tags and release
  assets are immutable. Publish a new version to ship a fix.
- The GitHub Release is the formal record. Each releasing repository keeps a
  `CHANGELOG.md` with an `## Unreleased` section and
  `## X.Y.Z — YYYY-MM-DD` sections.
- Per-version process files are not committed. Release notes and reports are
  rendered from the changelog and version-independent templates.

## Swift dependencies

`Package.swift` owns requirements; `Package.resolved` records selected versions
and revisions. Repositories that build executable artifacts commit
`Package.resolved`, and CI checks for lockfile drift.

| Dependency kind | Requirement |
| --- | --- |
| Organization fork or dependency below `1.0.0` | `exact:` |
| Dependency at `1.0.0` or later at a process, transport or security boundary, including swift-subprocess, swift-crypto and swift-nio | `.upToNextMinor(from:)` |
| Other dependency at `1.0.0` or later | `from:` (up to the next major version) |

The organization-fork rule takes precedence over the boundary rule. Shared
dependencies use these baseline versions:

| Dependency | Baseline | Requirement |
| --- | --- | --- |
| swift-subprocess | `1.0.2` | `.upToNextMinor(from: "1.0.2")` |
| Other dependencies | Each repository's currently resolved version is its lower bound | Requirement kind above |
