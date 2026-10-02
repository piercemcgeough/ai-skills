---
name: pick-up
description: >
  Pick up a Jira ticket to start work on it. Use when the user runs /pick-up
  <ticket-id-or-url>, says "pick up", "pick up this ticket", "start work on", "grab this
  ticket", or similar. Extracts the ticket ID, transitions it to In Development,
  self-assigns it, then hands off to the triage skill.
---

# Pick Up a Ticket

Claim a ticket and prepare to start work on it.

## Step 1 — Extract the ticket ID

Accept either a bare ticket ID (`GNI-1234`) or a Jira URL. Extract and normalise to uppercase.

If no ID or URL was provided, ask: "Which ticket do you want to pick up?"

## Step 2 — Fetch the ticket

Use `acli` to view the ticket and confirm it exists. If it is not found, stop and tell the user.

Show the user the summary, current status, and current assignee.

## Step 3 — Transition to In Development

Use `acli` to transition the ticket to `Development` or `In Development`.

If that status name is not valid for the project, try `In Progress` as a fallback. If both fail, report the error and ask the user for the correct status name.

## Step 4 — Self-assign

Use `acli` to assign the ticket to yourself (`@me`). If this fails, report the error but continue.

## Step 5 — Confirm

Tell the user:

> "Picked up **<TICKET-ID>**: <summary>
> Status → In Development
> Assigned → you"

## Step 6 — Hand off to triage

Call the `/triage` skill with the ticket ID so it can skip any re-fetch it would otherwise do.
