# CONTEXT.md Format

## Structure

```
# {Context Name}

{One or two sentence description of what this context is and why it exists.}

## Language

**{Term}**:
{One or two sentence definition. What it IS, not what it does.}
_Avoid_: {synonyms to reject}
```

## Rules

- Be opinionated. When multiple words exist for the same concept, pick the best one and list the others under _Avoid_.
- Keep definitions tight. One or two sentences max.
- Only include terms specific to this context. General programming concepts don't belong. Ask: is this unique to this project's domain? If not, leave it out.
- Group terms under subheadings when natural clusters emerge. A flat list is fine when everything belongs to one cohesive area.
- Reference other contexts when a term crosses a boundary. A path reference is enough: "See `docs/{context}/CONTEXT.md`".

## Single vs multi-context repos

Single context: One `CONTEXT.md` at the repo root.

Multiple contexts: A `CONTEXT-MAP.md` at the repo root lists every context, where it lives, and how contexts relate to each other:

```
# Context Map

## Contexts

- [{Context Name}](./docs/{path}/CONTEXT.md) — {one line description}
- [{Context Name}](./docs/{path}/CONTEXT.md) — {one line description}

## Relationships

- **{Context A} → {Context B}**: {how they interact, what flows between them}
- **{Context A} ↔ {Context B}**: {when the relationship is bidirectional}
```

Contexts can be nested to any depth. The path in `CONTEXT-MAP.md` is the source of truth for where each context lives.

The skill infers which structure applies:

- If `CONTEXT-MAP.md` exists, read it first to find all contexts and their relationships
- If only a root `CONTEXT.md` exists, single context
- If neither exists, create a root `CONTEXT.md` lazily when the first term is resolved

When multiple contexts exist, infer which one the current topic relates to. If unclear, ask.

When a new context is added during a session, add it to `CONTEXT-MAP`.md before creating its `CONTEXT.md`.
