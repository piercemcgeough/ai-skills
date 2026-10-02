---
name: github-tag-release
description: >
  Tag and publish a GitHub release, then open a backmerge PR into develop. Use for
  /github-tag-release X.Y.Z, "github tag release", or a request to release a version.
---

# GitHub Tag Release

Require a version in `X.Y.Z` form (accept and remove a leading `v`). Substitute the
version for `X.Y.Z` in every command below. Stop on any failed check.

## Confirm readiness

```bash
git status --short
git fetch origin
git remote show origin
git show-ref --verify --quiet refs/remotes/origin/release/X.Y.Z
git checkout master # use main if it is the remote default branch
git pull --ff-only origin master # use main if applicable
git merge-base --is-ancestor origin/release/X.Y.Z HEAD
git rev-parse --verify --quiet X.Y.Z
gh release view X.Y.Z
```

The working tree must be clean, `release/X.Y.Z` must exist and be merged into the
default branch, and neither the tag nor GitHub release may already exist. A non-zero
result is expected only from the final two checks; stop if either finds an existing
item or fails for another reason.

Confirm readiness with the user and obtain explicit approval before publishing.

## Tag and release

```bash
git tag -a X.Y.Z -m "Release X.Y.Z"
git push origin X.Y.Z
gh release create X.Y.Z --verify-tag --title "X.Y.Z" --generate-notes
```

## Backmerge

```bash
git checkout -b backmerge/X.Y.Z X.Y.Z
git push -u origin backmerge/X.Y.Z
gh pr create --base develop --head backmerge/X.Y.Z --title "Backmerge X.Y.Z into develop"
```

Before creating the backmerge, ensure `origin/develop`, the branch, and a matching
PR do not already exist. Report the release and PR URLs when complete.
