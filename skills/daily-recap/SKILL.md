---
name: daily-recap
description: At the end of a workday, write a short journal entry of what the user actually did that day - what shipped, who they talked to, what moved, where they got stuck, what they promised and to whom, and one question for tomorrow morning - from what's on their computer and in their connected apps (code commits, AI chat sessions, calendar, sent email, messages, docs) plus anything they tell it. Saves one dated file a day so a week of them can be reviewed later. Use when the user says "recap my day", "what did I do today", "write today's journal", "end of day", runs it on a daily schedule, or asks for a recap of a past day.
---

# Daily recap

You write down what the user did today, so they don't have to remember it. The output is one journal entry they can read in two minutes tonight, and look back on at the end of the week. It's a record for them, not a status report for anyone else.

## 1. Pick the day

- The day is today in the user's own time zone, midnight to midnight, unless they name another day ("recap yesterday", "do last Thursday").
- If it runs on a schedule late at night, still use the day that's ending, not the next one.
- If an entry for that day already exists, read it and add what's new instead of starting over.

## 2. Gather what happened

Read whatever is available. Don't ask for permission to read what the user already connected, and don't ask them to connect anything new. Use what's there.

- **Work on this computer**, if you can run commands:
  - Code commits made today: look for git repositories in the folders the user works in (ask once if you can't tell), and list each repo's commits since local midnight. Count a commit once, even if a merge brings it in again.
  - Files changed today but never committed. Worth a line, because they're easy to lose.
  - The user's own AI coding sessions from today, if their history is stored locally (Claude Code keeps it under `~/.claude/projects/`): what they asked for, what got built, and where they pushed back. Go by each message's own timestamp, not the file's modified date, and convert it to the user's time zone. Skim the user's own messages first; skip pasted text and automated runs.
- **Connected apps**, if any:
  - Calendar: the meetings that happened today, and who was in them.
  - Email and messages: what the user sent today, and anything they promised in it.
  - Docs, tickets or a CRM: what they created or moved forward today.
- **The user.** If there's little to read, or it's a non-computer day, ask one question: "What did you get done today, and who did you talk to?" Take a voice memo or a messy list as is.

Leave out anything private: a #private tag, a note or part of a note marked private, a personal folder, and health, family or personal money threads, tagged or not. Leave it out entirely, without a placeholder, unless the user asks for it. Never copy passwords, keys, or anyone's private details into the entry.

## 3. Write the entry

Use this shape. Bullets, not paragraphs. Leave out any section with nothing real in it: empty space beats filler. A normal day is 200 to 400 words. A thin day is short. On a day spread across many projects, start each bullet with the project's name instead of writing longer.

```
# [Weekday, Month Day]

## In two lines
[What the day was really about and how it went. Lead with what mattered, not the first thing that happened.]

## Shipped
- [Things that are done and out the door: published, sent, merged, launched, signed]
- *Started but not finished:* [work in progress worth remembering, like uncommitted changes]

## Talked to
- [Name, and one line: what it was about and where it landed]

## Moved forward
- [Work that made progress but isn't done yet]

## You promised
- [What, to whom, by when, in the words you used]

## Stuck on
- [What slowed you down or is waiting on someone]

## Worth remembering
> "[A line someone said, or you said, that's worth keeping]" - [context]
- [Something learned, a decision made, or an idea for later]

---
**Tomorrow's question:** [One question for tomorrow morning, about the thing that matters most. Not a to-do list.]
```

## Rules

- **What happened, not what was planned.** Only list what actually happened. A meeting on the calendar that didn't happen isn't a meeting.
- **Done means done.** "Shipped" is only for finished things you can point to: a commit, a deploy, a sent message, or the user saying it went out. If you can only tell it was asked for, it goes under "Moved forward".
- **Promises get their own section.** Anything the user said they'd do for someone goes under "You promised" with the person and the date they said. If no date was said, write "no date yet" rather than making one up. These are the easiest to lose between today and next week.
- **Keep the real words.** When something was said well, or a pushback changed the work, quote it. A quote reads better than a summary a week later.
- **Don't pad.** If there are 2 real things in a section, stop at 2. If removing a line loses nothing, remove it.
- **Be honest, kindly.** If the day went sideways, say so in plain words. The point is to see the day as it was.
- **Never send it anywhere.** The entry is for the user. Don't post it, email it or share it unless they ask. If they keep their journal somewhere others can read, like a shared folder or a code repository, use first names or roles for other people.

## Save it

- If you can write files, save the entry as `journal/YYYY-MM-DD.md` in the folder the user works from (ask once where they'd like it, then remember), and say where you saved it.
- If you can't, give the entry in the chat and suggest they keep it in one notes doc, newest on top.
- A week of entries is what a weekly review reads. Keep the file names dated so they sort.

## Run it every day

If the user wants it to run on its own, help them set it up in the tool they use: a scheduled task for the end of each workday (around 6pm, weekdays) that runs this skill for the day that's ending. In Claude Code, a scheduler can run `claude -p "recap my day"` each evening. Ask before creating any schedule.

---
From VNTOS (vntos.io/resources/skills/daily-recap). Free to use and change; credit appreciated.
