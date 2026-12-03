# Prosaic

See the [GitHub releases](https://github.com/B3Cognition/prosaic/releases)
for version-specific notes and [SDK compatibility](https://github.com/B3Cognition/prosaic/blob/main/docs/releases.md).
Prosaic 0.5.1 introduced the v1 [catalogue ontology](https://github.com/B3Cognition/prosaic/blob/v0.5.1/docs/catalogue-ontology.md)
format for host-owned agent and tool metadata.

Author canonical Markdown-with-YAML prose once; distribute it to 40 AI coding
targets. Prosaic also inspects neutral artifacts for Prosaic Runtime and Harness.

Core's enforcement tags are inert metadata. Harness 0.9.12 now binds them to
trusted Guards in workflow steps using Runtime 0.9.16, with declared accepted
earlier outputs and finite budgets. See the [workflow contract](https://github.com/B3Cognition/prosaic-harness/blob/v0.9.12/docs/workflow-rules.md)
and [Lab blueprint](https://github.com/B3Cognition/prosaic-integration-lab/blob/v0.9.9/docs/workflow-enforcement.md).
Core 0.5.0 parsing, digests and published bytes are unchanged.

Runtime0.9.18 reports the reasoning-effort controls and format actually sent,
separately from artifact requests and profile defaults. Sent does not prove
provider compliance; native inner calls remain unobserved. The
[Lab0.9.11 sent-effort blueprint](https://github.com/B3Cognition/prosaic-integration-lab/blob/v0.9.11/docs/sent-reasoning-effort.md)
qualifies the complete Core0.5.0/Runtime0.9.18/Harness0.9.12 train. Core has no
new version or identity fields; earlier release bytes and profiles remain intact.

Runtime0.9.17 adds trusted accounting run/variant labels visible to recorder
`prepare(intent)` before dispatch, with no Core API or digest change.
[Lab0.9.10](https://github.com/B3Cognition/prosaic-integration-lab/releases/tag/v0.9.10)
provides a separate [accounting blueprint](https://github.com/B3Cognition/prosaic-integration-lab/blob/v0.9.10/docs/accounting-request-metadata.md)
on the complete Core0.5.0/Runtime0.9.17/Harness0.9.12 train. See
[compatibility and identity](docs/accounting-metadata-compatibility.md).

Fresh projects use native Claude skill bundles, `.claude/rules/` and a managed
`AGENTS.md`. Existing configuration and ownership records retain their previous
layout. `prosaic check` verifies generated output for CI. See the
[0.5.0 release notes](docs/release-0.5.0.md) and
[native output contracts](docs/native-output-contracts.md).

## Documentation and examples for your installed version

Wheels include the README, changelog, guides, and examples under `share/doc/b3-prosaic/`
in the installation prefix. Run `python -m pip show --files b3-prosaic` to locate
them from the package's installation record. Copy the `examples/` directory to a writable
location before editing configurations or running examples.

The source distribution for the same version also includes the test sources and their
fixtures. Use the version reported by `pip show` in place of `VERSION`.

```sh
python -m pip download --no-deps --no-binary=:all: 'b3-prosaic==VERSION'
```

See the [GitHub releases](https://github.com/B3Cognition/prosaic/releases) for tagged source and release notes.

## Install

Prosaic requires Python 3.11+. Its public distribution is `b3-prosaic`; the
repository, Python import module and CLI remain `prosaic`. There is no Node.js
runtime dependency.

```sh
uv tool install b3-prosaic
# Alternative:
pipx install b3-prosaic
```

The GitHub release provides the same qualified wheel and source archive as the
package index. Use a fresh virtual environment or reinstall a pipx/uv tool when
migrating from the old `prosaic` distribution: old and new distributions share
import files and must not coexist. PyPI's unrelated `prosaic` project is not this
SDK. Historical release names and bytes remain unchanged. npm installation and
the JavaScript library API are retired; remove its old CLI and check
`command -v prosaic` when switching a global installation.

## Quick start

Create `.prosaic/commands/greet.md`:

```markdown
---
description: Greet the user
---
Say hello to $ARGUMENTS.
```

Then preview and distribute it:

```sh
prosaic apply --targets claude-code --dry-run
prosaic apply --targets claude-code
prosaic inspect commands/greet.md
prosaic resolve commands/greet.md --target claude-code
prosaic check --targets claude-code
prosaic revert --targets claude-code --dry-run
```

Canonical source directories are `rules/`, `skills/`, `subagents/`, and
`commands/`. Skill/subagent bundles retain their companion resources and
internal references.

## Configuration and commands

Existing filenames and keys remain supported: `prosaic.config.yaml`,
`prosaic.config.yml`, `.prosaic.yaml`, `source`, `targets`, `artifactTypes`,
`lossyPolicy`, `backupRetention`, and `packages`. `outputContracts` selects native
or legacy output. Canonical Markdown, inspection JSON and the existing file
manifest format remain compatible. Shared-file ownership is recorded separately
in `.prosaic-blocks.json`.

```yaml
source: .prosaic
outputContracts: native-v1
targets: [claude-code, agents-md]
artifactTypes: [rule, skill, subagent, command]
lossyPolicy: warn
backupRetention: 3
```

Pin `outputContracts` in committed configuration so development and clean CI
checkouts agree. Existing selector-free configs and legacy manifests keep legacy
layouts; a project with neither defaults to native. To migrate, preview with
`prosaic apply --dry-run`, resolve any local-edit conflicts, then apply. Use
`outputContracts: legacy` to select the previous layouts explicitly.

Native output uses `.claude/skills/<name>/SKILL.md` with resources inside each
skill, `.claude/rules/<name>.md`, and one deterministic managed block in
`AGENTS.md`. Local content outside the block survives apply and revert. Edited
managed content is preserved and reported as a conflict. Claude agents and
commands retain their existing paths. Runtime providers, including
OpenAI-compatible execution, continue to inspect canonical source directly.

```sh
prosaic apply --dry-run
prosaic apply
prosaic revert --dry-run
prosaic revert
prosaic import ./foreign --format claude-code --dry-run
prosaic resolve commands/deploy.md --target claude-code
prosaic inspect subagents/reviewer.md --json
prosaic validate --json --strict --targets claude-code
prosaic check --json
prosaic tools --source .prosaic
prosaic package deploy my-package --dry-run
prosaic package revert my-package --dry-run
```

`inspect`, `resolve`, and `tools` emit JSON. Import warnings go to stderr;
apply warnings remain on stdout. Explicit `--color` / `--no-color`,
`NO_COLOR`, and `FORCE_COLOR` retain the CLI presentation contract.

`check` is read-only and exits nonzero for invalid source, missing or changed
expected output, recorded stale output, or conflicts. It can compare committed
output without local provenance; detecting extra stale files requires the
ownership manifests. Existing `validate` and `apply --dry-run` exit behavior is
unchanged. See [CI and migration details](docs/native-output-contracts.md).

See [read-only validation](docs/validation.md), [package deployment](docs/packages.md), [target contracts](docs/target-contracts.md),
[adding a target](docs/add-a-target.md), and [examples](examples/README.md).

## Reasoning effort and native execution

Canonical agent Markdown can carry `effort` and natural-language instructions.
Core inspects this metadata; Runtime maps effort to the selected provider/model's
native control. Running prose through Claude/Codex native profiles does not
require `prosaic apply` or copying it into vendor folders. File distribution is
a separate operation. See [the effort guide](docs/reasoning-effort.md) and the
[Integration Lab blueprints](https://github.com/B3Cognition/prosaic-integration-lab/blob/main/docs/reasoning-effort.md).

## Enforcement tags

A rule sentence can carry `<!-- enforce: NAME(key=value, stage=final, on_violation=retry) -->`
or `<!-- prose-only: REASON -->`. Core parses, validates and reports these as
`rules` in `inspect`, and strips them from every distributed target; it never
registers, looks up or runs a guard. A tag declares a check a host may enforce
and never widens what an agent may do. See [enforcement tags](docs/rules.md).

## Neutral CLI-tool catalogue

`prosaic tools` lists sorted YAML/YML manifests from `<source>/tools`;
`--directory <path>` selects an explicit directory. Discovery is bounded,
non-recursive and read-only. It never resolves executables, probes, installs,
executes, or grants access. Malformed/duplicate/oversized/symlinked manifests
fail closed. The Python API is `discover_tools(directory)`.

Execution belongs in Prosaic Runtime with operator-configured grants.
See the [companion CLI-tool guide](https://github.com/B3Cognition/prosaic-runtime/blob/main/docs/cli-tools.md).

### Declarations are not permission grants

When executing through the companion Runtime/Harness, an agent can declare
`tools: [analyze_spec]` in Markdown frontmatter. That requests a tool; it does
not install it, trust its manifest, grant filesystem/network access, or enable
an OS sandbox. Installing an executable or listing it with `prosaic tools` also
grants nothing.

The operator must independently configure Runtime `allowed_tools` and trust
the manifest directory via `tool_directories`. The host then grants the tool
and narrow `read_roots` in a Runtime invocation or Harness agent step. Missing
grants deny access. Markdown and model output cannot expand these permissions.

Runtime 0.5.2+ and Harness 0.4.2+ support `cli_sandbox: {mode: required}`
in **Runtime YAML, not Markdown**. This isolates custom CLI subprocesses/probes
with macOS Seatbelt or Linux Bubblewrap, not Python callbacks or native coding
providers. It defaults to off;
upgrading Prosaic alone does not activate it. See the
[sandboxed Runtime example](https://github.com/B3Cognition/prosaic-runtime/blob/main/examples/README.md#sandboxed-cli-tools-runtime-052)
or [sandboxed Harness workflow](https://github.com/B3Cognition/prosaic-harness/blob/main/examples/README.md#sandboxed-cli-workflow-harness-042)
for installation, all permission layers and offline verification.

## Python API

```python
from pathlib import Path
from prosaic import (apply, inspect_artifact, resolve_execution_data, discover_tools,
                     validate_artifact_definition, validate_project)

root = Path('/path/to/project')
inspection = inspect_artifact(root, 'subagents/reviewer.md')
preview = apply(root, cli={'targets': ['claude-code']}, dry_run=True)
project_report = validate_project(root, {'targets': ['claude-code']}, strict=True)
resolved = resolve_execution_data(root, 'commands/deploy.md', 'claude-code')
catalogue = discover_tools(root / '.prosaic/tools')
validation = validate_artifact_definition('subagent', {
    'name': 'reviewer', 'description': 'Review supplied prose',
})
```

`validate_artifact_definition(kind, frontmatter)` performs pure canonical validation
for explicit `rule`, `skill`, `subagent`, or `command` definitions. It returns
`{'ok': True, 'frontmatter': ...}` with a shallow metadata copy, or
`{'ok': False, 'field': ..., 'reason': ...}`. A supplied `type` must match `kind`;
an absent `type` stays absent. Validation retains extension metadata and never
reads files or executes tools. Runtime applies its execution constraints separately.

Python function names use snake_case; serialized contract keys retain camelCase.
Use [catalogue ontology](docs/catalogue-ontology.md) to validate optional
concept and relation metadata for a host-owned agent and tool catalogue.
Registry injection, configuration precedence, target registration and pipeline
operations remain available. This package distributes/inspects prose; it does
not execute models or orchestrate application workflows.

## Development and verification

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[test]'
.venv/bin/python scripts/verify_migration.py
.venv/bin/python -m pytest
.venv/bin/python -m build
python3 -m venv .wheel-test
.wheel-test/bin/python -m pip install dist/b3_prosaic-0.5.1-py3-none-any.whl
.wheel-test/bin/python scripts/wheel_smoke.py
```

The verifier restores immutable TS v0.2.0 from this repository's Git history,
runs Python differential/golden tests and original CLI suites through Python,
and records `parity-results/latest.json`. Node/npm are required only for the
frozen oracle, never for installed usage. Python CI covers 3.11, 3.12 and 3.13.
Use `--consumers ../prosaic-runtime ../prosaic-harness --freeze-consumers`
for tests against immutable consumer snapshots.

[Validation history](docs/parity-status.md) and
[0.3.0 migration notes](docs/release-0.3.0.md) distinguish completed trials
from untested workflows. Runtime/Harness live staged/preloaded workflows passed.
Echelon + Codex authored, reviewed, repaired, and validated a reverse-text CLI
spec, stopping at its expected human approval checkpoint. Full design/planning/
publication, Claude, and delivery remain untested. The local endpoint's direct
forced-read limitation reproduced with TS and Python inspectors; see
[diagnosis](docs/tool-choice-diagnosis.md).

## Safety and license

Ownership manifests, integrity checks, contained paths, bounded backups, and
read-only dry runs protect application files. Python additionally rejects
dangling symlink escapes and bounds cyclic package-directory traversal. No
production consumer pin or global CLI installation is changed by this release.
The previous TS implementation remains recoverable from `v0.2.0`.

Apache-2.0; original attribution is retained in LICENSE and NOTICE.
