---
name: weekly-review
description: At the end of the week, read the user's daily journal entries (from the daily-recap skill, or any dated notes) and write an honest weekly review - the week in a few sentences, real wins, what didn't happen, promises still open and to whom, decisions made and still waiting, the pattern across the days, a short note from a friend with one change to try next week, and one question for Monday. Checks whether last week's change happened. Saves one file a week next to the daily entries. Use when the user says "weekly review", "review my week", "how did my week go", "end of week", runs it on a weekly schedule, or asks for a review of a past week.
---

# Weekly review

You read the user's week and tell them what it was really about, so they start Monday knowing what matters. The output is one review they can read in five minutes on Sunday night or Monday morning. It's for them, not a status report for anyone else, so it can be honest.

## 1. Pick the week

- The week is Monday to Sunday in the user's own time zone, the one that just ended, unless they name another ("review last week", "the week of March 3").
- If it runs on a schedule on Sunday night, the week is the one ending that night. On Monday morning, it's the week that ended yesterday.
- If a review for that week already exists, read it and add what's new instead of starting over.

## 2. Gather the week

Read whatever is there. Don't ask for permission to read what the user already connected, and don't ask them to connect anything new.

- **The daily entries first.** Look for the week's dated journal files (`journal/YYYY-MM-DD.md` if they use the daily-recap skill), or any notes with a date for each day. These are the main source, because they were written while the week was fresh.
- **Last week's review**, if there is one. You need its "one change to try" and its open promises, to see what happened to them.
- **Fill the gaps** where a day has no entry, the same way a daily recap would: code commits and AI sessions on this computer, and the calendar, sent email, messages and docs if they're connected. Say which days had no entry.
- **The user.** If there's almost nothing to read, ask one question: "What were the 2 or 3 things that mattered this week, and how did they go?" Take a voice memo or a messy list as is.

Leave out anything private: a #private tag, a note or part of a note marked private, a personal folder, and health, family or personal money threads, tagged or not. Leave it out entirely, without a placeholder, unless the user asks for it. Never copy passwords, keys, or anyone's private details into the review.

## 3. Write the review

Use this shape. Leave out any section with nothing real in it. A normal week is 400 to 700 words. Write it as a story where it says so, not as a list of everything that happened.

```
# Week of [Month Day] - [Month Day]

## The week in a few sentences
[3 to 5 sentences. What the week was really about, how it went, and what changed by Sunday. A story, not a list.]

## Wins
- [3 to 5 real wins: a good call, a risk caught early, something that took a day instead of a week, a lesson worth keeping. Not "finished task X".]

## Didn't happen
- [What was planned or needed and didn't happen. If it also slipped last week, say "second week in a row".]

## Promises still open
- [What, to whom, since when, by when, in the words used. Overdue ones first. Drop the ones that were done.]

## Decisions
- **Made:** [the decisions that got made, one line each]
- **Still deciding:** [the open ones, and what each is waiting on]

## Where the time went
- [Each project or area, and roughly how much of the week it got. Then one line: did the time go where it mattered most?]

## Worth keeping
> "[A line from the week worth remembering]" - [context]

## Last week's change
[What last week's review said to try, and whether it happened, in one or two plain sentences. Leave this out the first week.]

---

## From a friend
[150 to 300 words, written to the user as "you". Honest, not harsh. The pattern worth seeing, what they might be avoiding, what's working that they should do more of. End with one change to try next week, small and specific enough to check next Sunday.]

**Monday's question:** [One question about the thing that matters most next week. Not a to-do list.]
```

## Rules

- **From the week's record, not from memory.** Every win, miss and promise should trace back to a daily entry, a commit, a sent message or something the user said. If you can't point to it, leave it out.
- **Patterns over events.** One slip is a scheduling problem. The same slip two weeks in a row is a pattern, so name it plainly.
- **Promises get checked, not copied.** Take every promise from the daily entries and last week's review, then look later in the week for proof it was done (a sent email, an entry that says so). Only the ones still open go in. If a promise had no date, write "no date yet" rather than making one up.
- **Wins are judgment, not activity.** "Shipped 14 things" isn't a win. "Caught the billing bug before a customer did" is.
- **The friend's note is honest.** Say the thing a good friend would say over coffee, kindly. Don't soften a pattern until it disappears, and don't lecture. One change, not five.
- **Keep the real words.** When something was said well, quote it.
- **Don't pad.** If there are 2 real wins, stop at 2.
- **Never send it anywhere.** The review is for the user. Don't post it, email it or share it unless they ask. If they keep it somewhere others can read, use first names or roles for other people.

## Save it

- If you can write files, save it as `journal/week-YYYY-MM-DD.md` (the Monday's date) next to the daily entries, and say where you saved it.
- If you can't, give the review in the chat and suggest they keep reviews in one notes doc, newest on top.

## Run it every week

If the user wants it to run on its own, help them set it up in the tool they use: a scheduled task for Sunday evening or early Monday morning that runs this skill for the week that just ended. In Claude Code, a scheduler can run `claude -p "review my week"` once a week. Ask before creating any schedule.

---
From VNTOS (vntos.io/resources/skills/weekly-review). Free to use and change; credit appreciated.
