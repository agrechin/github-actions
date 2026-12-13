# README

A collection of reusable GitHub Actions workflows for various purposes.

## Usage

Call a workflow at a release's full commit SHA and name the release in a
trailing comment:

```yaml
jobs:
  gitleaks:
    uses: agrechin/github-actions/.github/workflows/gitleaks.yml@<commit-sha> # vX.Y.Z
```

The SHA keeps the caller immune to a moved tag; the comment lets Dependabot and
people see which release it is. Look up a release's SHA with
`git rev-parse vX.Y.Z^{commit}`.

## Releasing

1. Merge changes to `main` and wait for the `lint` workflow to pass.
2. Tag the commit with the next SemVer version and publish a GitHub release.
3. Update the callers' SHA and version comment.

SPDX-License-Identifier: MIT
