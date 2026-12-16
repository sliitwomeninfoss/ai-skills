# Contributing

Every skill lives in its own folder under `skills/` and works with any AI agent. There are no per-tool folders.

---

## Add a skill

1. **Pick or open an issue.** Look for issues labelled `skill-request`, or open one with the "Skill request" template. Comment on it so others know you are working on it.
2. **Create a branch.** For example `skill/good-first-issue-writer`.
3. **Create the folder.** Make `skills/<skill-name>/` and copy [`templates/SKILL_TEMPLATE.md`](templates/SKILL_TEMPLATE.md) into it as `SKILL.md`.
4. **Fill in each section** and delete the placeholder text. Read [`docs/writing-great-skills.md`](docs/writing-great-skills.md) first.
5. **Try it.** Install your skill in at least one agent and run it on a real task. Say which agent you tested it with in your pull request.
6. **List it** in the **Skills** table in [`README.md`](README.md).
7. **Open a pull request** that says `Closes #<issue number>`.

```text
skills/
└── summarize-meeting/
    └── SKILL.md
```

A skill can include extra files next to `SKILL.md`, such as `scripts/`, `references/` or `assets/`. Link to them from `SKILL.md` with a relative path.

---

## Rules for a skill

| Item | Rule | Example |
|---|---|---|
| Folder name | lowercase words joined by dashes | `summarize-meeting/` |
| `name` in frontmatter | exactly the same as the folder name | `name: summarize-meeting` |
| `description` | what it does **and** when to use it ("Use when...") | see any skill in `skills/` |
| File name | always `SKILL.md` | `SKILL.md` |

Keep skills tool-agnostic. If a step only works in one agent, say so in that step instead of making a separate copy of the skill.

---

## Using AI to write a skill

You can, but say so in your pull request, and read every line before you submit it. You are responsible for what it says.
