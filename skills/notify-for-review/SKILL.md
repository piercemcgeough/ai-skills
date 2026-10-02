---
name: notify-for-review
description: Build a custom, copy-ready review message containing the Jira or other source-ticket link and the relevant pull-request links. Use when the user wants to notify people that work is ready for review. This skill drafts the message only; it does not send notifications or change ticket state.
---

# Notify for Review

Build a concise message that the user can paste into their chosen communication channel.

## Gather the links

Collect:

- The Jira or other source-ticket link.
- Every pull-request link relevant to that ticket.

Prefer links already recorded in the local work files. Accept links supplied by the user. If repository tooling can identify a pull request for the current branch, it may be used as a read-only fallback. Do not require Jira, GitHub, Slack, MCP, or any other external integration merely to draft the message.

If a required link cannot be determined, ask the user for that link rather than inventing it.

## Build the message

Follow any wording or format requested by the user. Otherwise use this minimal structure:

```text
Ready for review

Ticket:
<ticket-link>

PRs:
<pr-link-1>
<pr-link-2>
```

Omit empty sections and adapt singular or plural wording to the number of pull requests.

Return only a brief introduction and the copy-ready message. Do not post it, mention a hard-coded person or channel, transition the ticket, or modify any external system.
