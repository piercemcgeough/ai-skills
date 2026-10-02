# When to Use Which Skill

## The usual flow (pre-defined Jira ticket)

1. `/pick-up <ticket>` — claim the ticket, transition to In Development
2. `/to-issues` — if the ticket is large enough to slice, break it into phased vertical slices in a local markdown file
3. Build

That's it for most work. The skills below are for when you're *defining* work, not executing it.

---

## Defining work from scratch

### You have a vague idea and need to think it through

| Situation | Skill |
|---|---|
| One session, no existing project docs | `/grill` |
| Project has existing docs (CONTEXT.md, ADRs, glossary) | `/grill-with-docs` |
| Too foggy for one session — needs research, prototypes, or multiple people involved | `/wayfinder` |

### You have a plan and need to formalise it

`/to-prd` — turns a conversation, notes, or grilling output into a structured PRD (problem statement, solution, user stories, implementation decisions, out of scope).

### You have a PRD and need tickets

`/to-issues` — slices the PRD into phased, independently-grabbable implementation issues, written to a local markdown file.

---

## Decision tree

```
Do you have a Jira ticket?
├── Yes → /pick-up, then /to-issues if it's large
└── No → is the destination clear?
    ├── Yes, needs one session to plan → /grill or /grill-with-docs
    ├── Yes, but too big/foggy for one session → /wayfinder
    └── Have a plan already → /to-prd → /to-issues
```

---

## Wayfinder vs the grill skills

Wayfinder is for work where the fog is too thick to clear in one sitting — there are unknown unknowns, decisions depend on research or prototypes, or multiple people need to collaborate on the planning over time. It lives on the issue tracker as a persistent map.

The grill skills are for clearing fog in a single session and moving on.

If someone else has already done the planning and handed you a ticket, skip all of this.
