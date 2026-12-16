# Writing Great Skills

A short guide to writing skills that are easy to follow.

---

## The Basic Idea

A skill answers three questions, in this order:

| Question | Section |
|---|---|
| What is this? | What This Skill Does |
| Should I use it now? | When to Use It |
| How do I do it? | How to Do It (Step-by-Step) |

Keep the first two separate from the steps. A reader should be able to decide whether a skill fits without reading the steps.

---

## The Description Matters Most

An agent sees only the `name` and `description` of every installed skill. It reads the rest of `SKILL.md` only after it decides the skill fits. So the description must say both what the skill does and when to use it, in words a person would actually type.

| Weak | Strong |
|---|---|
| `Helps with meetings.` | `Turn meeting notes or a transcript into a summary with decisions, action items, and open questions. Use when someone shares raw meeting notes and wants a recap.` |

---

## Do

- Write for any agent. Do not assume one tool's commands or features unless the step says so.
- Start each step with an action word: "Create a folder", not "A folder should be created".
- Give each step a check, so you know it worked.
- Say when to stop and ask a person.
- Include one real example.
- Put long reference material in extra files next to `SKILL.md` (for example `references/`) and link to them, so the main file stays short.

## Do Not

- Put "when to use it" conditions inside the steps.
- Rely on tools the project does not already use.
- Hide risky actions, like deleting or publishing, without a rule about them.
- Make one skill do several unrelated jobs. Split it instead.

---

## Size Guide

| Section | Aim for |
|---|---|
| What This Skill Does | 2 to 4 sentences |
| When to Use It | 2 to 5 points each |
| Steps | 3 to 8 steps |
| Rules | 2 to 6 rows |
| Example | 1 full example |

---

## Before You Share It

- The folder name matches the `name` at the top of the file.
- The `description` says what it does and when to use it.
- Every step has a check.
- The rules cover anything that cannot be undone.
- The example matches the steps.
- The skill is listed in the **Skills** table in the main `README.md`.
- You have tried it in at least one agent.
