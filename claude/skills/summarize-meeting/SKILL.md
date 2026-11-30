---
name: summarize-meeting
description: Turn meeting notes or a transcript into a short summary with decisions, action items, and open questions. Use when someone shares raw meeting notes and wants a clean recap.
---

# Summarize Meeting

---

## What This Skill Does

Takes raw meeting notes or a transcript and turns them into a short, structured summary. The summary lists what was decided, who will do what and by when, and what is still unresolved. It uses only what is in the notes and never adds or guesses information.

---

## When to Use It

**Use it when:**

- Someone shares meeting notes or a transcript and asks for a summary or recap.
- A team needs a list of action items and owners after a meeting.
- Someone missed a meeting and wants to catch up quickly.

**Do not use it when:**

- The person wants a full, word-for-word record. Give them the original notes instead.
- There are no notes or transcript to work from.
- The notes cover several separate meetings. Ask which one to summarize, or summarize each one separately.

**Before you start, you need:**

- The meeting notes or transcript.
- The meeting title and date, if they are not already in the notes.

---

## How to Do It (Step-by-Step)

1. **Read the notes all the way through.** Do not start writing until you have read everything once.
   Check: You can say in one sentence what the meeting was about.

2. **Pull out the decisions.** List each thing the group agreed on, in plain words.
   Check: Every decision can be traced back to a line in the notes.

3. **Pull out the action items.** For each task, note what it is, who owns it, and the due date. If the owner or date is missing, write "Not stated".
   Check: Every action item has a task, an owner, and a due date (or "Not stated").

4. **Pull out the open questions.** List anything raised but not settled.
   Check: Nothing on this list also appears under decisions.

5. **Write the summary.** Use the format in the example below: Overview, Decisions, Action Items, Open Questions. Keep the overview to two or three sentences.
   Check: The whole summary can be read in under a minute.

6. **Review against the notes.** Read the notes again and compare them with your summary.
   Check: Nothing important is missing, and nothing in the summary is absent from the notes.

**Done when:**

- The summary has all four sections.
- Every action item has an owner and a due date, or is marked "Not stated".
- The summary has been shared with the person who asked.

---

## Rules

| Always | Never |
|---|---|
| Use only information from the notes | Invent owners, dates, or decisions |
| Write "Not stated" when something is missing | Guess what someone meant |
| Use people's names as written in the notes | Include private or sensitive remarks that are not needed for the recap |
| Keep the summary short and scannable | Copy long passages from the notes |

**Stop and ask if:** the notes are unclear about whether something was decided, two parts of the notes contradict each other, or the notes include sensitive information and it is not clear who will read the summary.

---

## Example

**Input:**

```text
Weekly product sync - Nov 28
Attendees: Priya, Sam, Lee

- Priya: launch date for the new dashboard? Sam says Dec 9 works if QA is done.
- Agreed: launch Dec 9.
- Lee will finish the QA checklist by Dec 4.
- Sam to update the help page before launch.
- Do we need a beta group first? Nobody sure, revisit next week.
```

**Steps taken:**

1. Read the notes: a weekly sync about launching the new dashboard.
2. Decision: launch on Dec 9.
3. Action items: Lee owns the QA checklist (Dec 4); Sam owns the help page update (no date given, so "Not stated").
4. Open question: whether to run a beta group first.
5. Wrote the summary in the four-section format.
6. Compared it with the notes; nothing missing or added.

**Result:**

```markdown
## Weekly Product Sync - Nov 28

**Overview:** The team agreed on a launch date for the new dashboard and assigned the remaining prep work.

**Decisions**
- Launch the new dashboard on Dec 9.

**Action Items**
| Task | Owner | Due |
|---|---|---|
| Finish the QA checklist | Lee | Dec 4 |
| Update the help page | Sam | Not stated |

**Open Questions**
- Should there be a beta group before launch? To revisit next week.
```
