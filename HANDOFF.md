# AI Skills Handoff

## What this project is

This repository is one custom AI plugin containing development, work, and personal skills. Claude Code/Cowork and Codex are the primary targets.

The project is inspired by Matt Pocock's skills and AI Hero, but it deliberately uses custom names and workflow boundaries rather than mirroring either catalogue.

This document describes the current working tree. Most of the redesigned files are not committed yet, and the plugin is not currently packaged for installation.

## Current structure

- `AGENTS.md` is the canonical repository instruction file. Do not add a `CLAUDE.md` import adapter.
- `skills/<skill-name>/SKILL.md` is the canonical skill layout.
- `WORKFLOWS.md` is a work-in-progress design and naming map. It contains both newer decisions and parts of the older workflow.
- `when-to-use.md` is a short user guide, but it still describes the older Jira-first flow.
- `shared/` and the format files inside `skills/project-understanding/` are currently duplicated intentionally pending review.

There are currently 17 skills under `skills/`.

## What is already in good shape

- `skills/grill/SKILL.md` provides one-question-at-a-time planning, including a recommended answer and reason for every question.
- `skills/grill-with-docs/SKILL.md` adds domain-document checks to `grill` and delegates confirmed documentation changes to `project-understanding`.
- `skills/catch-me-up/SKILL.md` explores and explains an unfamiliar code area before handing confirmed findings to `project-understanding`.
- `skills/project-understanding/SKILL.md` is the internal owner of writes to living project documentation.
- `skills/notify-for-review/SKILL.md` produces a custom, copy-ready message containing source-ticket and pull-request links. It does not send the message or change external state.
- `skills/karpathy-guidelines/SKILL.md` is provisionally a callable skill for cautious, simple, surgical, and verifiable coding work.

Here, "in good shape" means the written skill instructions are substantially coherent. It does not mean the complete plugin has been installed or exercised end to end.

## Intended development flow

The repository currently contains two generations of the development workflow:

1. An older Jira-first implementation in `pick-up`, `triage`, `to-issues`, `create-a-pr`, `when-to-use.md`, and the lower portion of `WORKFLOWS.md`.
2. A newer local-first, tracker-neutral direction near the top of `WORKFLOWS.md`.

The newer direction is the intended basis for the redesign.

### New work

```text
grill OR grill-with-docs
    -> to-spec
    -> to-tickets
    -> select a local implementation ticket
    -> implement
```

`to-spec` and `to-tickets` are planned names. Their current files are still `skills/to-prd/SKILL.md` and `skills/to-issues/SKILL.md`.

### Existing remote work

```text
pick-up
    -> fetch the source ticket once
    -> copy it to a local work directory
    -> triage from the local copy
    -> user accepts or overrides the route
    -> claim or transition the remote ticket if proceeding
    -> implement
```

The remote tracker may be Jira, GitHub Issues, or another system. Tracker integrations should remain optional.

### Review and shipping

```text
implementation
    -> full-review
       -> work-review
       -> code-standards-review
       -> combine overlapping findings
    -> authorised fixes
    -> create-a-pr
    -> at most two GitHub Copilot feedback cycles
    -> notify-for-review
```

The planned review skills do not exist yet. Each review should use a fresh reviewer context and report findings without applying fixes unless the user separately authorises them.

`work-review` checks the implementation against the selected local ticket and its acceptance criteria. `code-standards-review` reviews the branch against repository code standards without depending on the original ticket conversation. `full-review` runs them in that order and reports the same underlying problem only once.

## Proposed local work model

The current recommendation, still awaiting final confirmation, is:

```text
ai/work/<work-id>/
├── ticket.md
├── spec.md
├── triage.md
└── issues/
    ├── 01-first-slice.md
    └── 02-dependent-slice.md
```

- Use a remote ticket ID as `<work-id>` when one exists and a feature slug for locally originated work.
- `ticket.md` is the singular local copy of an incoming parent or source ticket. It is optional for work that did not begin in a remote tracker.
- `spec.md` contains formalised planning when needed.
- `triage.md` records a durable triage decision when triage was required.
- `issues/<NN>-<slug>.md` contains one actionable local implementation ticket per file, numbered in dependency order with blockers first.
- Each issue's `Blocked by` field identifies its dependencies.
- The planned `to-tickets` skill creates these local issue files by default.
- When explicitly requested and supported, `to-tickets` may also publish tickets to Jira, GitHub Issues, or another tracker and record the remote IDs and URLs locally.

The exact directory and file contract has not yet been confirmed.

## Important unfinished work

### `to-prd` / planned `to-spec`

- Its description promises issue-tracker publication, but the body defines no publication process.
- It says not to interview the user, then asks the user to confirm modules and testing decisions.
- Its final name and exact boundary remain under review.

### `to-issues` / planned `to-tickets`

- It currently creates one combined `issues.md` file.
- The intended design creates one Markdown file per implementation ticket.
- It currently assumes Jira more strongly than the intended tracker-neutral design.
- Optional remote publication has not been designed in detail.

### `pick-up`

- It is currently tied to Jira and `acli`.
- It transitions and assigns a ticket before triage.
- It does not create the planned local `ticket.md`.
- It passes only a ticket ID to `triage`, which causes another remote fetch.
- Its eventual boundary between selecting, importing, claiming, and transitioning work remains to be settled.

