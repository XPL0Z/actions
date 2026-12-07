# pr-version

Reads the last `version: major`, `version: minor` or `version: fix` line of a pull request and shows, in the job summary, the version that merging it will release. Fails on an unknown value, so the check catches a typo while the pull request is open.

The latest comment is the authority: the description is read first, then each comment in order, and the last version line wins. A comment `version: major` therefore overrides a `version: fix` written earlier, without editing the description. Only comments from the pull request author or from a trusted association (`OWNER`, `MEMBER`, `COLLABORATOR` by default) count, so a passer-by cannot pick the version.

Only a single word after `version:` counts (`Version: see the README` is prose, not a version line), lines inside code fences are ignored, and `patch` is accepted as an alias of `fix`.

To recheck on every comment, also trigger on `issue_comment`. Runs from `issue_comment` do not show up in the pull request's checks (they run on the default branch): look at the Actions tab, or rely on the run at merge, which reads the comments as they are then.

Pair it with [bump-version](../bump-version) to bump on merge.

## Usage

```yaml
- uses: dwesh163/actions/pr-version@main
  with:
    type: js
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `type` | yes | | `js`, `python` or `file`, as in [detect-version](../detect-version) |
| `path` | no | `.version` | Path to the version file when `type` is `file` |
| `pr-number` | no | the pull request (or commented pull request) number | Pull request to read the version line from |
| `base` | no | the pull request base branch | Branch the current version is read from |
| `trusted-associations` | no | `OWNER,MEMBER,COLLABORATOR` | Author associations whose comments count, besides the pull request author |
| `github-token` | yes | | Token used to read the pull request, its comments and the version file |

## Outputs

| Name | Description |
|------|-------------|
| `level` | `major`, `minor` or `patch`; empty when there is no version line |
| `source` | Link to the comment (or the pull request) the version line was taken from |
| `current` | Current version on the base branch |
| `next` | Version merging will release; empty without a version line |

No checkout is needed: the pull request, its comments and the version file are read through the API. In a private repository, the job needs `contents: read`, `issues: read` and `pull-requests: read`.
