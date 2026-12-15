# overture-checks

[![Test Python](https://github.com/OvertureMaps/overture-checks/actions/workflows/test_python.yml/badge.svg?branch=main)](https://github.com/OvertureMaps/overture-checks/actions/workflows/test_python.yml)
[![Lint](https://github.com/OvertureMaps/overture-checks/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/OvertureMaps/overture-checks/actions/workflows/lint.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-4051CC?labelColor=001A39)](.python-version)
[![uv](https://img.shields.io/badge/managed%20with-uv-0EC1BD?labelColor=001A39)](https://docs.astral.sh/uv/)
[![Ruff](https://img.shields.io/badge/lint-ruff-0EC1BD?labelColor=001A39)](https://docs.astral.sh/ruff/)
[![License: MIT](https://img.shields.io/badge/license-MIT-05A5AF?labelColor=001A39)](LICENSE)

Code for reusable data quality checks shared across Overture themes.

A monorepo of independently versioned, independently published Python packages. Each directory under [`packages/`](packages) with a `pyproject.toml` and a `tests/` directory is one package.

## Packages

| Package | Description | PyPI |
| --- | --- | --- |
| [`overture_checks`](packages/overture_checks) | Shared data quality checks for Overture themes. | [![PyPI](https://img.shields.io/pypi/v/overture-checks?color=4051CC&labelColor=001A39)](https://pypi.org/project/overture-checks/) |

## What lives here (and what doesn't)

Libraries for reusable checks that apply across themes and run in data pipelines or local workflows. Each package is published to PyPI and consumed as a pinned version.

Does not belong here:

- DAGs, schedules and cloud topology: those live in the orchestration repos.
- Theme-specific checks: those live in the theme-specific packages or repos.
- Infrastructure as code and deployment config.
- Anything consumed via a git ref. Downstream consumption is published packages only.

## CI

- PR: [Test Python](.github/workflows/test_python.yml) tests, covers and builds every package that matches the package shape, and [Lint](.github/workflows/lint.yml) runs Ruff formatting and checks across the repository. DCO and PR title checks come from the org-level [Overture PR Checks](https://github.com/OvertureMaps/.github/blob/main/docs/pull-request-checks.md).
- Merge to main: [Publish Python Packages](.github/workflows/publish_packages.yml) releases each changed package. PR titles must use Conventional Commits because PRs are squash-merged and the title decides the version bump.

## Local development

Requires [uv](https://docs.astral.sh/uv/) and Python 3.11+.

```sh
cd packages/overture_checks
uv sync --extra dev
uv run pytest
```

## Contributing

See [`CONTRIBUTING.md`](.github/CONTRIBUTING.md) for how to add a package and run tests and lint locally. See [`PACKAGE_VERSIONING.md`](docs/PACKAGE_VERSIONING.md) for how a version bump turns into a PyPI release.

## Maintainers

This repository uses `MAINTAINERS.md` files to track ownership for [LFX Insights](https://insights.linuxfoundation.org/docs/introduction/maintainers/) ingestion. LFX scans the full repository tree, so these files can live anywhere.

To add a `MAINTAINERS.md` for a module or package, create it in the relevant directory using this format:

```markdown
# MAINTAINERS

| Name     | GitHub Username | Role            | Affiliation |
| -------- | --------------- | --------------- | ----------- |
| Jane Doe | @janedoe        | Lead Maintainer | Org         |
```
