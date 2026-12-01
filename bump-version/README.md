# bump-version

Bumps the project version from a line in the pull request description:

```
version: minor
```

| Line | Bump |
|------|------|
| `version: major` | `1.2.3` → `2.0.0` |
| `version: minor` | `1.2.3` → `1.3.0` |
| `version: fix` (or `patch`) | `1.2.3` → `1.2.4` |
| no line | nothing |

The last line counts. It must hold a single word after the colon (`Version: see the README` is not a version line), and lines inside code fences are ignored.

Two modes:

- **`check`**, while the pull request is open: fails on an unknown value and shows the version it will release in the job summary.
- **`bump`**, when the pull request is merged: bumps the version on the base branch *as it is then*, so pull requests merged in parallel never claim the same number, and pushes `[chore] Bump the version to X (#N)`. It does nothing when the pull request already changed the version by hand, when the event is not the merge itself (editing a merged pull request does not bump again), or without a version line.

The version file is the one of [detect-version](../detect-version): `package.json` (`js`), `setup.py` (`python`) or a plain version file (`file`). Only the version string changes, so the file keeps its formatting.

## Usage

```yaml
- uses: dwesh163/actions/bump-version@main
  with:
    mode: check
    type: js
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `mode` | yes | | `check` (open pull request) or `bump` (merged pull request) |
| `type` | yes | | `js`, `python` or `file` |
| `path` | no | `.version` | Path to the version file when `type` is `file` |
| `commit-message` | no | `[chore] Bump the version to {version} (#{number})` | Message of the bump commit |
| `github-token` | yes | | Reads the base branch (`check`); pushes the bump (`bump`, needs `contents: write`) |

## Outputs

| Name | Description |
|------|-------------|
| `level` | `major`, `minor` or `patch`; empty without a version line |
| `current-version` | Version on the base branch before the bump |
| `next-version` | Version after the bump |
| `bumped` | `true` if a bump commit was pushed |
| `commit-sha` | SHA of the bump commit, if any |

## Example

A complete release workflow: the check on open pull requests, the bump and its release on merge, and a release for versions bumped by hand (pushed to `main`, through a pull request or not).

The bump runs on `pull_request_target`, which uses the workflow from `main` with a write token, so it also works for pull requests from forks (whose `pull_request` token is read-only). **Never check out and run code from the pull request in these jobs**: a fork could steal the token. `bump-version` only reads the version file of the pull request as data.

The bump commit is pushed with `GITHUB_TOKEN`, so it triggers no `push` run: a version is never released twice.

```yaml
name: Release

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
    types: [opened, edited, reopened, synchronize]
  pull_request_target:
    branches: [main]
    types: [closed]

jobs:
  check:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
    steps:
      - uses: dwesh163/actions/bump-version@main
        with:
          mode: check
          type: js
          github-token: ${{ secrets.GITHUB_TOKEN }}

  bump:
    if: github.event_name == 'pull_request_target' && github.event.pull_request.merged
    runs-on: ubuntu-24.04
    permissions:
      contents: write
    outputs:
      bumped: ${{ steps.bump.outputs.bumped }}
      commit-sha: ${{ steps.bump.outputs.commit-sha }}
    steps:
      - uses: actions/checkout@v4
        with:
          ref: main
          fetch-depth: 0
          persist-credentials: false
      - id: bump
        uses: dwesh163/actions/bump-version@main
        with:
          mode: bump
          type: js
          github-token: ${{ secrets.GITHUB_TOKEN }}

  detect-version:
    needs: bump
    if: always() && (github.event_name == 'push' || needs.bump.outputs.bumped == 'true')
    runs-on: ubuntu-24.04
    permissions:
      contents: read
    outputs:
      version: ${{ steps.detect.outputs.version }}
      release_exist: ${{ steps.detect.outputs.release_exist }}
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ needs.bump.outputs.commit-sha || github.sha }}
      - id: detect
        uses: dwesh163/actions/detect-version@main
        with:
          type: js
          github-token: ${{ secrets.GITHUB_TOKEN }}

  release:
    needs: [bump, detect-version]
    if: always() && needs.detect-version.result == 'success' && needs.detect-version.outputs.release_exist == 'false'
    runs-on: ubuntu-24.04
    permissions:
      contents: write
    steps:
      # The commit this run released, not whatever main is by then.
      - uses: actions/checkout@v4
        with:
          ref: ${{ needs.bump.outputs.commit-sha || github.sha }}
          fetch-depth: 0
      - uses: dwesh163/actions/release@main
        with:
          version: ${{ needs.detect-version.outputs.version }}
          target: ${{ needs.bump.outputs.commit-sha || github.sha }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

If a branch protection or ruleset blocks pushes to `main`, `GITHUB_TOKEN` cannot push the bump: let the `github-actions` app bypass it, or pass a GitHub App token as `github-token`. A commit pushed with a GitHub App token does trigger a `push` run, which would then race with the `release` job above: skip the push run for that app's commits.
