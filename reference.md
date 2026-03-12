# Snyk CLI — Full options reference

This file lists options by command. For usage and command overview, see [SKILL.md](SKILL.md). Official docs: https://docs.snyk.io/developer-tools/snyk-cli/cli-commands-and-options-summary

---

## Options spanning multiple commands

| Option | Commands |
|--------|----------|
| `--all-projects` | test, monitor, sbom |
| `--fail-fast` | test, monitor |
| `--detection-depth=<DEPTH>` | test, monitor, iac test, sbom |
| `--exclude=<NAME>[,<NAME>]...` | test, monitor, sbom |
| `--prune-repeated-subdependencies`, `-p` | test, monitor, sbom |
| `--print-deps` | test, monitor, container test |
| `--remote-repo-url=<URL>` | test, monitor, code test, iac test |
| `--dev` | test, monitor, sbom |
| `--org=<ORG_ID>` | test, monitor, code test, container test, container monitor, iac test, iac describe, sbom, container sbom, aibom |
| `--file=<FILE>` (manifest) | test, monitor, sbom test |
| `--file=<FILE_PATH>` (Dockerfile etc.) | container test, container monitor, sbom test |
| `--package-manager=` | test, monitor |
| `--unmanaged` | test, monitor |
| `--ignore-policy` | test, monitor, iac test, iac describe |
| `--trust-policies` | test, monitor |
| `--show-vulnerable-paths=<none|some|all>` | test |
| `--project-name=` | test, monitor, container test, container monitor |
| `--target-reference=` | test, monitor, iac test, container monitor |
| `--policy-path=` | test, monitor, container test, container monitor, iac test, iac describe, ignore |
| `--json` | test, monitor, code test, container test, container monitor, iac test, iac describe, sbom test |
| `--json-file-output=` | test, code test, container test, iac test, sbom |
| `--sarif` | test, code test, container test, iac test |
| `--sarif-file-output=` | test, code test, container test, iac test |
| `--severity-threshold=<low|medium|high|critical>` | test, code test, container test, iac test, sbom test |
| `--fail-on=<all|upgradable|patchable>` | container test, test |
| `--project-environment=`, `--project-lifecycle=`, `--project-business-criticality=`, `--project-tags=`, `--tags=` | monitor, container monitor, iac test |
| `--reachability=`, `--source-dir`, `--reachability-filter=` | test, monitor, sbom test |

---

## Command-specific options

### snyk aibom

`--html`, `--json-file-output=`

### snyk auth

`--auth-type=`, `--client-secret=`, `--client-id=`

### snyk code test

`--include-ignores`, `--report`, `--target-name=`

### snyk config environment

`--no-check`

### snyk container (test / monitor / sbom)

- **test, monitor**: `--app-vulns`, `--exclude-app-vulns`, `--nested-jars-depth`, `--exclude-base-image-vulns`, `--platform=`, `--username=`, `--password=`
- **sbom**: `--format=`, `--exclude-app-vulns`, `--platform=`

### snyk iac test

`--scan=<planned-values|resource-changes>`, `--target-name=`, `--rules=`, `--var-file=`, `--report`

### snyk iac describe

`--from=`, `--to=`, `--service=`, `--quiet`, `--filter`, `--html`, `--html-file-output=`, `--fetch-tfstate-headers`, `--tfc-token`, `--tfc-endpoint`, `--tf-provider-version`, `--strict`, `--deep`, `--tf-lockfile`, `--config-dir`

### snyk iac update-exclude-policy

`--exclude-changed`, `--exclude-missing`, `--exclude-unmanaged`

### snyk ignore

`--id=`, `--expiry=`, `--reason=`, `--path=`

### snyk sbom / snyk container sbom

- **sbom**: `--format=cyclonedx1.4+json|cyclonedx1.4+xml|cyclonedx1.5+json|cyclonedx1.5+xml|cyclonedx1.6+json|cyclonedx1.6+xml|spdx2.3+json`, `--file=`, `--f=`, `--name=`, `--version=`, target directory
- **container sbom**: `--format=`, `--exclude-app-vulns`, `--platform=`, `<IMAGE>`

---

## Ecosystem-specific options

### Maven

`--maven-aggregate-project`, `--scan-unmanaged`, `--scan-all-unmanaged` (test, monitor)

### Gradle

`--sub-project=`, `--gradle-sub-project=`, `--all-sub-projects`, `--configuration-matching=`, `--configuration-attributes=`, `--init-script=` (test, monitor; init-script also sbom)

### .NET / NuGet

`--file=.sln` or `packages.config`, `--assets-project-name`, `--packages-folder`, `--project-name-prefix=`, `--dotnet-runtime-resolution`, `--dotnet-target-framework` (test, monitor, sbom)

### npm

`--strict-out-of-sync=true|false` (test, monitor, sbom)

### Yarn

`--strict-out-of-sync=true|false`, `--yarn-workspaces` (test, monitor, sbom)

### pnpm

`--dev`, `--all-projects`, `--fail-on`, `--prune-repeated-subdependencies` (test, monitor)

### CocoaPods

`--strict-out-of-sync=true|false` (test, monitor)

### Python

`--command=<COMMAND>` (e.g. `python3`), `--skip-unresolved=true|false` (test, monitor, sbom); sbom also `--File=`, `--package-manager=` (note typo in docs: `--pakage-manager`)

### Go

`--fail-on=` is **not** supported for test.

### Unmanaged scanning (e.g. C/C++)

With `--unmanaged` (test, monitor): `--org=`, `--json`, `--json-file-output=`, `--remote-repo-url=`, `--severity-threshold=`, `--target-reference=`, `--max-depth`, `--print-dep-paths`, `--project-name=` (monitor).

---

## Exit code docs (per command)

- test: https://docs.snyk.io/developer-tools/commands/test#exit-codes
- container test: https://docs.snyk.io/developer-tools/commands/container-test#exit-codes
- iac test: https://docs.snyk.io/developer-tools/commands/iac-test#exit-codes
- code test: https://docs.snyk.io/developer-tools/commands/code-test#exit-codes
- monitor, container monitor, iac describe, iac update-exclude-policy, log4shell, sbom, sbom test, container sbom: see CLI summary page.
