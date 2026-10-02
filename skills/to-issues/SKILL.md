---
name: to-issues
description: Break an existing Jira ticket, plan, spec, PRD, or project brief into phased, independently-grabbable implementation issues using tracer-bullet vertical slices. Use when the user wants to convert planned work into a structured project-local issues file, create implementation-ready tasks, or break down a parent Jira ticket into solo-executable work across different projects. The output should be a local markdown issues file, not new Jira tickets.
---

# To Issues

Break an existing Jira ticket, plan, spec, PRD, or project brief into phased implementation issues using vertical slices.

The source Jira ticket should already exist. This flow does not create, close, comment on, or modify Jira tickets unless the user explicitly asks. Instead, create a project-local markdown issues file that can guide implementation.

The output should be useful for solo implementation across different projects while still preserving enough structure for another person or agent to pick up the work later.

## Process

### 1. Gather context

Work from whatever is already available in the conversation context.

If the user provides a Jira ticket reference, URL, issue key, copied ticket body, plan, spec, PRD, or project brief, use it as the parent source of truth.

If the user provides an existing local issues file, read it before making changes so existing issue IDs, phases, completed tasks, and dependencies are preserved.

If important context is missing, ask only for the minimum information needed to produce useful implementation issues.

Do not modify the original Jira ticket.

### 2. Explore the project context

Use the available project files, documentation, existing conventions, and domain language to understand the current state of the work.

Issue titles and descriptions should use the project's own vocabulary. Respect existing architecture decisions, naming conventions, and implementation patterns in the area being touched.

If codebase exploration is available and relevant, inspect enough of the project to avoid creating generic or misleading issues.

Avoid over-specifying exact file paths unless they are clearly stable and necessary.

### 3. Draft phased vertical slices

Break the work into **phases**.

Each phase should represent a coherent implementation milestone, such as foundation, first usable path, feature expansion, hardening, migration, cleanup, or rollout.

Within each phase, create one or more **tracer bullet** issues. Each issue should be a thin vertical slice that cuts through all relevant integration layers end-to-end.

Do not create phases that are only technical layers, such as "Backend", "Frontend", or "Tests", unless the source work genuinely requires that separation.

Slices may be **HITL** or **AFK**.

- **HITL** slices require human interaction, such as an architectural decision, product clarification, design review, approval, or manual review.
- **AFK** slices can be implemented, tested, and completed without human interaction.

Prefer AFK over HITL where possible.

<phase-rules>
- Each phase should have a clear outcome
- Phases should be ordered by implementation dependency
- Earlier phases should unlock later phases
- Prefer phases that produce usable progress over phases that only organize work by system layer
- Keep the number of phases small enough to remain readable
</phase-rules>

<vertical-slice-rules>
- Each slice delivers a narrow but complete path through every relevant layer
- A completed slice is demoable, testable, or verifiable on its own
- Prefer many thin slices over a few thick ones
- Avoid issues that only say "set up backend", "build UI", or "write tests" unless they are independently valuable
- Keep dependencies explicit and minimal
- Avoid creating a task that cannot be verified independently
</vertical-slice-rules>

### 4. Add implementation tasks where useful

Each issue may include a **Tasks** checklist.

Tasks should be practical implementation steps, not acceptance criteria.

Use unchecked markdown task syntax:

```markdown
- [ ] Task description
```

Completed work should later be marked as:

```markdown
- [x] Task description
```

The planning flow should create unchecked tasks only. A separate implementation flow may update tasks from `[ ]` to `[x]` as work is completed.

<task-rules>
- Tasks should be concrete enough to guide implementation
- Tasks should avoid excessive file-level micromanagement
- Tasks should not duplicate acceptance criteria
- Tasks should be ordered roughly in the sequence they should be completed
- Include testing, verification, or documentation tasks where relevant
- Omit the Tasks section only if the issue is already simple enough without it
</task-rules>

### 5. Review the proposed breakdown

Before creating or updating the final issues file, present the proposed breakdown as a numbered list grouped by phase.

For each phase, show:

- **Phase name**
- **Phase outcome**
- **Issues included**

