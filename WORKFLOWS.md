# AI Skills Workflow Map

This repo currently contains 17 skills that support different work patterns. Here are the primary workflows:

## Naming review (TODO)

| Current local skill(s) | AI Hero analogue | Status for this plugin |
|---|---|---|
| `grill` | `grilling` plus the `grill-me` alias | Complete: consolidated as the user-facing `grill` skill. |
| `grill-with-docs` | `grill-with-docs` | Confirmed: keep this user-facing name, composed from `grill` and `project-understanding`. |
| `project-understanding` | `domain-modeling` | Confirmed: keep the custom name and its broader internal documentation role. |
| `to-prd` | `to-spec` | Planned rename; confirm its final boundary during the end-to-end review. |
| `to-issues` | `to-tickets` | Candidate rename only; first account for the custom stages between planning and delivery. |
| `pick-up` and `triage` | `implement` and `triage` | Related workflow stages, not assumed to be direct renames. Review their boundaries together. |
| `create-a-pr` | Part of the ship/review flow | Keep separate pending review; creating a PR is not the same as reviewing code. |
| `notify-for-review` | Review handoff | Confirmed: keep the name, but only build a custom copy-ready message containing the source-ticket and pull-request links. Never send it or transition a ticket. |
| `karpathy-guidelines` | Coding guidance/reference | Treat as a callable skill for now. Revisit during the end-to-end workflow review whether it should instead become reference or instruction material. |
| Planned `code-standards-review` | Code-quality review | Provisional name for a fresh review of code against naming, formatting, structural, testing, and maintainability standards. |
| Planned `work-review` | Ticket-alignment review | Provisional name for reviewing completed work against its local ticket and acceptance criteria. |
| Planned `full-review` | Composite review | Provisional orchestration skill: run `work-review` first, then `code-standards-review`, and report the same underlying problem only once if both reviews find it. This is composition, not a true alias. |
| `wayfinder` | `wayfinder` | Review the existing custom implementation and missing dependencies before deciding whether its name changes. |

These are comparisons for the final review, not a one-to-one migration plan. The plugin has custom skills between stages, so preserve their actual responsibilities before settling names.

- Apply each confirmed rename atomically across its directory, `SKILL.md` frontmatter, manifests, cross-references, and workflow documentation.

## Local ticket model (provisional TODO)

The working direction is local-first, inspired by Matt Pocock's one-file-per-ticket layout. Revisit the exact names and paths during the final end-to-end review.

- Keep one ticket per Markdown file; do not combine multiple tickets into one file.
- Candidate layout: `ai/work/<ticket-id>/issues/<NN>-<slug>.md`.
- Number tickets from `01` in dependency order, with blockers first.
- Give each ticket a `Blocked by` field containing the numbers and titles of its dependencies.
- Keep the `User stories covered` concept when `to-issues` becomes `to-tickets`; do not drop it when adopting Matt Pocock's newer ticket format.
- Give each user story, requirement, or other traceable spec item a stable ID so tickets can reference it without relying on its list position.
- Maintain a coverage table in the local work artifacts with the columns `Spec item ID` and `Ticket ID(s)`. Revisit whether that table belongs in `spec.md`, a ticket index, or another local work file during the final end-to-end review.
- `to-tickets` creates local ticket files by default. When requested and available, it may also publish them to Jira, GitHub Issues, or another tracker and record the remote ID and URL locally.
- `pick-up` imports the selected remote ticket into the local working format before handing it to `triage`.
- `triage` reads the local record and chooses the next stage without fetching the same ticket again.
- This applies only to work entering the local workflow; it does not import every ticket from a remote tracker.

## Review flow (provisional TODO)

```text
full-review
    -> work-review
       Does the implementation satisfy the selected local ticket?
    -> code-standards-review
       Does the implementation meet the repository's coding standards?
    -> combine the results, reporting overlapping findings once
```

Run the work review first so missing, extra, or misunderstood work is identified before reviewing how that work was implemented. Each review should use a fresh reviewer context and report findings without applying fixes unless the user separately authorises changes.

## Pull-request feedback loop (provisional TODO)

After creating a pull request, `create-a-pr` requests GitHub Copilot as a reviewer. The current local Claude or Codex assistant owns the response loop rather than delegating changes to the Copilot cloud agent by default:

