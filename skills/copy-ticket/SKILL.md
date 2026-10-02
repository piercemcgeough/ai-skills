---
name: copy-ticket
description: >
  Copy the current or specified tracker ticket into ai/work/<ticket-id>/ticket.md.
  Use when the user asks to copy, import, or save a ticket locally. Reuse a ticket
  already established in the conversation, such as one just picked up.
---

# Copy Ticket

Create one local source record per tracker ticket at:

```text
ai/work/<TICKET-ID>/ticket.md
```

## Choose the ticket

If the current conversation clearly identifies a ticket and includes its retrieved
content, use it. This includes a ticket just handled by `pick-up`; do not ask again
or re-query the tracker.

Otherwise, accept a ticket ID or tracker URL from the user and retrieve its content
using the available tracker integration. If no ticket is unambiguous, ask: “Which
ticket do you want to copy?” Never invent ticket content.

## Write the local record

Use the normalised ticket ID in uppercase for the directory name. Preserve the ticket
as it was retrieved, including its ID, title, URL, description, acceptance criteria,
and relevant comments. Start `ticket.md` with this frontmatter, using the ticket's
exact title and tracker URL:

```yaml
---
title: "<ticket title>"
ticket: "<TICKET-ID>"
link: "<tracker URL>"
---
```

If `ai/work/<TICKET-ID>/ticket.md` already exists, read it first and ask the user
before replacing it. Do not modify the remote ticket.

Report the path created or updated.
