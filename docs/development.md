# Development

## Prerequisites

- Node.js compatible with this repository's packages and tooling.
- Yarn Classic for dependency installation and scripts.

## Setup

```sh
yarn install
```

## Common Commands

- `yarn lint` - runs lint checks.
- `yarn test` - runs the test suite.

## Repository Notes

This repository is organized around the root package `express-version-route`.

## Package-manager pin

CI uses Yarn Classic, pinned by `package.json#packageManager`. The auxiliary
npm version used by CI tooling is pinned separately in `.npm-version`.
See [Package-manager pin](../CONTRIBUTING.md#package-manager-pin) for setup.

Upgrade the pins in a maintenance PR.
Choose a release at least 30 days old and run the project checks with it.
Keep `.npmrc` security policies enabled.
Periodic upgrade automation is not configured.
