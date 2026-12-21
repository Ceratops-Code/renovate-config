# Ceratops-Code Renovate configuration

Shared Mend Renovate policy in `org-inherited-config.json`. Dependabot owns
supported library, Action-reference and container updates; Renovate owns runtime,
SDK and tool versions and the repository-specific exceptions declared in that file.

The preset stays at the repository root for inherited-configuration consumers.
The pinned Renovate configuration checker lives under `scripts/`. Ceratops
also runs Ruff, mypy and Actionlint against the repository tooling and workflow.
The local and CI commands are declared in
[`.ceratops/sdlc/sdlc.yml`](.ceratops/sdlc/sdlc.yml). The repository has no
application build or test suite.

## Contributor setup

Use Node.js 26, npm 12 and uv, then run from the repository root:

```sh
npm ci --prefix scripts
npm --prefix scripts run check
uv run --project scripts --locked python -m ruff check . --config scripts/pyproject.toml
uv run --project scripts --locked python -m mypy --config-file scripts/pyproject.toml
uv run --project scripts --locked python scripts/run-actionlint.py
```

npm owns `scripts/node_modules/` and replaces that dependency cache during
`npm ci`. Its fixed directory name is required by Node module resolution.
npm's download cache is managed by npm. No application build or local app
installation is involved.

## Publishing the preset

Stage the approved configuration changes on `integ`, then merge its PR
into `main` after the configuration check and branch rules pass. Consumers read the inherited preset from GitHub;
the next consumer run is outside this repository's source-check result.
See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
