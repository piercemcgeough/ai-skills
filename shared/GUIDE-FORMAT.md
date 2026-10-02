# GUIDE.md Format

## Purpose

`GUIDE.md` answers "how does this area work?" without the reader having to trace through code. It is the first thing an LLM or developer should read before touching an area.

## Structure

```
# {Context Name} Guide

{Two or three sentences: what this area is for and why it exists.}

## What it does

{Describe the key behaviours and responsibilities of this area. What does it handle?
Keep this to what matters — not an exhaustive list of every method.}

## Inputs and outputs

- **Receives**: {what comes in — events, HTTP requests, function calls, queue messages}
- **Produces**: {what goes out — responses, events, side effects, data written}
- **Integrates with**: {other contexts or external systems this area talks to, with paths to their docs}

## What it does NOT do

{Explicit boundaries. What a reader might assume this area handles but doesn't.
This is as important as what it does do.}

## Key behaviours to know before changing this area

{Non-obvious rules, edge cases, or constraints. Things that would surprise a
reasonable developer. If there's nothing surprising, omit this section.}

## Gotchas

{Anything that has caught people out before. Known quirks, ordering dependencies,
state assumptions. Omit if none.}
```

## Rules

- Write for someone who has never seen this code before.
- Be specific. "Handles payments" is useless. "Receives Stripe webhook events and updates order status" is useful.
- Keep it honest. If something is messy or poorly understood, say so — it's more useful than a clean fiction.
- Update it when behaviour changes. A stale GUIDE is worse than no GUIDE — it sends people in the wrong direction.
- Do not duplicate what is in `CONTEXT.md`. If a term needs defining, define it there and reference it here.
- Do not record decisions here. If a decision needs recording, that belongs in an ADR.
