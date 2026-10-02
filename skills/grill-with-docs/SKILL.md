---
name: grill-with-docs
description: Extend the grill workflow by challenging a plan against the existing domain model, sharpening terminology, and updating CONTEXT.md, GUIDE.md, ADRs, or CONTEXT-MAP.md as decisions crystallise. Use when stress-testing a plan against a project's existing language and documented decisions.
---

## What to do

Use the `grill` workflow as the core interview process, including its one-question-at-a-time cadence and recommendation for each question. Add the domain-awareness and documentation behaviour below.

If a question can be answered by exploring the codebase, explore the codebase instead.

## Domain awareness

Before asking any questions, read existing documentation:

1. Check for `CONTEXT-MAP.md` at the root — if it exists, read it to find all contexts and their relationships
2. Find the `CONTEXT.md`, `GUIDE.md`, and `adr/` folder relevant to the area being discussed
3. If neither exists, proceed; `project-understanding` can create documentation after the first relevant finding is confirmed

Docs take priority over code. Only read the code if the docs do not answer the question.

### File structure

```
/
├── CONTEXT-MAP.md
├── src/
└── docs/
    ├── {context}/
    │   ├── CONTEXT.md
    │   ├── GUIDE.md
    │   └── adr/
    └── {context}/
        ├── CONTEXT.md
        ├── GUIDE.md
        ├── adr/
        └── {nested-context}/
            ├── CONTEXT.md
            ├── GUIDE.md
            └── adr/
```

Have `project-understanding` create files lazily, only when there is confirmed content to record.

When adding a new context, instruct `project-understanding` to add it to `CONTEXT-MAP.md` before creating its `CONTEXT.md`.

If no relevant code exists yet for a cross-reference check, note the assumption and flag it for post-implementation verification.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the existing language in `CONTEXT.md`, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'account' — do you mean the Customer or the User? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code does X, but you just said Y — which is right?"

If no relevant code exists yet, note the assumption and flag it for post-implementation verification.

### Hand off to project-understanding as decisions crystallise

When a term, behaviour, decision, or cross-context relationship is resolved, immediately hand off to `project-understanding` to write it. Do not batch these up — capture them as they happen.

Before the first documentation write, show the proposed change and obtain the user's confirmation. Treat that approval as applying only to the change or clearly defined batch that was shown.

Pass only what was just resolved in each handover:

- **Terms resolved** — for a term resolution: the term, definition, synonyms to avoid
- **Behaviours clarified** — for a behaviour or boundary: what it does, doesn't do, gotchas
- **Decisions made** — for a decision: why it was done this way, what was considered
- **Cross-context relationships** — for an integration clarification: what flows between contexts, who owns what
- **Staleness flags** — for any conflict found: what the code does vs what the docs claim

`project-understanding` owns all file writing. Do not write documentation files directly.
