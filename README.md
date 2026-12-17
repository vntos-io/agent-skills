<p align="center"><img src="assets/banner.png" alt="VNTOS agent skills for Claude, ChatGPT, Codex and Cursor" width="100%"></p>

# Agent skills for Claude, ChatGPT, Codex and Cursor

A skill is a set of instructions your AI follows for one job. These are the ones I run my own work on at [VNTOS](https://vntos.io), cleaned up so you can use them. They're free to use and change.

Each skill is one plain file, `SKILL.md`, written to the open [Agent Skills](https://agentskills.io) standard, so the same file works in Claude, ChatGPT, Codex, Cursor, Gemini CLI and the other tools that read it. There are no scripts and no code that runs on your computer. Read it before you add it. A check runs on every change to keep it that way ([what it checks](scripts/check.sh)).

## The skills

| Skill | What it does |
|---|---|
| [Meeting prep](skills/meeting-prep/SKILL.md) | For back-to-back calls. Reads your last emails with the person and what's changed for them, then gives you a one-minute card: who they are and what's new, an opener that starts with them, where you left off, the win, what they want, what you can give them, your ask and questions. |
| [Meeting notes](skills/meeting-notes/SKILL.md) | For after the call. Paste your notes or a transcript from a notetaker like Granola, and it gives you a one-minute card: what was decided, what you owe and what they owe in their words with dates, what they cared about and the one next step. Then it drafts the follow-up. |
| [Daily recap](skills/daily-recap/SKILL.md) | For the end of the day. Reads what you did, from your commits and AI sessions to your calendar and sent email, and writes a short journal entry: what shipped, who you talked to, what you promised, where you got stuck and one question for tomorrow. Set it to run every evening. |
| [Weekly review](skills/weekly-review/SKILL.md) | For the end of the week. Reads your daily recaps (or your notes, commits and calendar) and writes an honest review: the week in a few sentences, wins, what didn't happen, promises still open, a note from a friend with one change to try next week and one question for Monday. Set it to run every Sunday night. |

A follow-up tracker and a writing check are next. Each one gets a page on [vntos.io](https://vntos.io/resources?type=skill) with a sample of what you get.

## Add a skill

### Claude (the app)

1. Download the zip from the skill's page on [vntos.io](https://vntos.io/resources/skills/meeting-prep), or from the [latest release](https://github.com/vntos-io/agent-skills/releases/latest) here. Don't unzip it.
2. In Claude, go to Customize, then Skills.
3. Click +, then Create skill, then Upload a skill, and pick the zip.

If you don't see Skills, turn on code execution first under Settings, then Capabilities. It works on every plan, free included.

### Claude Code

```bash
claude plugin marketplace add vntos-io/agent-skills
claude plugin install meeting-prep@vntos
claude plugin install meeting-notes@vntos
claude plugin install daily-recap@vntos
claude plugin install weekly-review@vntos
```

Then start a new session, or run `/reload-plugins` in one that's already open. Type `/meeting-prep` or `/meeting-notes`, or just ask for prep or paste your notes.

### ChatGPT

Skills are in ChatGPT Business, Enterprise and Edu workspaces ([OpenAI's guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)).

1. Download the zip, as above.
2. In ChatGPT, open Plugins in the sidebar, then the Skills tab.
3. Click Create, then Upload from your computer, and pick the zip.

On Enterprise and Edu, an admin may need to turn on skill uploading first.

### Codex, Cursor, Gemini CLI and others

These all read skills from `~/.agents/skills/`. Put the skill's folder there:

```bash
mkdir -p ~/.agents/skills
git clone --depth 1 https://github.com/vntos-io/agent-skills.git /tmp/vntos-skills
cp -R /tmp/vntos-skills/skills/meeting-prep ~/.agents/skills/
```

Or use the [skills CLI](https://skills.sh), which knows where each tool looks:

```bash
npx skills add vntos-io/agent-skills --skill meeting-prep -g
```

Gemini CLI can also install it directly: `gemini skills install https://github.com/vntos-io/agent-skills.git --path skills/meeting-prep`.

Restart the tool, then ask for prep.

## Updates

I keep changing these as I use them, and every change is written down in the [changelog](CHANGELOG.md). A skill keeps its name and its job. If one starts working noticeably differently, its version number jumps from 1.x to 2.0.

- In Claude Code, run `claude plugin update meeting-prep@vntos`, or turn on auto-update for the vntos marketplace under Marketplaces in `/plugin`.
- In the Claude or ChatGPT app, download the zip again and upload it over the old one.
- Anywhere else, copy the folder again, or run `npx skills update`.
- To hear about it, click Watch at the top of this page, then Custom, then Releases. GitHub emails you when a new version is out.

## Questions and problems

Open an [issue](https://github.com/vntos-io/agent-skills/issues/new/choose) if something doesn't work or you have an idea for a skill. I don't take pull requests, since I test every change on my own work first, but ideas in an issue are welcome. For anything security related, see [SECURITY.md](SECURITY.md).

## Want help with more than a skill?

VNTOS builds software and AI tools with the people who use them. If you want your AI set up for how your team works, [book a call](https://vntos.io/start).

## License

[MIT](LICENSE). Use them, change them and share them.
