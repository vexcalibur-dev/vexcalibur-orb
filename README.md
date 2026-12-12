# Vexcalibur CircleCI orb

![Vexcalibur wordmark with a sword forming the letter V](docs/assets/vexcalibur-banner.png)

[![CI](https://github.com/vexcalibur-dev/vexcalibur-orb/actions/workflows/ci.yml/badge.svg)](https://github.com/vexcalibur-dev/vexcalibur-orb/actions/workflows/ci.yml)

The Vexcalibur orb runs [Vexcalibur](https://github.com/vexcalibur-dev/vexcalibur) in a CircleCI pipeline. It gives CircleCI users a reusable job, command, and Python executor for Vulnerability Exploitability eXchange (VEX) workflows.

[Documentation](#documentation) |
[Get started](#use-the-production-orb) |
[Orb reference](docs/reference/orb.md) |
[CircleCI registry](https://circleci.com/developer/orbs/orb/vexcalibur-dev/vexcalibur) |
[Releases](https://github.com/vexcalibur-dev/vexcalibur-orb/releases)

The orb installs an exact Vexcalibur release into a temporary virtual environment for each invocation. It can run any Vexcalibur command. Common uses include generating a VEX document from a software bill of materials (SBOM) and querying an Open Source Vulnerabilities (OSV) service.

## Project status

The production Orb is available as `vexcalibur-dev/vexcalibur@0.1.1` in the
[CircleCI registry](https://circleci.com/developer/orbs/orb/vexcalibur-dev/vexcalibur).
Its source matches the immutable GitHub tag `v0.1.1`.

The registry also contains the development orb
`vexcalibur-dev/vexcalibur@dev:alpha`. Trusted builds from `main` publish that
development reference automatically, so its contents can change. Use it to
inspect the interface, not as a production pin. Do not import a development
orb into a project that has environment variables, contexts, private source,
or other credentials.

This is a community orb. A CircleCI organization administrator must [allow uncertified orb use](https://circleci.com/docs/orbs/use/orb-intro/#orb-designation) before that organization can import it.

The source currently has these defaults:

| Surface | Default |
| --- | --- |
| Vexcalibur package | `vexcalibur==0.3.1` |
| Python image | `cimg/python:3.14.5@sha256:724637b8722b6f7f7199dfae94ba95bbd2cd14978a99d02ae6bd5c7b12c44805` |
| Repository checkout in the reusable job | Enabled |
| Public OSV access | Disabled unless the caller passes `--allow-public-osv` |

For GitHub Actions workflows, use the [Vexcalibur GitHub Action](https://github.com/vexcalibur-dev/vexcalibur-action).

## Use the production orb

Inspect the current registry metadata without executing the orb:

```bash
circleci orb info vexcalibur-dev/vexcalibur@0.1.1
```

The command reports the orb's registry metadata and counts for its commands,
executors, and jobs. It does not run orb code or grant access to a CircleCI
project.

The repository includes four templates that import the published `0.1.1` Orb:

- [Generate and preserve CycloneDX VEX from an SBOM](src/examples/generate_vex_from_sbom.yml)
- [Generate and preserve OpenVEX from local findings](src/examples/generate_openvex.yml)
- [Generate and preserve CSAF 2.0 VEX from local findings](src/examples/generate_csaf.yml)
- [Query public OSV with an approved package inventory](src/examples/query_public_osv.yml)

Every nonempty line in `args` becomes one command-line argument. Write flags and their values on separate lines. The orb does not split a line on spaces or evaluate it as shell code.

Vexcalibur refuses to send package URLs, versions, or SBOM inventory to public OSV unless the command includes `--allow-public-osv`. Use that flag only when the workflow is allowed to share those values with `https://api.osv.dev`.

All three generation examples pass `--offline`, so Vexcalibur reads a checked-out SBOM and local findings instead of querying OSV. The orb still installs Vexcalibur from pip at run time. Each example stores the generated document as an artifact. The OpenVEX findings must produce at least one valid statement.

When `--output` names a CSAF file, Vexcalibur ties its basename to the document tracking ID. The example uses `EXAMPLE-CSAF-VEX-2026-001`, so it writes `artifacts/example-csaf-vex-2026-001.json`. CSAF support is output-only; the orb does not add CSAF input, conversion, signing, or publication.

## Develop the orb

You need Bash, Git, and a version manager that reads
[`.tool-versions`](.tool-versions), such as mise or asdf. The file pins Python,
pre-commit, ShellCheck, and the [CircleCI CLI](https://circleci.com/docs/guides/toolkit/local-cli/).
Install the tools with one compatible version manager. With mise:

```bash
mise trust
mise install
pre-commit install
```

With asdf, install the repository-pinned plugins, then install the versions in
`.tool-versions`:

```bash
bash scripts/install-asdf-plugins.sh
asdf install
pre-commit install
```

Then run these checks from the repository root:

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
pre-commit run --all-files
bash -n scripts/*.sh
bash -n src/scripts/*.sh
shellcheck scripts/*.sh
shellcheck src/scripts/*.sh
git ls-files -z | xargs -0 detect-secrets-hook --baseline .secrets.baseline --
python -m unittest discover -s tests
scripts/validate-circleci.sh
```

The checks should exit with status `0`. The last command packs and validates
the Orb, then validates and resolves both CircleCI configurations. It checks the
resolved configurations for the pinned pack executors and rejects CircleCI
publishing credentials and jobs.

## Documentation

- [Orb interface reference](docs/reference/orb.md) describes every public parameter and the runner's failure behavior.
- [Runtime and trust boundaries](docs/explanation/runtime-and-trust.md) explains installation isolation, network access, and credential handling.
- [Publish the orb](docs/how-to/publish-orb.md) covers maintainer setup, development publication, release, and recovery.
- [Check a published CLI](docs/how-to/check-published-consumer.md) tests registry components and verifies execution-report artifacts in CircleCI.
- [Production release policy](docs/reference/release-policy.md) records the GitHub, CircleCI, and signed-attestation controls for versioned publication.
- [Contributing](CONTRIBUTING.md) explains the source layout and pull request checks.
- [Security policy](SECURITY.md) explains private vulnerability reporting and secret handling.
- [Code of conduct](https://github.com/vexcalibur-dev/.github/blob/main/CODE_OF_CONDUCT.md) sets participation expectations.
- [Apache-2.0 license](LICENSE) contains the project license.

Use [GitHub issues](https://github.com/vexcalibur-dev/vexcalibur-orb/issues) for questions and non-sensitive defects. Report vulnerabilities through the private channel in the security policy.
