# ADR Format

ADRs live in `docs/{context}/adr/` alongside their context. Each context has its own adr/ directory and its own numbering sequence starting at 0001.

Create the `adr/` directory lazily — only when the first ADR is needed.

## Purpose

An ADR answers: "why does this exist, why was it done this way, and what was considered?" It is for anything a future reader — human or LLM — would benefit from knowing that the code alone does not explain.

## Template

```
# {Short title of the decision}

{1-3 sentences: what's the context, what did we decide, and why.}
```

That's it. An ADR can be a single paragraph. The value is in recording that a decision was made and why — not in filling out sections.

## Optional sections

Only include these when they add genuine value. Most ADRs won't need them.

- Status frontmatter (proposed | accepted | deprecated | superseded by ADR-NNNN) — useful when decisions are revisited
- Considered Options — only when the rejected alternatives are worth remembering
- Consequences — only when non-obvious downstream effects need to be called out

## Numbering

Scan the relevant adr/ directory for the highest existing number and increment by one. Each context has its own independent sequence.

## When to write an ADR

Write an ADR when a future reader would benefit from knowing why something exists or why it was done this way rather than another way. Ask: does the code tell this story on its own? If not, write it down.

This includes:

- Architectural shape — overall structure, patterns, how the system is organised
- What a third-party integration is for and what it covers
- Integration patterns between contexts — how areas communicate, what they share, what they don't
- Technology choices that carry lock-in — anything that would take significant effort to swap out
- Boundary and scope decisions — what a context owns, what it references by ID only
- Deliberate deviations from the obvious path — anything a reasonable reader would assume was done differently
- Constraints not visible in the code — compliance, performance contracts, external dependencies
- Rejected alternatives when the rejection is non-obvious — stops the same suggestion surfacing again in six months

If the code explains it clearly on its own, skip the ADR.
