# Reusable GitHub Actions

A collection of reusable GitHub Actions to standardize version detection and release automation across projects.

## Actions

- [detect-version](./detect-version) — Detect version from `package.json` or `setup.py` and check if a release already exists
- [pr-version](./pr-version) — Read the last `version: major|minor|fix` line of a pull request (description, then comments) and show the version it will release
- [bump-version](./bump-version) — Bump the version on merge and push `[chore] Bump the version to X (#N)`
- [release](./release) — Generate release notes from git history and publish a GitHub release
- [bump-chart](./bump-chart) — Bump a Helm chart's `appVersion` in a separate charts repo and commit as a GitHub App
