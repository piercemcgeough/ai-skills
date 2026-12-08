---
name: github-tag-release
description: >
  Tag and publish a GitHub release for the latest merged release/X.Y.Z branch, then
  bring the tag back into develop (direct merge, or a backmerge PR if develop is
  protected). Use for /github-tag-release [X.Y.Z], "github tag release", "tag and
  release", or a request to release a version that has already been merged.
---

# GitHub Tag Release

Tag the commit where a `release/X.Y.Z` branch landed on the default branch, publish a
GitHub release, then get the tag into `develop`. Version is optional: accept `X.Y.Z`
(strip a leading `v`), otherwise discover it. Substitute the version for `X.Y.Z` in
every command below. Stop on any failed check and tell the user what you found.

Below, `master` means the remote default branch (use `main` if that is the default).

## 1. Discover what needs releasing

```bash
git status --short                      # must be clean
git fetch --tags --prune origin
git tag --sort=-creatordate | head -5
gh release list --limit 5
gh pr list --state merged --base master --search 'head:release/' --limit 5 \
  --json number,headRefName,mergedAt,mergeCommit
```

Find the newest merged `release/*` PR. **Do not rely on `git log --merges`**: release
PRs are sometimes squash-merged, which leaves a single-parent commit with a subject like
`Release/X.Y.Z (#N)`. Use the PR's `mergeCommit` as the commit to tag.

Stop and let the user know (manual intervention may be needed) if:

- the newest merged release PR already has a tag and release (nothing to do);
- more than one release PR is merged but untagged, or the release merge is weeks old
  and far from the latest tag (large gap);
- the tag exists but the GitHub release does not, or the reverse (half-finished run);
- `release/X.Y.Z` was given but is not merged into `master`.

## 2. Check for commits after the release merge

```bash
git log <release-merge-sha>..origin/master --format='%h %ad %s' --date=short
```

If the output is empty, the release merge is the tip: tag it. If there are later
commits, stop and ask the user whether to tag the release merge commit or the latest
commit. Do not choose silently.

## 3. Check version files

Check only those that exist at the release commit, and compare each to `X.Y.Z`:
`VERSION`, `Makefile` (a `VERSION =` line), `composer.json`, `package.json`.

```bash
git show <sha>:VERSION
git show <sha>:Makefile | rg -n 'VERSION'
git show <sha>:package.json | rg '"version"'
```

Report any mismatch and ask before continuing.

## 4. Confirm with the user

Summarise: version, commit to tag, previous tag, and the actions below (tag, release,
then merge to develop or open a backmerge PR). Obtain explicit approval once before
publishing anything.

## 5. Tag and release

```bash
git tag -a X.Y.Z <sha> -m "Release X.Y.Z"
git push origin X.Y.Z
gh release create X.Y.Z --verify-tag --title "X.Y.Z" --generate-notes
```

Conventions: bare version with no `v` prefix, annotated tag, message `Release X.Y.Z`,
release titled with the bare version. Verify with `gh release view X.Y.Z` (not a draft).

## 6. Get the tag into develop

Read-only permission checks are unreliable: `permissions.push` can be true and branch
protection rules can be unreadable (404 without admin) while `develop` still rejects
direct pushes. So attempt the merge and push, and fall back on rejection.

```bash
git checkout develop
git pull --ff-only origin develop
git merge --no-edit X.Y.Z
git push origin develop
```

If the push succeeds, finish. If it is rejected (for example `GH006 ... Changes must be
made through a pull request`), discard the local merge and use a backmerge PR instead.
Before `reset --hard`, confirm the only unpushed commits are the ones the merge just
created (the merge commit plus the release commit it brought in, so usually "2 0"):

```bash
git rev-list --left-right --count develop...origin/develop   # behind count (second number) must be 0; inspect git log if ahead is unexpected
git reset --hard origin/develop
git checkout -b backmerge/X.Y.Z X.Y.Z
git push -u origin backmerge/X.Y.Z
gh pr create --base develop --head backmerge/X.Y.Z --title "Backmerge X.Y.Z into develop" \
  --body "Post-release backmerge of tag X.Y.Z into develop."
git checkout develop
```

If `.github/PULL_REQUEST_TEMPLATE.md` exists, use it for the body; otherwise a short
body is fine. If the merge into `develop` conflicts, abort (`git merge --abort`) and
let the user resolve it through the backmerge branch.

Before creating the backmerge branch, ensure `origin/backmerge/X.Y.Z` and a matching PR
do not already exist.

## 7. Report

Give the tag, commit, release URL, and either the develop push result or the backmerge
PR URL. State plainly that the backmerge PR still needs review and merge.
