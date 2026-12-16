---
name: grill-before-coding
description: Clarify requirements, edge cases, target files, and success criteria through focused questions before writing code, ending with a short agreed plan. Use when a request or issue leaves room for guessing, before starting issue-to-pr, or when someone says "grill me", "ask me questions first", or "let's plan this".
---

# Grill Before Coding

---

## What This Skill Does

Reads the issue or request and inspects the relevant parts of the repository before touching any code. Asks short, focused questions—one or a few at a time—until behavior, edge cases, target files, and completion checks are clear. Finishes with a short plan for the person to approve, and never writes code while questions remain open.

---

## When to Use It

**Use it when:**

- Someone asks you to build or fix something and the details are not fully spelled out.
- You are about to start `issue-to-pr` on an issue that leaves room for guessing.
- Someone says "grill me", "ask me questions first", "let's plan this", or similar.

**Do not use it when:**

- The change is tiny and already fully specified, such as a typo fix or a one-line copy change.
- The issue already spells out the expected behavior, files to change, and how to verify it—go straight to `issue-to-pr`.
- The person only wants a quick explanation of existing code.

**Before you start, you need:**

- The issue text, prompt, or rough idea from the person.
- Read access to the repository so you can check what the code already does.

---

## How to Do It (Step-by-Step)

1. **Read the request and inspect the codebase.** Read the issue or prompt carefully, then search the repository for related files, existing patterns, and tests. Answer every question you can from the code instead of asking the person.
   Check: You can summarize how the relevant area works today and list only what the code cannot answer.

2. **List the open decisions.** Group remaining gaps into four areas: what exactly should change, edge cases and error handling, which files to touch, and how you will know it is done.
   Check: Every item on your list is genuinely undecided and cannot be read from the repo.

3. **Ask one or a few questions at a time.** Start with the decision that shapes later choices most. Offer concrete options grounded in the codebase when helpful, and wait for the answer before asking the next round.
   Check: Each turn asks only 1 to 3 clear, related questions.

4. **Follow up until no guesswork remains.** Use each reply to see if new branches or edge cases opened up, and keep asking in small rounds until every choice is settled.
   Check: You could implement the whole change without guessing any behavior, file, or error case.

5. **Share a short agreed plan.** Write a 4 to 6 line plan stating what will change, which files will be touched, edge cases handled, and how to test it. Ask the person to approve it before you edit anything.
   Check: The person confirms the plan (for example, "looks good" or "go ahead") before any code is written.

**Done when:**

- Every open question on behavior, edge cases, files, and checks has been answered.
- A short plan has been shared and approved by the person.
- No code files have been modified during the grilling session.

---

## Rules

| Always | Never |
|---|---|
| Check the codebase before asking a question | Ask things the code already answers |
| Ask one or a few related questions per turn | Dump a long wall of questions all at once |
| Cover behavior, edge cases, files, and checks | Start writing code while questions are open |
| Wait for approval on a short plan before coding | Guess unclear requirements or silent trade-offs |
| Keep the session read-only while planning | Edit files or run destructive commands mid-grilling |

**Stop and ask if:** the person's answers conflict with existing code or constraints, the request turns out to be multiple separate tasks that should be split, or a choice affects security, data loss, or public APIs.

---

## Example

**Input:**

```text
Add a dark mode toggle to the website.
```

**Steps taken:**

1. Inspected the repo: found `src/styles/theme.css` using CSS custom properties, `src/components/Header.jsx` for the top bar, and no saved theme helper yet.
2. Listed open decisions: persistence across visits, default theme behavior, toggle placement and label, and how to test it.
3. Asked round 1 (2 questions): "Should the choice be remembered across visits (for example in `localStorage`), and should it follow the user's system setting (`prefers-color-scheme`) by default?" Reply: "Yes, remember it, and follow the system setting on first visit."
4. Asked round 2 (2 questions): "Where in `Header.jsx` should the toggle go (next to nav links or far right), and should it be an icon-only button or include text?" Reply: "Far right, icon-only with an accessible label."
5. Shared the short plan below and waited for approval before writing code.

**Result:**

```markdown
## Agreed Plan
- Follow `prefers-color-scheme` on first visit and save manual overrides in `localStorage`.
- Toggle a theme class on `<html>` to switch CSS variables in `src/styles/theme.css`.
- Add an accessible icon-only toggle button on the far right of `src/components/Header.jsx`.
- Fall back to in-memory state if `localStorage` is unavailable.
- Verify with component tests (default, toggle click, saved preference) and a manual check in both modes.

Reply to approve this plan or adjust anything before I start coding.
```

---

## Credits

Inspired by the `brainstorming` skill in [obra/superpowers](https://github.com/obra/superpowers) and the `grilling` / `grill-me` skills in [mattpocock/skills](https://github.com/mattpocock/skills) (both MIT-licensed).
