# AI Skills

Reusable skills for AI coding agents, made by and for SLIIT Women in FOSS.

A skill is a folder with one `SKILL.md` file that tells an agent what a task is, when to do it, and exactly how. Skills here follow the open [Agent Skills](https://agentskills.io) format, so the same skill works in Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, Antigravity, OpenCode and any other agent that reads `SKILL.md`.

---

## Skills

| Skill | What it does |
|---|---|
| [`grill-before-coding`](skills/grill-before-coding/SKILL.md) | Clarifies requirements, edge cases, files, and done criteria with focused questions before coding |
| [`issue-to-pr`](skills/issue-to-pr/SKILL.md) | Turns a clear issue into a branch, small commits, and a pull request description |
| [`summarize-meeting`](skills/summarize-meeting/SKILL.md) | Turns meeting notes into a summary with decisions, action items, and open questions |
| [`write-unit-tests`](skills/write-unit-tests/SKILL.md) | Adds focused unit tests for existing code using the project's current test setup |
| [`add-past-event`](skills/add-past-event/SKILL.md) | Adds a finished event or new poster to the sliitwif Past Events section and prepares a pull request |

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
