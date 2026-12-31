# AI Skills

Reusable skills for AI coding agents, made by and for SLIIT Women in FOSS.

A skill is a folder with one `SKILL.md` file that tells an agent what a task is, when to do it, and exactly how. Skills here follow the open [Agent Skills](https://agentskills.io) format, so the same skill works in Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, Antigravity, OpenCode and any other agent that reads `SKILL.md`.

---

## Skills

| Skill | What it does |
|---|---|
| [`grill-before-coding`](skills/grill-before-coding/SKILL.md) | Clarifies requirements, edge cases, files, and done criteria with focused questions before coding |
| [`issue-to-pr`](skills/issue-to-pr/SKILL.md) | Turns a clear issue into a branch, small commits, and a pull request description |
| [`split-commits`](skills/split-commits/SKILL.md) | Splits uncommitted changes or a large commit into smaller, logical commits with clear messages while protecting Git history |
| [`explain-this-repo`](skills/explain-this-repo/SKILL.md) | Gives a new contributor a short, evidence-based tour of a repository and where to start |
| [`summarize-meeting`](skills/summarize-meeting/SKILL.md) | Turns meeting notes into a summary with decisions, action items, and open questions |
| [`write-unit-tests`](skills/write-unit-tests/SKILL.md) | Adds focused unit tests for existing code using the project's current test setup |
| [`add-past-event`](skills/add-past-event/SKILL.md) | Adds a finished event or new poster to the sliitwif Past Events section and prepares a pull request |
| [`release-notes`](skills/release-notes/SKILL.md) | Writes plain-language release notes from merged pull requests and credits contributors |
| [`good-first-issue-writer`](skills/good-first-issue-writer/SKILL.md) | Turns a rough idea or bug note into a beginner-friendly GitHub issue with verified file paths and hints |
| [`secrets-and-security-check`](skills/secrets-and-security-check/SKILL.md) | Checks staged changes or a branch for exposed secrets, risky dependencies, and unsafe patterns before pushing |

Want a skill that is not here yet? Check the [open skill requests](https://github.com/sliitwomeninfoss/ai-skills/issues?q=is%3Aissue+is%3Aopen+label%3Askill-request) or open a new one.

---

## Install

**With the skills CLI (any agent):**

```bash
# all skills, into the current project
npx skills add sliitwomeninfoss/ai-skills

# just one skill
npx skills add sliitwomeninfoss/ai-skills --skill issue-to-pr
```

The CLI detects which agents you have installed and puts the skills where each one looks for them.

**By hand:** copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/` for Claude Code. Check your agent's docs for where it reads skills from.

---

## Folder Structure

```text
ai-skills/
├── README.md
├── CONTRIBUTING.md
├── AGENTS.md              instructions for agents working on this repo
├── skills/                one folder per skill
│   └── <skill-name>/
│       └── SKILL.md
├── templates/
│   └── SKILL_TEMPLATE.md  the starting point for every new skill
└── docs/
    └── writing-great-skills.md
```

---

## Contributing

Pick an issue labelled [`skill-request`](https://github.com/sliitwomeninfoss/ai-skills/issues?q=is%3Aissue+is%3Aopen+label%3Askill-request), or propose your own. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the steps.
