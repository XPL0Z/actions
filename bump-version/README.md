# bump-version

On a merged pull request, bumps the version (`major`, `minor` or `patch`) on the base branch **as it is then**, so parallel pull requests never claim the same number, and pushes it as one commit, `[chore] Bump the version to X (#N)` by default. Retries if the branch moves between the bump and the push.

If the pull request already changed the version by hand, nothing is bumped, so the version is never bumped twice. Only the version string is changed, so the file keeps its formatting.

> Requires `actions/checkout` with `fetch-depth: 0` and a token that can push to the base branch. Pushed with `GITHUB_TOKEN`, the bump commit triggers no `push` workflow: release from its `sha` output in the same run.

## Usage

```yaml
- uses: dwesh163/actions/bump-version@main
  with:
    type: js
    level: ${{ needs.version.outputs.level }}
```

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `type` | yes | | `js`, `python` or `file`, as in [detect-version](../detect-version) |
| `path` | no | `.version` | Path to the version file when `type` is `file` |
| `level` | yes | | `major`, `minor` or `patch`, e.g. the `level` output of [pr-version](../pr-version); nothing is bumped when empty |
| `commit-message` | no | `[chore] Bump the version to {version}` | Message of the bump commit; `{version}` is replaced by the new version and ` (#N)` is appended |
| `branch` | no | the pull request base branch | Branch to bump and push to |
| `pr-number` | no | the pull request number | Used for the commit message and the hand-bump check |
| `head-sha` | no | the pull request head commit | Used for the hand-bump check |
| `merge-sha` | no | the pull request merge commit | Used for the hand-bump check |

## Outputs

| Name | Description |
|------|-------------|
| `sha` | The bump commit; empty when nothing was bumped |
| `version` | The bumped version; empty when nothing was bumped |

## Example

Check the line while the pull request is open, then bump and release on merge. `pull_request_target` runs the workflow from the base branch with a write token, so it also works for pull requests from forks.

> **Security:** with `pull_request_target`, never check out the pull request's code and run it (install, build, script): a fork could steal the write token. These actions only read its version file as data.

```yaml
on:
  pull_request:
    branches: [main]
    types: [opened, edited, reopened, synchronize]
  pull_request_target:
    branches: [main]
    types: [closed]
  # The latest comment can change the version: recheck on each comment.
  issue_comment:
    types: [created, edited, deleted]

jobs:
  version:
    if: >-
      github.event_name == 'pull_request'
      || (github.event_name == 'issue_comment' && github.event.issue.pull_request && github.event.issue.state == 'open')
      || (github.event_name == 'pull_request_target' && github.event.pull_request.merged)
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      # To read the pull request and its comments in a private repository
      issues: read
      pull-requests: read
    outputs:
      level: ${{ steps.version.outputs.level }}
    steps:
      - id: version
        uses: dwesh163/actions/pr-version@main
        with:
          type: js
          github-token: ${{ secrets.GITHUB_TOKEN }}

  bump:
    needs: version
    if: github.event_name == 'pull_request_target' && needs.version.outputs.level != ''
    runs-on: ubuntu-24.04
    permissions:
      contents: write
    outputs:
      sha: ${{ steps.bump.outputs.sha }}
      version: ${{ steps.bump.outputs.version }}
    steps:
      - uses: actions/checkout@v5
        with:
          ref: main
          fetch-depth: 0
      - id: bump
        uses: dwesh163/actions/bump-version@main
        with:
          type: js
          level: ${{ needs.version.outputs.level }}

  release:
    needs: bump
    if: needs.bump.outputs.sha != ''
    runs-on: ubuntu-24.04
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v5
        with:
          ref: ${{ needs.bump.outputs.sha }}
          fetch-depth: 0
      - uses: dwesh163/actions/release@main
        with:
          version: ${{ needs.bump.outputs.version }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
          # main may have moved on since the bump: tag the bump commit
          target: ${{ needs.bump.outputs.sha }}
```