1. Preview the pull-request title, body, base branch, and planned review loop. Ask for confirmation before the first push.
2. Fetch Copilot's review findings.
3. Fix valid findings locally, run the relevant checks, commit, and push.
4. Reply to invalid findings with evidence-based pushback.
5. Ask the user about ambiguous findings or decisions that change scope.
6. Request another review when needed, stopping after at most two feedback cycles.

The initial confirmation authorises the first push, pull-request creation, and those two straightforward fix/test/push cycles. Pause earlier for ambiguous feedback, scope changes, destructive actions, a repeated unresolved finding, or an unavailable/timed-out review. Finish with a summary of any remaining items. Use an `@copilot` comment to delegate code changes to Copilot only when the user explicitly requests that delegation.

---

## 🚀 **Workflow 1: Executing Pre-Defined Work (Most Common)**

**Entry:** You have a Jira ticket

```
/pick-up <ticket>
    ↓
    └─→ /triage (called automatically by pick-up)
        ├─ QUICK-FIX: Build directly
        ├─ NEEDS-GRILL: Plan first, then build
        └─ PUSH-BACK: Send questions back to reporter
```

**Skills used:**
- `pick-up` — claim ticket, transition to In Development, then call triage
- `triage` — classify ticket as quick-fix / needs-grill / push-back
  - **quick-fix** — root cause clear, ≤3 files, no schema/auth changes, reversible
  - **needs-grill** — root cause unclear, cross-cutting, interfaces/schemas touched, or multiple valid approaches
  - **push-back** — already implemented, claim unverified, or missing info
- `to-issues` — slice large tickets into phased, independently-grabbable implementation issues (for complex quick-fixes)
- `create-a-pr` — push changes and open PR for review
- `notify-for-review` — build a custom copy-ready message containing the ticket and PR links

**Outcome:** 
- Quick-fix → build → PR
- Needs-grill → /grill → build → PR  
- Push-back → comment posted → await response

---

## 🤔 **Workflow 2: Planning & Ideation (Single Session)**

**Entry:** You have a vague idea, no existing ticket

```
Does the project have existing docs?
├─ NO: /grill
│   └─→ Interview you on every aspect
│   └─→ Resolve decision tree branches one by one
│   └─→ Output: structured summary of decisions
│
└─ YES: /grill-with-docs
    └─→ Same grilling, but ground decisions against CONTEXT.md, ADRs, glossary
    └─→ Updates docs as decisions crystallise
```

**Skills used:**
- `grill` — one-question-at-a-time interviewing to reach shared understanding
- `grill-with-docs` — grilling that stresses-tests against existing domain model & updates docs
- `project-understanding` — writes/updates CONTEXT.md, ADRs, GUIDE.md
- `karpathy-guidelines` — reference for coding practices

**Outcome:** Structured decision document (ready to formalize into PRD)

---

## 📋 **Workflow 3: Converting Ideas → Formalised Work**

**Entry:** You have decisions/grilling output; need to create tickets

```
Grilling output (decisions)
    ↓
/to-prd
    ├─→ Synthesise into structured PRD
    ├─→ Define modules, user stories
    └─→ Publish to tracker (or local file)
    ↓
/to-issues
    ├─→ Slice PRD into phased implementation issues
    ├─→ Make each issue independently grabbable
    └─→ Write to markdown file (ready for /pick-up workflow)
    ↓
/pick-up → Build
```

**Skills used:**
- `to-prd` — turn conversation context into PRD with problem, solution, user stories
- `to-issues` — break PRD into phased vertical slices

**Outcome:** Markdown issues file → tickets ready for execution

---

## 🗺️ **Workflow 4: Planning Big, Foggy Work (Multi-Session)**

**Entry:** Idea is too big/foggy for one session; needs research, prototypes, or team collaboration

```
Huge, foggy idea
    ↓
/wayfinder
    ├─→ Create map on issue tracker (wayfinder:map)
    ├─→ Chart decision tickets (child issues of map)
    ├─→ Resolve one decision at a time
    ├─→ Each session works one ticket → resolves a decision
    ├─→ Closes tickets, updates map index
    └─→ When frontier clears → map is complete, hand off to build
```

**Skills used:**
- `wayfinder` — creates shared map for multi-session planning
  - Map = index of decisions made + open decision tickets
  - Each ticket = one question, scoped to ~100K tokens
  - Frontier = open questions; blocked work lives here
  - Out of scope = ruled out; closed tickets; never graduates

**Outcome:** Completed map → frontier clear → ready for /to-prd or build

