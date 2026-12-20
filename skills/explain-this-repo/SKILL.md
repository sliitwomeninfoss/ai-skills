---
name: explain-this-repo
description: Give a new contributor a short, evidence-based tour of a repository, including its purpose, layout, setup and run commands, tests, key code, and a first task. Use when someone asks how a repository works, where to start, or is preparing to contribute.
---

# Explain This Repository

---

## What This Skill Does

Creates a concise onboarding guide for someone new to a codebase. It explains what the project does, where its main parts live, how to get started and run its checks, and suggests a small first contribution based on what is actually in the repository.

## When to Use It

**Use it when:**

- Someone asks how a repository works or where to start contributing.
- A new contributor is preparing to join a project or an onboarding session.

**Do not use it when:**

- Someone asks for a detailed architecture review or a change to the code itself.
- The repository is unavailable or there is not enough evidence to describe it accurately.

**Before you start, you need:**

- Access to the repository files.
- The contributor's question or any focus area they have specified.

## How to Do It (Step-by-Step)

1. **Establish the project context.** Read the root README and relevant overview or contributing docs. Check the top-level folders and identify the project's purpose and audience from those sources.
   Check: You can summarize the project in a sentence and point to the files that support it.

2. **Map the codebase.** Inspect the directory structure and follow the main entry points or representative files to identify where the important features, configuration, content, and tests live. Include only folders useful to a new contributor.
   Check: Each part of the map is backed by a real path and a brief explanation.

3. **Verify setup and commands.** Find the project's manifest and documented setup instructions. Check scripts in `package.json` or the equivalent (such as `pyproject.toml`, `Cargo.toml`, or a `Makefile`) before reporting install, run, or test commands. Include prerequisites and distinguish documented commands from commands verified in the manifest. Never guess.
   Check: Every command is present in project documentation or a manifest; if commands are missing or unclear, say so instead of inventing them.

4. **Choose a first task.** Look for a small, low-risk improvement grounded in the codebase, such as a documentation correction or a focused test. If the repository exposes good-first-issue guidance or issue links, point to them only when verified; do not claim an issue exists without checking.
   Check: The suggestion is specific, approachable, and does not require unverified assumptions.

5. **Write the tour.** Present the result in a short, skimmable format: project purpose, folder map, setup/run/test commands, main code locations, and one first task. Link to relevant files with repository-relative paths and keep code excerpts out unless essential.
   Check: A newcomer can tell where to begin without reading a large code dump.

**Done when:**

- The guide covers the project's purpose, layout, getting started, checks, key code, and a first contribution.
- Every project-specific statement and command is supported by repository evidence.

## Rules

| Always | Never |
|---|---|
| Verify commands against project docs and manifests. | Guess commands, file roles, or project behavior. |
| Keep the tour concise and link to source files. | Paste large chunks of code or list every directory. |
| Say when important information is missing or uncertain. | Present a suggestion as an existing issue unless verified. |

**Stop and ask if:** the repository cannot be inspected, or required setup and test instructions cannot be determined and the user needs exact steps.

## Example

**Input:**

```text
Explain this repo to me; I just joined and want to make my first contribution.
```

**Steps taken:**

1. Read the README and contribution guide to learn the project's purpose and conventions.
2. Inspected the app folders, entry points, and tests to map the main code.
3. Confirmed the setup instructions in the README and checked the `dev` and `test` scripts in `package.json`.
4. Looked for a verified first-issue guide and identified a small documentation improvement as an alternative.

**Result:**

```markdown
## What this project does
This Next.js app publishes a blog; the README describes its audience and purpose.

## Where to look
- `app/`: routes and pages
- `components/`: reusable UI
- `content/`: blog posts, loaded by `app/blog`
- `tests/`: automated checks

## Get started
Run `npm install` as documented in the README, then `npm run dev` and `npm test` using the scripts in `package.json`.

## Try first
Try a small documentation improvement, or choose an item from the verified good-first-issue list.
```
