# Changelog

See [published release notes and compatibility](docs/releases.md), including backfilled historical release notes. Documentation refreshed on 2026-11-07; package versions and release archives are unchanged.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.1.post2] - 2026-12-03

- Include the README, changelog, guides, release notes, and examples in the
  installed wheel. Run `python -m pip show --files b3-prosaic` to locate them.
- Include the complete test sources and fixtures in the source distribution.

## [0.5.1.post1] - 2026-11-13

- Fix the PyPI package description and add a direct Changelog link to these
  release notes. This post-release updates packaging metadata only.
- See the [0.5.1 release notes](https://github.com/B3Cognition/prosaic/releases/tag/v0.5.1)
  for the catalogue ontology changes in the original release.

## [0.5.1] - 2026-11-13

- Support opt-in v1 catalogue ontology attachments through
  `prosaic.ontology.load_ontology` and `validate_ontology`.
- Bound trusted JSON file reads and return detached, validated metadata.
  Existing CLI, canonical output and ownership formats retain their behavior.
- See the [0.5.1 release guide](https://github.com/B3Cognition/prosaic/blob/main/docs/release-0.5.1.md).

## [0.5.0] - 2026-11-05

- Default fresh projects to `outputContracts: native-v1`: isolated Claude skill bundles,
  `.claude/rules/` routing, and deterministic managed-block AGENTS.md output.
  Retain legacy behavior for existing configuration and ownership records;
  keep `outputContracts: legacy` as an explicit selection. Preserve baseline
  registry descriptors, legacy flat layouts, file-manifest format and frozen
  reference fixtures. Native apply/revert preflight collisions and ownership,
  preserve local edits and hash-check legacy cleanup after replacements succeed.
- Add read-only `prosaic check [--json]` and `check_project` for CI output drift,
  including committed output without local provenance. Existing validate and
  apply-dry-run exit behavior is unchanged. See docs/native-output-contracts.md.

- Abort apply and package deployment before output reconciliation when source
  enumeration or reads fail; a missing canonical source cannot remove managed outputs.
- Replace generated files atomically, preserve file permissions, and retain
  correctly sequenced backups through symlink project aliases.
- Add read-only project validation and safe versioned CI diagnostics, with
  CommonMark bundle links, explicit source failures and configured loss severity.
- Serialize project provenance mutations with persistent OS-backed locks and
  reserve their coordination inode throughout filesystem operations.
- Prepare `b3-prosaic` 0.4.1 for the public package-index channel, preserving
  Python imports, CLI commands and historical artifact identities.
- Add inert `<!-- enforce: ... -->` and `<!-- prose-only: ... -->` rule tags:
  inspect reports `rules`/`ruleIssues` only for tagged bodies, validation adds
  six `enforce-*` errors, apply strips tags from bodies and bundle resources
  for every target, and core never registers, looks up or executes a guard.
  Export `strip_tags` and `parse_rules` so hosts reuse the canonical functions.
  Existing HTML comments that begin `<!-- enforce` or `<!-- prose-only` are now
  read as tags: they are stripped from output and validated. See docs/rules.md.

## [0.3.2] - 2026-10-10

- Export pure validate_artifact_definition for explicit canonical kinds and
  frontmatter, preserving existing validation/discovery contracts and extensions.

## [0.3.0] - 2026-10-01

### Changed

- Replaced the TypeScript implementation with Python 3.11+, retaining the
  `prosaic` distribution, repository, import module, and CLI names.
- Installation now uses pip, pipx, or uv; npm distribution and the JavaScript
  library API are retired. Python APIs use snake_case; serialized contract keys,
  Markdown/configuration formats, ownership manifests, and CLI commands remain.
- Python CI, wheel/source distributions, frozen TypeScript differential checks,
  original CLI suites, and installed-wheel checks replace the Node build.
- Preserved the 0.2.0 read-only `tools` catalogue and its safety limits.
- Reject dangling symlink escapes and bound cyclic package-directory traversal.

### Migration evidence and limits

- Fresh local checks: 432 Python tests, 55 original CLI tests across 13 suites,
  265 Runtime tests, 107 Harness tests, and ten installed-wheel smoke checks.
- Runtime/Harness offline and live workflow trials exercised Python Prosaic.
- Echelon with Codex authored, reviewed, repaired, and validated the reverse-text
  CLI spec, stopping at the expected semi-mode human approval checkpoint.
- Full Echelon design/planning/publication and Claude remain untested. Local
  forced-read tool-choice limitations occur with both TS and Python inspectors.
- Previous TypeScript sources and releases remain recoverable in Git history
  and the v0.2.0 tag; production consumer pins/installers are not changed here.

## [0.2.0] - 2026-10-01

### Added

- Read-only neutral CLI-tool catalogue: `prosaic tools`, `discoverTools` and
  `ToolManifest`; bounded YAML manifests, closed string-argument schemas,
  deterministic discovery and fail-closed duplicate/symlink checks. Discovery
  never installs, probes, executes or grants tool access.

### Changed

- Apache-2.0 licensing, with third-party attribution retained.
- CI uses the installed default Jest reporter rather than an unavailable reporter.
- Refreshed the tracked verification receipts with the full release test suite.

The earlier entries below describe features already included in v0.1.0; they
were previously left in the Unreleased section.

### Added

- `prosaic import` CLI command for reverse-engineering existing tool-specific prose files into neutral source.
- Auto-detection of tool format from directory conventions (e.g., `.claude/`, `.cursor/`) with fallback to explicit `--format` flag.
- Round-trip verification: after import, re-deploys neutralized artifacts to the originating tool and compares byte-for-byte against the original, reporting fidelity per file.
- Portability warnings for absolute paths, project-relative paths, unknown frontmatter keys, and tool-only data with concrete remediation suggestions.
- Per-target `overrides:` section for non-invertible or unknown keys, ensuring zero silent data loss.
- Support for multi-file skill and subagent bundles with resource re-association and internal reference rewriting.
- Companion metadata file consumption and per-target fidelity level reporting (fully-invertible, invertible-with-overrides, normalized-equivalent).
- Genuine-foreign round-trip conformance oracle (SC-003): round-trips against hand-authored/captured foreign files committed under `conformance-fixtures/import-foreign/` — one static artifact per import-stable target — so re-deploying the neutralized artifact must reproduce the committed original byte-for-byte. Decoupled from the live serializer, this oracle catches serializer drift the self-referential conformance oracle cannot.
- Testing commands documented: `npm run test:benchmark`, `npm run test:cross-env`, `npm run test:deterministic` for NFR verification.
- Measured-runtime import-safety evidence under `tests/safety/import/`: the real end-to-end `importRun` is exercised against a genuinely-foreign corpus (`conformance-fixtures/import-foreign/`, never produced by the tool's own forward pipeline) with syscall-level filesystem instrumentation (`fs-instrument.ts`) rather than hand-maintained counters. Covers source-level idempotency (NFR-002, SC-006), no-silent-drop across the full registry (NFR-005, SC-002), single-command auto-detect import per target (SC-001), the neutralize→gate→round-trip conformance gate (NFR-008), and preview/dry-run zero-mutation guarantees (FR-069).
- All 48 delivery tasks complete (100%); all 114 canonical requirements fulfilled or deferred-safe per spec-guard audit.
- `prosaic resolve <artifactId> --target <targetId>` CLI subcommand: resolves an artifact-target pair's execution settings (model, reasoning effort, tools, execution type) as structured JSON on stdout, without writing any file or invoking a network call or LLM. Exits 1 with an `error: <message>` line on an unregistered target or an unresolvable artifact.
- Library API export `resolveExecutionData(opts: ResolveOptions): ResolveExecutionResult` and the lower-level pure function `resolveExecution(artifact, descriptor): ResolvedExecutionData`, both newly exported from the package root, for external orchestrators (e.g. Echelon) that need resolved execution settings without parsing generated provider files. `resolveExecutionData` never throws; callers branch on `result.ok` and, on failure, `result.errorKind` (`'unregistered-target' | 'artifact-not-found' | 'internal'`).
- New exported types: `ResolvedExecutionData`, `ResolveExecutionResult`, `ResolveOptions`, and the `ArtifactNotFoundError` error class.
- Resolution reuses the same neutral-to-concrete translation logic already used for file presentation (`translateNeutral`/`applyOverrides`/`resolveDeploymentType`), so resolved values never diverge from what `apply` would generate for the same artifact-target pair; an untranslatable neutral property is reported with `status: "unresolved"` rather than omitted.
- Library API export `runtimeCapabilityFor(desc: TargetDescriptor): RuntimeCapabilityDeclaration`, newly exported from the package root, plus `Registry.runtimeCapability(id: string)`, for querying a target's declared runtime-invocation acceptance (model, reasoning effort, tools, execution type) ahead of calling `resolveExecutionData`/`resolveExecution`. Each of the 4 fields reports `'accepts' | 'rejects' | 'unknown'`; an absent declaration, or an absent individual field, always reports `'unknown'` rather than assuming `'accepts'`. `Registry.runtimeCapability` throws `UnknownTargetError` for an unregistered target id, matching `.get()`/`.supports()`. New exported types: `RuntimeCapabilityDeclaration`, `RuntimeCapabilityFlag`, and the `RUNTIME_CAPABILITY_FLAGS` const. No built-in target currently declares a `runtimeCapability` value, so every built-in target reports all-`'unknown'` today; declaring per-target values is a separate follow-up.
- `examples/` directory with five self-contained, runnable example projects — `01-basic-write-preview-revert`, `02-multi-artifact-type`, `03-import`, `04-resolve`, and `05-multi-repository` — each pairing a narrative `README.md` with a project runnable using only files inside its own directory and no network access. Discoverable from a new `## Examples` section in the root `README.md` and indexed in `examples/README.md`.
- Example Verification Check (`tests/examples/examples.test.ts`, auto-discovered by the existing Jest `testMatch`): runs every example's declared CLI steps and byte-diffs live output against a committed Expected-Output Record, reporting a coverage gap (never a silent pass) for any example missing its `example.manifest.json`, and naming exactly one divergence-failure per byte-mismatched step.
- `prosaic inspect <artifactId>` CLI subcommand and library API export `inspectArtifact(opts: InspectOptions): InspectionResult`, both newly exported from the package root: a supported, machine-readable "inspect" capability that returns one discovered artifact's full neutral data (identifier, type, frontmatter, body, bundle root, bundled resources) as structured JSON, without writing any file or invoking a network call. Follows the same never-throws, discover-then-find, JSON-on-stdout pattern as `resolve`; an optional `--json` CLI flag is accepted for compatibility but never changes output, since output is unconditionally machine-readable. `resources`/`bundleRoot` are always present (`[]`/`null` for a standalone artifact), never omitted. Identifier lookup is exact case-sensitive comparison; a nonexistent identifier and a discovery-validation-dropped identifier both report the same `errorKind: 'artifact-not-found'` result in this release — distinguishing the two causes is deferred to a future revision. New exported types: `InspectedArtifact`, `InspectedResource`, `InspectionResult`, `InspectOptions`. No `--target` option exists on this command; inspect returns target-neutral, pre-translation data only.
- `model_tier` optional frontmatter field (rule, skill, subagent, command): a permissive-string field for declaring a coarse capability tier (e.g. `fast`, `balanced`, `strong`, `ultra`, or any other string) without naming a concrete model. Validated at Discovery identically to `effort`; visible verbatim via `inspect`; passed through unchanged into every target's rendered output with no Prosaic-defined tier-to-model mapping — deliberately excluded from the Neutral Behavior Vocabulary (`NEUTRAL_KEYS`), so it is never translated or stripped. See [Target On-Disk Contracts](docs/target-contracts.md) for the full neutral-adjacent frontmatter vocabulary.
- `prosaic package deploy <packageId> [--dry-run]` CLI subcommand: a generic, application-agnostic package deployment mechanism, distinct from and coexisting unmodified alongside `apply`/`render`/`inspect`/`import`/`revert`. An application maintainer declares one or more named packages (`id`, `sourceRoot`, `destinationRoot`) under a new optional `packages:` config array; `packages` is fully optional and a project declaring none behaves identically to a project without this feature. Deployment copies a declared package's Neutral Artifact Tree (`commands/`, `subagents/`) byte-identical with no render-pipeline translation, and its Package Runtime Tree (every other top-level entry, any file type) verbatim, never parsed or classified as a Prosaic artifact. Provenance-tracked via the existing manifest (package-specific identifier), idempotent, dry-run previewable, reconciles obsolete files on redeploy without ever touching an unmanaged Foreign Path, and backs up content-changing overwrites (up to 3 prior versions, matching render-target retention). Every filesystem mutation is containment-checked and destination-isolated from sibling packages and existing render targets. See [Package Deployment](docs/packages.md).
- `prosaic package revert <packageId> [--dry-run]` CLI subcommand (Should-Have): mirrors the provenance-guarded revert behavior already provided for render-target output, removing exactly the files recorded as belonging to the declared package while never touching a Foreign Path; `--dry-run` previews the removal, writing 0 files.
- Library API export `deployPackage(opts: PackageDeployOptions): PackageDeployReport` and `revertPackage(opts: PackageRevertOptions): PackageRevertReport`, both from `src/package/run.ts`, plus the `PackageDeclaration`, `PackageDeployOptions`, `PackageDeployReport`, `PackageRevertOptions`, `PackageRevertReport`, `PackageValidationError`, and `UnknownPackageError` types/classes, for programmatic package deployment and revert.
- Global `--color` / `--no-color` CLI flag to force terminal color on or off (auto-detected by default), accepted by `apply`, `import`, and `revert`.
- Standard `NO_COLOR` and `FORCE_COLOR` environment support, including `FORCE_COLOR=0` (disable) and `NO_COLOR`-wins-over-`FORCE_COLOR` precedence.
- Per-stream TTY-gated ANSI color styling of previews, run summaries, warnings, and errors (stdout and stderr resolved independently) via a plain-by-default, zero-runtime-dependency ANSI helper.
- Per-state color coding (created / overwrite / error / unchanged) plus an underlined path style, each paired with a non-color text/glyph signal for accessibility.
- ASCII glyph fallback (`[ok]`, `[drop]`, `->`) so non-interactive and legacy/non-UTF terminals stay ASCII-only.
- Aligned run-summary counts and a grouped portability report with one remediation line per warning, deterministic at any terminal width.

### Changed

- README "Existing Repositories" adoption guide now points at the shipped `prosaic import` command for reverse-importing native tool directories, replacing the earlier "no import command yet" / "reverse import is not in the current CLI" notes that predated the import feature.
- Warning lines now use the structured format `warning[<kind>] <artifact> → <target>: <message>` (the arrow is `->` in plain mode); error lines consistently begin with `error: `.

### Performance

- Measured: 100 artifacts × 30 targets distributed in ~816 ms (threshold: 30 000 ms); byte-identical output verified across 510 files on darwin/Node 26.
- Cross-environment reproducibility confirmed: deterministic render verified across Linux and macOS (NFR-007, NFR-009).
- Measured-runtime coverage evidence for resolve (NFR-002, NFR-004): 51 runtime-capable targets compared field-by-field against the FR-003 presentation translation outcome across 153 field comparisons with 0 divergent values, and all 51 targets carry at least 1 passing fixture test — both captured to `test-results/resolve-presentation-parity-nfr002.json` and `test-results/resolve-conformance-nfr004.json`.
- Measured-runtime crash-resilience evidence for resolve (NFR-001): `resolveExecutionData()` driven over a 39-case multi-axis malformed-input corpus (malformed frontmatter YAML, malformed `prosaic.config.yaml`, binary/NUL/huge/deeply-nested content, adversarial target/artifact ids, non-`Error` registry faults) with 0 uncaught crashes — every attempt yields either a valid resolution or a structured `errorKind` — captured to `test-results/resolve-malformed-input-nfr001.json`.
- Measured-runtime crash-resilience evidence for inspect (NFR-001): `inspectArtifact()` driven over a 40-case multi-axis malformed-input corpus (malformed frontmatter YAML, malformed `prosaic.config.yaml`, binary/NUL/huge/deeply-nested content, adversarial artifact ids, an unreadable-config fault) with 0 uncaught crashes — every attempt yields either a valid inspection or a structured `errorKind` — captured to `test-results/inspect-malformed-input-nfr001.json`.
- Benchmark artifacts committed to `test-results/` for auditable CI history across iterations.
- Full `test-results/` suite re-verified with no regressions; all NFR/SC evidence artifacts refreshed with new `recordedAt` timestamps and unchanged pass outcomes.
- Verified styled-run wall-clock stays within 5% of the plain baseline (NFR-006).

## [0.1.0] - 2026-07-09

### Added

- `prosaic apply` CLI command with `--dry-run`, `--targets`, and `--types` flags for distributing MD-prose artifacts to AI coding tool targets.
- `prosaic revert` CLI command for removing only Prosaic-managed files using the recorded path manifest.
- `prosaic.config.yaml` configuration schema: `source`, `targets`, `artifactTypes`, `lossyPolicy`, `backupRetention`.
- Support for four artifact types: `rule`, `skill`, `subagent`, `command` — classified by source directory or explicit `type:` frontmatter.
- First-class skill and subagent bundle distribution with internal reference rewriting to prevent broken links.
- Neutral behavior vocabulary (`execution`, `visibility`, `tools`, `color`, …) translated into per-target concrete frontmatter, with a per-target `overrides:` escape hatch.
- 40+ AI coding tool targets with per-target path, name, frontmatter, argument, and whole-file format rewriting.
- Idempotent apply: byte-identical output on re-apply with zero changed files.
- Non-destructive backup strategy: backups before every overwrite; missing or corrupt manifest aborts all deletion.
- Project-root containment: all writes and deletes confined to the project root; symlink escapes are refused.
- Lossy transformation detection: every skipped or lossy transformation emits a named warning.
- Managed-paths manifest tracking all Prosaic-written files for safe selective revert.
- Extension workflow: adding a target requires only a data edit plus a conformance fixture (see `docs/add-a-target.md`).

### Security

- Symlink escape prevention: path resolution refuses any write or delete outside the project root.
