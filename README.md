# taiga-ui-developer

A [Claude Code](https://claude.ai/code) skill for building Angular applications with the [Taiga UI](https://taiga-ui.dev/) component library.

## What it does

When activated, the skill gives Claude access to a structured reference of Taiga UI components, directives, pipes, and utilities — including correct imports, API surfaces, and usage examples. This prevents the most common mistakes (wrong package imports, missing `OnPush`, native `Date` instead of CDK types).

## Structure

| Path | Description |
|------|-------------|
| `SKILL.md` | Skill entrypoint — guidelines and links to references |
| `references/import-map.md` | Every `Tui*` symbol mapped to its package |
| `references/checklist.md` | Pre-generation verification checklist |
| `references/getting-started.md` | Project setup guide |
| `references/<category>.md` | Section-based index per component category |
| `references/<category>/` | One file per component with API and examples |