# Repository guidance

## Purpose

This repository is a single custom plugin containing development, work, and personal skills. Claude Code/Cowork and Codex are the primary targets. The project is inspired by Matt Pocock's skills and AI Hero, but it is not a mirror of either catalogue.

## Structure

- Put each skill in `skills/<skill-name>/SKILL.md`.
- Treat `WORKFLOWS.md` as the work-in-progress workflow and naming map. Do not assume every link it describes is implemented.
- Treat `project-understanding` as an internal supporting skill used by `catch-me-up` and `grill-with-docs`.
- Leave `shared/` and the duplicated `project-understanding` format files in place until their intended relationship is reviewed.

## Working agreements

- Preserve the repository's terminology and custom workflow boundaries. Do not force a one-to-one copy of another skill catalogue.
- Remember that not every skill is a programming skill.
- Use tool-neutral language. Keep issue-tracker integrations optional and tracker-agnostic unless a task explicitly targets one service.
- Keep required skill resources inside the plugin. Clearly label external services and tools as optional dependencies.
- Keep a user-facing skill's directory name and frontmatter `name` aligned.
- Require explicit human approval before destructive actions, publishing, or changes to external systems.
- Do not perform pending renames from `WORKFLOWS.md` independently. Once a rename is confirmed, update its directory, frontmatter, manifests, references, and documentation together.
- Use this `AGENTS.md` as the repository instruction file for Claude and Codex. Do not add a `CLAUDE.md` import adapter.
- When assessing the repository, distinguish implemented behavior from partial work, plans, and inference.
- Do not install dependencies solely to run validation without the user's approval.
