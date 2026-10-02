---
name: create-a-pr
description: >
  Use this skill whenever the user wants to open a new GitHub pull request
  for their current branch — pushing their changes and submitting them for
  review against a base branch. Trigger this for any phrasing that expresses
  the intent to create, open, raise, submit, or push a PR (e.g. "create a
  pr," "let's get this pushed up for review," "open a pull request for this
  branch"), even if the user doesn't use the words "pull request" or "PR"
  explicitly. Do not trigger this for merging, reviewing, or commenting on
  an existing PR — only for creating a new one.
---

Create a GitHub pull request for the current branch by following these steps exactly:

## Step 1: Determine the base branch

Default base branch is `develop`. If the user specified a different target (e.g. "against master", "into main"), use that instead.

## Step 2: Get the current branch and extract the ticket ID

Run `git branch --show-current`. Extract the ticket ID from the branch name:
- `feature/gni-282` → `gni-282`
- `feature/GNI-282` → `gni-282` (lowercase)
- Strip any prefix like `feature/`, `bugfix/`, `hotfix/` etc.

## Step 3: Resolve the ticket title and Jira link

Try each source in order, stopping at the first success:

1. **Requirements file** — look for:
   - `ai/work/<ticket-id>/requirements.md`
   - `ai/work/<ticket-id>/requirement.md`

   If found, extract from the YAML frontmatter:
   - `ticket` — e.g. `GNI-282`
   - `title` — e.g. `Delete relevant external_system_tee_times_*_keys when deleting GG competition`
   - `link` — e.g. `https://golfnow.atlassian.net/browse/GNI-282`

2. **Jira** — if no requirements file exists, look up the ticket using the Jira MCP tool (`getJiraIssue`) with the ticket ID uppercased (e.g. `GNI-1200`). Extract the issue `summary` field as the title and construct the link as `https://golfnow.atlassian.net/browse/<TICKET-ID>`.

3. **User** — if neither source is available, ask: "I couldn't find a requirements file or Jira ticket for `<ticket-id>`. Can you provide the title and Jira link directly?"

## Step 4: Build the PR title

Use the ticket title **verbatim** — do not paraphrase, shorten, or reword it.

Format: `<TICKET>: <title>` (e.g. `GNI-282: Delete relevant external_system_tee_times_*_keys when deleting GG competition`)

## Step 5: Check branch sync status

Run these checks and report findings before proceeding:

1. **Pushed?** — Check if the branch has a remote tracking ref:
   ```
   git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null
   ```
   If no upstream is set, push the branch: `git push -u origin <branch>`

2. **Behind base?** — Check if the branch is behind the base branch:
   ```
   git fetch origin <base-branch> --quiet
   git rev-list --count HEAD..origin/<base-branch>
   ```
   If the count is > 0, warn the user: "Your branch is N commit(s) behind `<base-branch>`. You may want to merge or rebase before opening the PR." Then ask: "Continue anyway, or stop so you can sync first?"

## Step 6: Generate the work overview

Produce a concise overview from git history by running:
```
git log origin/<base-branch>..HEAD --oneline
git diff origin/<base-branch>...HEAD --stat
```

Summarise in plain English what was done: key changes, files affected, and purpose. Keep it to 3–6 bullet points. Do not just repeat raw commit messages verbatim — synthesise them.

## Step 7: Build the PR body

```
<link>

## Overview

<bullet point summary of work completed>
```

## Step 8: Show a preview and ask for confirmation

Display the full PR title and body clearly, then ask: "Does this look good? I'll create the PR against `<base-branch>`."

If the user wants changes, apply them before proceeding.

## Step 9: Create the PR

```
gh pr create \
  --title "<title>" \
  --body "<body>" \
  --base <base-branch>
```

Return the PR URL.

## Step 10: Request a Copilot review

After the PR is created, immediately request a Copilot review using the `request_copilot_review` GitHub MCP tool. Pass the repo owner, repo name, and PR number extracted from the PR URL.

## Step 11: Monitor for the Copilot review

Use the Monitor tool to watch for the Copilot review to complete. Poll `gh pr checks <pr-number> --repo <owner>/<repo>` every 30 seconds. Emit a line when any check changes state. Stop when all checks have left the pending state.

Once the review is available, fetch it with `gh pr view <pr-number> --repo <owner>/<repo> --json reviews` and display the feedback to the user. If Copilot raised any comments, summarise them and ask the user how to proceed.
