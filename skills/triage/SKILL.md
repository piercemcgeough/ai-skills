---
name: triage
description: Size an existing ticket or bug report and route it - quick fix now, or bigger work needing a grill and plan, or push back. Use when the user runs /triage <ticket-id>, says "triage this", "is this a quick fix", "size this ticket", or pastes a ticket/bug report and asks what to do with it.
---

# Triage a ticket

Decide ONE of three routes for an existing ticket. Do not fix anything.
Do not create issues. Recommend, show evidence, then WAIT for the user.

## Step 0 — Warm up (only if cold)

If this session already holds project context (work done, handoff or
findings read, recent state discussed), SKIP this step — do not re-fetch
knowledge already in context.
If the session is cold: run the catch-me-up skill to load recent project
state. If catch-me-up is unavailable, read directly: handoff.md,
findings/ and plans/ (latest entries), and `git log --oneline -20` plus
current branch state.
Purpose: verdicts must account for what is in flight, not just what the
code says today.

## Step 1 — Get the ticket

- If given an ID (e.g. JIRA-ABC): fetch it via `acli` if installed, else
  Atlassian MCP tools if enabled this session.
- If neither is available, ask the user to paste the ticket text.
- Never guess or invent ticket content. No ticket, no triage.
- If the ticket plus comments is long (roughly >50 lines), do not read it
  raw here: dispatch the doc-summariser agent to condense it, and work
  from the brief. Note the ticket's CREATED date either way.

## Step 2 — Investigate (dispatch the researcher agent — haiku)

Send the researcher these four questions, ticket text attached:
1. CLAIM CHECK: does the reported behaviour hold up in the code? Find the
   code path that would produce it. Verified / unverified / contradicted.
2. REDUNDANCY: does this already exist? Search by CONCEPT, not the
   ticket's wording (the reporter may not know our terms).
3. LOCATION: which files own this behaviour? Include the tests that
   cover that area.
4. BLAST RADIUS: how many files would a fix plausibly touch, and does
   the area involve interfaces, schemas, auth, migrations, or shared
   utilities?
5. RECENCY: run `git log --oneline --since=<ticket created date>` on the
   located files. List any commits touching that area after the ticket
   was filed — the claim may be stale or already fixed.

## Step 3 — Classify

**quick-fix** — ALL of: root cause located; fix plausibly ≤3 files; no
change to interfaces, schemas, auth, or data migrations; existing tests
cover the area; easily reversible.

**needs-grill** — ANY of: root cause unclear; cross-cutting; touches
interfaces/schemas/auth/migrations; multiple valid approaches; expensive
to reverse; ticket describes a symptom, not a cause.

**push-back** — ANY of: already implemented (say where); claim could not
be verified or is contradicted by the code; ticket lacks the info needed
to investigate (draft the exact questions to send back).

Tie-break rule: if torn between quick-fix and needs-grill, choose
needs-grill. A grill is cheaper than un-bodging a bad quick fix.

In-flight rule: if step 0 shows the affected area is under active change
(open branch, current plan, recent handoff), bias toward needs-grill and
say who/what it must coordinate with.

## Step 4 — Report and wait

Report IN CHAT (no file yet) using exactly this shape:

VERDICT: quick-fix | needs-grill | push-back — one sentence why
CLAIM: verified / unverified / contradicted — file:line proof
REDUNDANCY: already exists at <where> / searched <concepts>, not found
RECENCY: commits since filing + in-flight work touching the area, or none
BLAST RADIUS: <n> files; sensitive areas <list or none>; tests <state>

Then stop and ask: "Agree with <verdict>, or override?"

## Step 5 — Act on the user's call

- quick-fix → output a ready-to-run implementation prompt (named outputs,
  files to touch, definition of done with exact test/lint commands).
  Run on sonnet. Only start if the user says go.
- needs-grill → NOW write the report to findings/triage-<ticket-id>.md
  (it must survive the /clear), then tell the user: switch to opus
  (`/model opus`), start the grill with that file as opening context.
- push-back → draft the ticket comment (what was found, where it already
  lives, or the questions for the reporter). The user posts it, or post
  via acli/MCP only if the user says to.
