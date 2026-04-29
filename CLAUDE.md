# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Claude Code **skill** (`taiga-ui-developer`) — a knowledge base that helps developers build Angular applications with the Taiga UI component library. It is not a buildable application; there are no build, test, or lint commands.

## Repository Structure

- **SKILL.md** — Skill definition with metadata (name, trigger description) and 5 core guidelines. Contains section-organized links to all reference docs. This is the entrypoint the skill runtime loads.
- **references/** — Per-topic markdown documentation:
  - `import-map.md` — Maps every `Tui*` symbol to its package. **Most critical file** — wrong imports cause the majority of Taiga UI compilation errors.
  - `checklist.md` — Pre-generation verification checklist.
  - `getting-started.md` — Project setup (installation, TuiRoot, provideTaiga).
  - Index files (`core-components.md`, `kit-form-inputs.md`, etc.) — Section-based indexes pointing to per-component sub-files.
  - Sub-directories (`core-components/`, `kit-form-inputs/`, etc.) — One markdown file per component with API docs and usage examples.

## Architecture Decisions

**Decomposed references**: Each component has its own `.md` file inside a category subdirectory. The category-level index (e.g. `references/kit-form-inputs.md`) uses sections to organize and link to these sub-files. This keeps individual files focused and prevents the skill from loading unnecessary content.

**Section-based index format**: Index files group components into labeled sections (e.g. "Selection and Filtering", "Date and Time Inputs") rather than flat lists, so the skill can locate the right sub-file by topic.

## Editing Guidelines

- When adding a new component reference, create a sub-file in the appropriate category directory and add a link to it in the corresponding index `.md`.
- When adding a new category, create both an index file (`references/newcategory.md`) and a subdirectory (`references/newcategory/`), then add a section in `SKILL.md` pointing to the index.
- Keep `import-map.md` in sync whenever component references mention new symbols.
- Component sub-files should include: package location, description, template + TypeScript examples, and API inputs/outputs.