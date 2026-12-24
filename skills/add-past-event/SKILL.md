---
name: add-past-event
description: Add a finished event to the Past Events section of the sliitwif website, or replace an existing event's poster, and prepare a pull request. Use when someone says "add to past events" or "update the poster for <event>".
---

# Add Past Event

---

## What This Skill Does

Takes the details of an event that has happened (name, date, short description, poster or photo, and speaker name) and adds it to the Past Events section of the sliitwif website, following how existing events were added. It can also replace the poster of an existing event. The result is a branch with one commit, a pull request description, and a screenshot of the new event card.

---

## When to Use It

**Use it when:**

- Someone asks to add a finished event to Past Events.
- Someone asks to update the poster for an event already listed.

**Do not use it when:**

- The event has not happened yet. That belongs in `Upcoming_Events`.
- The item is a webinar recording. That belongs in `Webinars.json`.
- The request changes how the cards look or behave. That is a code change, not a content change.

**Before you start, you need:**

- The event title, exact date (day, month and year), speaker name and a short description.
- The poster or photo as an image file.
- A forked and locally cloned copy of `sliitwomeninfoss/sliitwif`

---

## How to Do It (Step-by-Step)

1. **Check the details.** Compare the details with the text on the poster. If anything required is missing, unclear or does not match, or the poster is missing, stop and ask. Do not guess. When only updating a poster, you need just the event title and the new image; check that both match the existing entry.
   Check: Every detail you were given has been checked, and any problem has been resolved with the person.

2. **Start a branch from the latest main.** Fetch `sliitwomeninfoss/sliitwif` (usually the `upstream` remote) and create a branch from its `main`, such as `feat/past-event-hidden-cost-of-ai`. Read `src/app/events/Events.json` and recent commits that touched it, in case the format has changed.
   Check: The new branch starts at the latest `main`, and the event is not already listed (when adding) or you have found its entry (when updating).

3. **Prepare the image.** Save it in `public/assets/events/`, named after a short form of the title, for example `Hidden Cost of AI.jpeg`. Leave out characters such as `/ : ?`. Use JPEG (`.jpg` or `.jpeg`). If it is wider than 1080 px, scale it down to 1080 px wide, keeping the aspect ratio (recent posters are 1080×1350 or 1024×1280). Never stretch, crop or upscale. Use an image tool already on the machine.
   Check: The file opens, its text is readable, and its width and size are within the limits.

4. **Edit the data.** Add the entry to the `Events` array, which is ordered newest first, at the position its date belongs. When updating a poster, replace the image and change the `image` path only if the file name changes.
   Check: The file is valid JSON, the `image` path matches the file name exactly (including capitals and spaces), and the diff shows no reformatting of other entries.

5. **Check the site.** Run `npm run build` and `npm run lint`, then `npm run dev`. Open `/events` and the homepage at desktop and mobile widths. Check that the new card renders properly. The homepage shows only the first 5 entries, so an older event will not appear there.
   Check: The build succeeds, lint has no new errors, the image loads with nothing important cut off and the card shows correctly. If the card crops important text, tell the person.

6. **Commit and write the pull request.** Commit only the image and `Events.json`, for example `feat: add <event title> to past events`. Take **one** screenshot: the new or updated card on the `/events` page at desktop width. Save it outside the repository. Fill in the repository's pull request template and add `Closes #<number>` if there is an issue. Show the description and screenshot to the person, and ask before pushing or opening the pull request. Once they agree, push the branch and attach the screenshot with `--attach` (GitHub CLI 2.99.0 or newer):

   `gh pr create --repo sliitwomeninfoss/sliitwif --base main --title "<title>" --body-file <description.md> --attach '<screenshot.png>#New event card'`

   If `gh` is older or the upload is refused (it needs write access to the repository), open the pull request without it and ask the person to drag the screenshot into the description.
   Check: The commit contains only the image and `Events.json`, the description shows one desktop screenshot of the card (or the person has been asked to add it), and every ticked box in the checklist is something you actually did.
**Done when:**

- The image is in `public/assets/events/` and the entry is in the right place in `Events.json`.
- The card shows correctly on `/events`, and on the homepage if it is among the newest 5.
- A pull request is ready with a screenshot of the card.

---

## Rules

| Always | Never |
|---|---|
| Follow the format of the existing entries | Invent a date, speaker, link or other fact |
| Keep events ordered newest first | Reorder or reformat other entries |
| Keep the poster's aspect ratio | Stretch, crop or upscale the poster |
| Ask before replacing an existing image file | Delete an image another entry uses |
| Ask before pushing or opening the pull request | Commit to `main`, force-push or merge |

**Stop and ask if:** the required details or the poster is missing, the details don't match the text on the poster, the event already seems to be listed, there are several photos and it is unclear which to use, or the site fails to build before your change.

---

## Example

**Input:**

```text
Add "The Hidden Cost of AI: What Happens Behind Every Prompt?" to past events.
Date: 10 December 2026. Speaker: D.B. Sehansa Dewlini, IT Undergraduate.
She explored the hidden costs of AI behind every prompt. Poster attached. Issue #131.
```

**Steps taken:**

1. Confirmed the title, date, description, poster and speaker.
2. Created `feat/past-event-hidden-cost-of-ai` from the latest `main`. The event was not listed.
3. Saved the poster as `public/assets/events/Hidden Cost of AI.jpeg`, 1080 px wide or less.
4. Added the entry at the top of `Events`, since it was the newest.
5. Build and lint passed. The card showed first on `/events` and on the homepage.
6. Committed both files, wrote the description with `Closes #131`, showed it with the screenshot, and after approval pushed and opened the PR with the screenshot attached.

**Result:**

```json
{
    "title": "The Hidden Cost of AI: What Happens Behind Every Prompt?",
    "image": "/assets/events/Hidden Cost of AI.jpeg",
    "description": "IT Undergraduate D.B. Sehansa Dewlini explores the hidden costs of AI and what happens behind the scenes of every prompt.",
    "date": "10th December 2026",
    "speaker": "D.B. Sehansa Dewlini"
}
```
