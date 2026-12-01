# Reusable GitHub Actions

A collection of reusable GitHub Actions to standardize version detection and release automation across projects.

## Actions

- [detect-version](./detect-version) — Detect version from `package.json` or `setup.py` and check if a release already exists
- [release](./release) — Generate release notes from git history and publish a GitHub release
- [bump-version](./bump-version) — Bump the version from a `version: major|minor|fix` line in the pull request description, and commit it on merge
- [bump-chart](./bump-chart) — Bump a Helm chart's `appVersion` in a separate charts repo and commit as a GitHub App