For each issue, show:

- **ID**: local issue identifier, such as `ISSUE-001`
- **Title**: short descriptive name
- **Type**: HITL / AFK
- **Blocked by**: which other local issues, if any, must complete first
- **User stories covered**: which user stories this addresses, if the source material has them

Ask the user:

- Does the phase structure feel right?
- Does the granularity feel right? Too coarse or too fine?
- Are the dependency relationships correct?
- Should any issues be merged or split further?
- Are the correct issues marked as HITL and AFK?

Iterate until the user approves the breakdown.

### 6. Create or update the project-local issues file

After the user approves the breakdown, create or update a single markdown issues file in the project.

Use the filename and location provided by the user.

If none is provided, default to:

```text
issues.md
```

Write issues in dependency order, with blockers first.

Use stable local issue IDs:

```text
ISSUE-001
ISSUE-002
ISSUE-003
```

When updating an existing issues file:

- Preserve existing issue IDs where possible
- Do not renumber completed or in-progress issues unless the user asks
- Preserve completed task checkboxes as `[x]`
- Preserve existing notes unless they are clearly obsolete
- Add new issues after existing related issues where appropriate
- Keep dependency references accurate

### 7. Use this file structure

The final issues file should use this overall structure:

```markdown
# Implementation Issues

## Parent

JIRA-123: Short parent ticket title or source reference

## Status Legend

- [ ] Not started
- [x] Complete

## Phase 1: Short phase name

Phase outcome: Briefly describe what this phase unlocks or proves.

### ISSUE-001: Short descriptive issue title

## Type

AFK

## What to build

A concise description of this vertical slice.

Describe the end-to-end behavior and outcome, not a layer-by-layer implementation checklist.

Avoid specific file paths or code snippets unless they are necessary to preserve an important decision. If a prototype produced a snippet that captures a decision more clearly than prose can, inline only the decision-rich part and note briefly that it came from a prototype.

## Tasks

- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

None - can start immediately.

---

### ISSUE-002: Short descriptive issue title

## Type

HITL

## What to build

A concise description of this decision, review, or implementation slice.

## Tasks

- [ ] Task 1
- [ ] Task 2

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- ISSUE-001

---

## Phase 2: Short phase name

Phase outcome: Briefly describe what this phase adds after Phase 1.

### ISSUE-003: Short descriptive issue title

...
```

### 8. Use this issue template

Each issue should follow this template:

```markdown
### ISSUE-000: Short descriptive title

## Type

HITL or AFK.

## What to build

A concise description of this vertical slice.

Describe the end-to-end behavior and outcome, not a layer-by-layer implementation checklist.

Avoid specific file paths or code snippets unless they are necessary to preserve an important decision.

If a prototype produced a snippet that captures a decision more clearly than prose can, inline only the decision-rich part and note briefly that it came from a prototype.

## Tasks

- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- ISSUE-000

Or:

None - can start immediately.
```

### 9. Keep tasks and acceptance criteria distinct

Tasks describe the work to do.

Acceptance criteria describe the observable conditions that prove the issue is complete.

Good task examples:

```markdown
- [ ] Add the missing validation path for the new input state
- [ ] Update the UI copy to reflect the selected account state
- [ ] Add coverage for the empty and error states
```

Good acceptance criteria examples:

```markdown
- [ ] A user can complete the flow from start to finish with valid input
- [ ] Invalid input shows a clear error and does not submit
- [ ] The behavior is covered by automated tests or a documented manual verification path
```

Avoid acceptance criteria that are only implementation steps:

```markdown
- [ ] Create a new helper function
- [ ] Update the component
- [ ] Add a test
```

Those belong under Tasks.

### 10. Preserve the parent Jira ticket

Do not close, modify, comment on, or create Jira tickets unless the user explicitly asks.

The default output of this flow is the project-local markdown issues file only.

### 11. Completion convention

When creating issues, use unchecked tasks and acceptance criteria:

```markdown
- [ ] Task
```

When later updating progress, completed items should be marked:

```markdown
- [x] Task
```

Do not mark items complete during planning unless the user provides evidence that the work is already done.