### `triage`

- Its core `quick-fix`, `needs-grill`, and `push-back` classification is useful.
- It currently fetches remotely instead of reading a canonical local ticket.
- It references missing `doc-summariser` and `researcher` agents.
- It hard-codes Claude model names, which is not portable to Codex.
- It uses `catch-me-up` as a work-state warm-up even though `catch-me-up` is an onboarding and documentation workflow.
- Its durable output path does not align with the planned local work directory.

### Review skills

The following are described in `WORKFLOWS.md` but do not yet exist:

- `skills/work-review/SKILL.md`
- `skills/code-standards-review/SKILL.md`
- `skills/full-review/SKILL.md`

### `create-a-pr`

- It assumes a `develop` base branch.
- It assumes a ticket ID in the branch name.
- It uses old `requirements.md` paths rather than the planned local work files.
- It contains Jira- and GolfNow-specific behavior.
- It may push before showing its preview and obtaining confirmation.
- It requests one Copilot review but does not implement the agreed fix, pushback, push, and re-review loop.
- The PR URL is not persisted anywhere for `notify-for-review` to consume later.

### `wayfinder`

Wayfinder is intended for large, foggy work that cannot be resolved in one session. Its useful concepts include the destination, map, decision tickets, frontier, fog of war, and one decision per session.

It is not currently self-contained. It references missing `/setup-matt-pocock-skills`, `/research`, `/prototype`, and `/domain-modeling` capabilities and does not define its promised local-Markdown tracker fallback.

Wayfinder decision tickets should remain distinct from the implementation tickets produced by `to-tickets`. Wayfinder is deliberately deferred for a deeper review.

### Project documentation

- `project-understanding` says the first context should create `CONTEXT-MAP.md` and use `docs/<context>/`.
- Its `CONTEXT-FORMAT.md` says a single-context repository should begin with a root `CONTEXT.md`.
- The format files under `shared/` are byte-identical to those inside `skills/project-understanding/`.
- The intended canonical copy and single-context rule remain unresolved.

## Personal and specialised skills

### KBI

The KBI agenda, minutes, and letter skills are detailed but depend on private templates, mounted Google Drive resources, Cowork-specific capabilities, DOCX helpers, and missing attendance/action-point scripts.

Those dependencies exist elsewhere or on another machine and are deliberately deferred. Do not remove or redesign the KBI skills merely because this repository is not currently self-contained.

### Music maintenance

`flac-to-mp3` and `usb-music-maintenance` are macOS-specific personal skills. They contain destructive filesystem operations and need a later safety review before relying on them broadly.

## Distribution state

The current tree is not installable as a normal plugin:

- The historical `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` are deleted in the working tree.
- No portable root `plugin.json` exists.
- No Codex, Cursor, or GitHub Copilot marketplace catalog exists.
- `README.md` is only a heading.
- There is no version, tag, changelog, licence, package configuration, installation script, or publishing script.

Do not restore the historical manifests verbatim. They point to the old root-level skill locations and mix plugin and marketplace concepts.

The likely eventual one-plugin distribution is:

```text
plugin.json
skills/
.claude-plugin/plugin.json
```

- Root `plugin.json` would be the portable Agent Plugins 1.0 source of truth for Codex, Cursor, and GitHub Copilot.
- `.claude-plugin/plugin.json` would be a thin Claude-native compatibility manifest.
- Any host-specific marketplace catalogs would point to this same plugin rather than duplicate its skills.

Plugin identity, manifests, publishing, installation, and runtime verification should remain deferred until the workflow and final names are settled.

## Repository state

The current branch is `master`, tracking `origin/master`.

The redesigned repository exists mainly as uncommitted working-tree content:

- `AGENTS.md`, `HANDOFF.md`, `WORKFLOWS.md`, `when-to-use.md`, `shared/`, and `skills/` are untracked at the time of this handoff.
- The former root-level skill files and old Claude manifests are tracked deletions.
- Git history contains only the original small skill set and WIP manifest experiments.

## Most important files for the next assistant

- `AGENTS.md`
- `HANDOFF.md`
- `WORKFLOWS.md`
- `when-to-use.md`
- `skills/grill/SKILL.md`
- `skills/grill-with-docs/SKILL.md`
- `skills/catch-me-up/SKILL.md`
- `skills/project-understanding/SKILL.md`
- `skills/project-understanding/CONTEXT-FORMAT.md`
- `skills/pick-up/SKILL.md`
- `skills/triage/SKILL.md`
- `skills/to-prd/SKILL.md`
- `skills/to-issues/SKILL.md`
- `skills/create-a-pr/SKILL.md`
- `skills/notify-for-review/SKILL.md`
- `skills/wayfinder/SKILL.md`

## Working constraints

- Preserve the repository's terminology and custom workflow boundaries.
- Do not force a one-to-one migration from Matt Pocock's catalogue.
- Keep tracker integrations optional and tracker-neutral.
- Keep required skill resources inside the plugin where practical; clearly label genuinely external dependencies.
- Require explicit human approval before destructive actions, publishing, or changing external systems.
- Do not perform pending renames independently. Update directories, frontmatter, manifests, references, and documentation together after a rename is confirmed.
- Treat implemented instructions, planned behavior, inferences, and unknowns as separate categories.
- Do not begin packaging or runtime testing until the workflow review is complete.
