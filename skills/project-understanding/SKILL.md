---
name: project-understanding
description: >
  Shared building block — do NOT trigger directly. Called by catch-me-up and
  grill-with-docs after findings are confirmed. Receives a structured handover
  of resolved terms, behaviours, decisions, and relationships, then writes
  or updates CONTEXT.md, GUIDE.md, ADRs, and CONTEXT-MAP.md in the project.
---

# Project Understanding

This skill owns all writing to the project's living documentation. It is never triggered by the user directly — other skills do the exploration and discussion, then hand off here when there are confirmed findings to commit.

---

## What it receives

The calling skill must pass a structured handover before deferring. It does not need every field — pass only what was resolved:

- **Context name** — the area of the codebase this covers (e.g. `booking`, `auth`, `notifications`)
- **Terms resolved** — list of glossary entries: term, definition (1-2 sentences), and any synonyms to reject
- **Behaviours clarified** — what the area does, what it receives, what it produces, what it integrates with, what it does NOT do, any gotchas
- **Decisions made** — anything that warrants an ADR: why something exists or was done a certain way rather than another
- **Cross-context relationships** — how this area interacts with other contexts, what flows between them, who owns what
- **Staleness flags** — any conflicts found between existing docs and actual code behaviour

If a field is empty, skip the corresponding file — do not create empty documents.

---

## What it does

### Step 1 — Determine file locations

Check for `CONTEXT-MAP.md` at the repo root.

- If it exists, read it to find where the relevant context's docs live
- If it does not exist and this is the first context, create `CONTEXT-MAP.md` before writing any other file
- Default doc path for a context: `docs/{context-name}/`

### Step 2 — Check for existing docs

Before writing anything:

- If `CONTEXT.md` exists for this context, read it. Note any terms already defined.
- If `GUIDE.md` exists, read it. Note any behaviours already documented.
- If `adr/` exists, scan for the highest existing ADR number.

### Step 3 — Flag staleness before overwriting

If the handover contains staleness flags — conflicts between existing docs and the code — **stop and present them to the user before writing**:

> "Before I update the docs, I found the following conflicts between the existing documentation and what the code actually does. Which is correct?"

Wait for the user to resolve each conflict before proceeding. Do not silently overwrite.

### Step 4 — Write or update CONTEXT.md

Write glossary entries only — terms and definitions specific to this context. No implementation details, no decisions, no behaviours.

Follow the format and rules in `CONTEXT-FORMAT.md`.

When updating an existing file:
- Preserve all existing terms unless they conflict with the staleness flags
- Add new terms; update definitions only where the handover explicitly supersedes them
- If a term already exists with a different definition, surface the conflict — do not silently overwrite

### Step 5 — Write or update GUIDE.md

Write behaviours, boundaries, and gotchas for this area.

Follow the format and rules in `GUIDE-FORMAT.md`.

When updating an existing file, preserve all existing sections unless the handover explicitly supersedes them.

### Step 6 — Write ADRs

For each decision in the handover, write one ADR file.

**Location:** `docs/{context}/adr/{NNNN}-{short-slug}.md`

Scan the `adr/` directory for the highest existing number and increment by one. If the directory does not exist, create it.

Follow the format and rules in `ADR-FORMAT.md`.

Write an ADR when a future reader would benefit from knowing why something exists or was done this way. If the code explains it clearly on its own, skip the ADR.

### Step 7 — Update CONTEXT-MAP.md

If the handover contains cross-context relationships, or if a new context was added:

1. Add the context to the `## Contexts` list if not already present
2. Add or update relationship entries in `## Relationships`

Follow the format in `CONTEXT-FORMAT.md` (see "Single vs multi-context repos" section).

This is the single place where "how does X work end-to-end?" can be answered without reading individual files or code. Keep it current.

---

## After writing

Tell the calling skill (or the user) what was written:

- Which files were created vs updated
- How many terms, behaviours, or decisions were committed
- Any conflicts that were surfaced and how they were resolved
- Any fields from the handover that were skipped (empty) and why
