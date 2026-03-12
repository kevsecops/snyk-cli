---
name: snyk-cli
description: Use Snyk CLI to find and fix vulnerabilities in projects, containers, IaC, and code. Use when the user asks to run Snyk, scan for vulnerabilities, test dependencies, run snyk test/code/container/iac, or when working with Snyk CLI commands and options.
---

# Snyk CLI

Reference for the Snyk CLI: commands, options, and when to use them. Source: [CLI commands and options summary](https://docs.snyk.io/developer-tools/snyk-cli/cli-commands-and-options-summary).

## Usage pattern

```
snyk [COMMAND] [SUBCOMMAND] [OPTIONS] [PACKAGE] [CONTEXT-SPECIFIC-OPTIONS]
```

For per-command help: `snyk <command> --help` (e.g. `snyk auth --help`, `snyk container test --help`).

## Commands by purpose

### Auth and config

| Command | Purpose |
|--------|--------|
| `snyk auth` | Authenticate CLI with a Snyk account. Options: `--auth-type=`, `--client-secret=`, `--client-id=` |
| `snyk config` | Manage CLI config. Subcommands: `get <KEY>`, `set <KEY>=<VALUE>`, `unset <KEY>`, `clear`, `environment` |
| `snyk config environment` | Set environment/region before `snyk auth`. Option: `--no-check` |

### Open source and dependencies

| Command | Purpose |
|--------|--------|
| `snyk test` | Test project for open-source vulnerabilities and license issues |
| `snyk monitor` | Snapshot and continuously monitor project on snyk.io |

Common options for both: `--all-projects`, `--fail-fast`, `--file=`, `--org=`, `--severity-threshold=<low\|medium\|high\|critical>`, `--json`, `--json-file-output=`, `--sarif`, `--sarif-file-output=`, `--dev`, `--ignore-policy`, `--policy-path=`, `--project-name=`, `--remote-repo-url=`. For `test` only: `--show-vulnerable-paths=<none\|some\|all>`, `--fail-on=<all\|upgradable\|patchable>`.

### Code (SAST)

| Command | Purpose |
|--------|--------|
| `snyk code test` | Test source code for security issues (SAST) |

Options: `--org=`, `--json`, `--sarif`, `--severity-threshold=`, `--include-ignores`, `--report`, `--target-name=`, `--remote-repo-url=`.

### Containers

| Command | Purpose |
|--------|--------|
| `snyk container test <IMAGE>` | Test container image for vulnerabilities |
| `snyk container monitor <IMAGE>` | Capture image layers and monitor on snyk.io |
| `snyk container sbom <IMAGE>` | Generate SBOM for container image |

Options (test/monitor): `--file=<Dockerfile>`, `--org=`, `--severity-threshold=`, `--fail-on=`, `--app-vulns`, `--exclude-app-vulns`, `--exclude-base-image-vulns`, `--platform=`, `--username=`, `--password=`, `--json`, `--print-deps`. SBOM: `--format= cyclonedx1.4+json|...|spdx2.3+json`.

### Infrastructure as Code (IaC)

| Command | Purpose |
|--------|--------|
| `snyk iac test` | Test IaC for security issues |
| `snyk iac describe` | Detect and track unmanaged resources |
| `snyk iac update-exclude-policy` | Generate exclude policy rules for `iac describe` |

`iac test` options: `--org=`, `--severity-threshold=`, `--json`, `--sarif`, `--ignore-policy`, `--policy-path=`, `--scan=<planned-values\|resource-changes>`, `--target-name=`, `--rules=`, `--var-file=`, `--report`, `--remote-repo-url=`. `iac describe` has many options (see reference).

### SBOM and AI-BOM

| Command | Purpose |
|--------|--------|
| `snyk sbom` | Generate SBOM for local project (supported ecosystems) |
| `snyk sbom test [file]` | Check SBOM for vulnerabilities |
| `snyk aibom` | Generate AI-BOM for Python projects (AI models, datasets, tools) |

`sbom` options: `--format=`, `--file=`, `--all-projects`, `--org=`, `--json-file-output=`. `aibom` options: `--html`, `--json-file-output=`.

### Policy and issues

| Command | Purpose |
|--------|--------|
| `snyk ignore` | Modify `.snyk` policy to ignore issues. Options: `--id=`, `--expiry=`, `--reason=`, `--path=` |
| `snyk policy` | Display `.snyk` policy for a package |
| `snyk log4shell` | Find Log4Shell vulnerability |

### Apps

| Command | Purpose |
|--------|--------|
| `snyk apps` | Create a Snyk App via CLI (see Snyk Apps docs) |

## Common options across test commands

- **Output**: `--json`, `--json-file-output=<path>`, `--sarif`, `--sarif-file-output=<path>`
- **Filtering**: `--severity-threshold=low|medium|high|critical`
- **Org**: `--org=<ORG_ID>` (for multi-org accounts)
- **Policy**: `--policy-path=`, `--ignore-policy`, `--trust-policies`
- **Project**: `--project-name=`, `--remote-repo-url=`, `--target-reference=`

## Exit codes

Test commands (`snyk test`, `snyk code test`, `snyk container test`, `snyk iac test`) share the same exit code semantics. Non-zero on vulnerabilities (or by `--fail-on`). See [docs](https://docs.snyk.io/developer-tools/snyk-cli/cli-commands-and-options-summary) for monitor, sbom, and other command exit codes.

## Ecosystem-specific options

- **Python**: `--command=<python_executable>` (e.g. `python3`) for test/monitor/sbom; `--skip-unresolved=true|false`
- **Maven**: `--maven-aggregate-project`, `--scan-unmanaged`, `--scan-all-unmanaged`
- **Gradle**: `--sub-project=`, `--gradle-sub-project=`, `--all-sub-projects`, `--configuration-matching=`, `--configuration-attributes=`, `--init-script=`
- **.NET/NuGet**: `--file=.sln` or `packages.config`, `--assets-project-name`, `--packages-folder`, `--dotnet-target-framework`, `--dotnet-runtime-resolution`
- **npm/Yarn**: `--strict-out-of-sync=true|false`; Yarn: `--yarn-workspaces`
- **pnpm**: `--dev`, `--all-projects`, `--fail-on`, `--prune-repeated-subdependencies`
- **Unmanaged (e.g. C++)**: `--unmanaged` with test/monitor; see reference for unmanaged-specific options.

## When to use which command

1. **Dependencies (npm, pip, Maven, etc.)** → `snyk test` or `snyk monitor`
2. **Source code security (SAST)** → `snyk code test`
3. **Container images** → `snyk container test` or `snyk container monitor`; add `--file=Dockerfile` for build context
4. **Terraform, K8s, CloudFormation, ARM** → `snyk iac test`
5. **Generate SBOM** → `snyk sbom` or `snyk container sbom`
6. **Python AI components** → `snyk aibom`
7. **Ignore a finding** → `snyk ignore --id=<ISSUE_ID>` (plus `--expiry`, `--reason`, `--path` as needed)

## Additional resources

- Full options list and command-specific details: [reference.md](reference.md)
- Official summary: https://docs.snyk.io/developer-tools/snyk-cli/cli-commands-and-options-summary
- Configure CLI: https://docs.snyk.io/developer-tools/snyk-cli/configure-the-snyk-cli
- Debug: use `-d` / `--d` (see debugging docs)
