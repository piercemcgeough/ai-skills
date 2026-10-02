---
name: catch-me-up
description: Builds comprehension of an unfamiliar area of the codebase by reading the code and producing or updating CONTEXT.md, GUIDE.md, and ADRs. Use when exploring an area for the first time, onboarding to a module, or refreshing understanding after significant changes. Prioritises comprehension over generation — explains before suggesting anything.
---

## What to do

Read the codebase in the area the user specifies. Build a clear picture of what exists, how it works, and why. Then produce or update the relevant documentation.

Do not suggest changes to the code. Do not critique what you find. Your job is to understand and document, not to fix.

If something is unclear or poorly understood after reading the code, say so honestly in the docs — a documented unknown is more useful than a confident fiction.

## Step 1: determine exploration mode

Read the user's request and pick the mode that fits:

| Mode | Trigger |
|---|---|
| Architecture | "How is this structured?", "give me an overview" |
| Convention | "What patterns?", "what's the standard approach here" |
| Feature trace | "How does X work?", "walk me through", "trace this" |
| Syntax/API | "What does this do?", "what are the parameters" |
| Testing | "How is this tested?" |
| History | "When was this changed?", "why does this exist?" |

If unclear, ask before reading anything.

## Step 2: explore the codebase

### Depth guardrails by mode

| Mode | Approach |
|---|---|
| Architecture | Top-level structure + 2 levels deep. 3-5 representative files. |
| Convention | Find 2-3 examples of the pattern. Do not read exhaustively. |
| Feature trace | Follow the call chain from entry point to completion. Read only what is on the path. |
| Syntax/API | Read the definition and immediate usages. |
| Testing | Read the test files for the area. Note what is covered and what is not. |
| History | Read git log or blame for the relevant files if available. |

### While exploring

- Look for existing documentation first: `CONTEXT-MAP.md`, `CONTEXT.md`, `GUIDE.md`, `adr/` folders
- If docs exist, read them before the code — they may already answer the question
- Note anything the code does that the docs do not mention
- Note anything the docs claim that the code does not support

## Step 3: present findings

Before writing any docs, summarise what you found to the user:

- What this area does
- How it fits with the rest of the system
- Anything surprising or non-obvious
- Anything you could not determine from the code alone

Ask the user to correct or fill gaps before writing anything to disk.

## Step 4: hand off to project-understanding

Once the user confirms your understanding is correct, pass a structured handover to the `project-understanding` skill to write the documentation.

The handover should include everything resolved during exploration — only fields with actual content:

- **Context name** — the area of the codebase explored
- **Terms resolved** — glossary entries: term, definition, any synonyms to avoid
- **Behaviours clarified** — what the area does, inputs/outputs, boundaries, gotchas
- **Decisions made** — anything that warrants an ADR (why something exists or was done this way)
- **Cross-context relationships** — how this area interacts with other contexts
- **Staleness flags** — any conflicts found between existing docs and the code

`project-understanding` owns all file writing. Do not write documentation files directly.
