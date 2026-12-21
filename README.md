# Ceratops-Code Renovate configuration

Shared Mend Renovate policy in `org-inherited-config.json`. Dependabot owns
supported library, Action-reference and container updates; Renovate owns runtime,
SDK and tool versions and the repository-specific exceptions declared in that file.

The preset stays at the repository root for inherited-configuration consumers.
The only repository tool is the pinned Renovate configuration checker under
`scripts/`. Local checks and CI call the same npm script. This configuration
repository has no application build or test suite. Its configuration check is
recorded in [`.ceratops/sdlc/sdlc.yml`](.ceratops/sdlc/sdlc.yml).

## Contributor setup

Use Node.js 26 and npm 11, then run from the repository root:

```sh
npm ci --prefix scripts
npm --prefix scripts run check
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
