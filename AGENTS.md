# AGENTS.md

Instructions for AI agents working in this repository.

## What this repo is

A library of agent skills. Each skill is `skills/<skill-name>/SKILL.md` in the Agent Skills format (YAML frontmatter with `name` and `description`, then Markdown instructions). Skills must work in any agent, so never create per-tool folders or copies.

## When adding or editing a skill

- Start from `templates/SKILL_TEMPLATE.md` and follow `docs/writing-great-skills.md`.
- `name` must match the folder name: lowercase letters, numbers and dashes.
- `description` must say what the skill does and when to use it ("Use when...").
- Add or update the skill's row in the **Skills** table in `README.md`.
- Do not change other skills in the same pull request.

## Commits and pull requests

- Split work into small commits, one logical change each.
- Do not add `Co-Authored-By` or other attribution trailers to commits.
- Link the issue in the pull request with `Closes #<number>`.