**vs. grill:**
- `grill` = clear fog in ONE session
- `wayfinder` = fog too thick for one session; plan across multiple sessions

---

## 🔄 **Workflow 5: Project Understanding & Documentation**

**Entry:** Updating living documentation (never triggered directly)

```
catch-me-up (help new person)
    └─→ /project-understanding (writes CONTEXT.md, ADRs, GUIDE.md)

grill-with-docs (planning with docs)
    └─→ /project-understanding (updates docs as decisions crystallise)
```

**Skills used:**
- `project-understanding` — owns all writes to CONTEXT.md, ADRs, GUIDE.md
- `catch-me-up` — onboard new person; calls project-understanding to document findings

**Formats shared:**
- `CONTEXT-FORMAT.md` — domain model template
- `ADR-FORMAT.md` — architectural decision record template
- `GUIDE-FORMAT.md` — implementation guide template

**Outcome:** Living documentation stays in sync with decisions

---

## 🎯 **Workflow 6: Specialised Domains**

These skills are for specific project types:

| Skill | Purpose |
|---|---|
| `usb-music-maintenance` | USB drive maintenance & audits |
| `flac-to-mp3` | Audio format conversion |
| `kbi-exec-minutes` | KBI executive meeting minutes |
| `kbi-executive-minutes-prep` | KBI meeting agenda prep |
| `kbi-letter` | KBI official letter drafting |

---

## 📊 **Quick Decision Tree**

```
Do you have a Jira ticket?
├─ YES: /pick-up <ticket>
│   └─→ /triage (automatic, routes to one of):
│       ├─ QUICK-FIX → build directly → /create-a-pr
│       ├─ NEEDS-GRILL → /grill → build → /create-a-pr
│       └─ PUSH-BACK → comment drafted → await response
│
└─ NO: Is the destination clear?
    ├─ YES + fits in one session
    │   └─→ /grill or /grill-with-docs
    │       └─→ /to-prd → /to-issues → /pick-up → build
    │
    ├─ YES + too big/foggy for one session
    │   └─→ /wayfinder (multi-session map)
    │       └─→ when frontier clear → /to-prd → /to-issues → build
    │
    └─ NO: Research needed first
        └─→ /wayfinder (create map with research decisions)
            └─→ resolve research tickets one by one
            └─→ when clear → /to-prd → /to-issues → build
```

---

## 🏗️ **Architectural Layers**

### Layer 1: Execution (What most people do)
- `pick-up` + `to-issues` + `create-a-pr` + `notify-for-review`
- Goal: Complete assigned work

### Layer 2: Planning (Single-session ideation)
- `grill` / `grill-with-docs`
- Goal: Reach shared understanding in one session

### Layer 3: Formalisation (Converting plans to work)
- `to-prd` + `to-issues`
- Goal: Turn decisions into grabbable tickets

### Layer 4: Multi-Session Planning (Fog too thick for one person)
- `wayfinder` + decision tickets
- Goal: Chart way forward across many sessions

### Layer 5: Documentation (Always passive, called by others)
- `project-understanding`
- Goal: Keep CONTEXT, ADRs, GUIDE in sync with decisions

---

## 💡 **Common Patterns**

### Pattern A: "I have an idea" → Build
```
grill (30 min)
  └─→ to-prd (synthesise to formalised spec)
  └─→ to-issues (slice into work)
  └─→ pick-up + build
```

### Pattern B: "I have a ticket" → Build
```
pick-up (auto-calls triage)
  ├─→ QUICK-FIX: build directly
  ├─→ NEEDS-GRILL: grill → build
  └─→ PUSH-BACK: comment posted
```

### Pattern C: "This is huge & foggy" → Clarity → Build
```
wayfinder (create map)
  └─→ [many sessions, each resolves one decision ticket]
  └─→ when map frontier clears
  └─→ to-prd
  └─→ to-issues
  └─→ pick-up + build
```

### Pattern D: "New team member" → Onboarding
```
catch-me-up (explore + interview)
  └─→ project-understanding (updates CONTEXT, ADRs, GUIDE)
  └─→ New person reads updated docs
```

---

## 🎬 **Getting Started**

1. **Most common:** `/pick-up <ticket>` — you're done 90% of the time
2. **Planning mode:** `/grill` — when you have a vague idea
3. **Big & foggy:** `/wayfinder` — when fog is too thick for one session
4. **Formalise decisions:** `/to-prd` → `/to-issues` — convert planning to work
