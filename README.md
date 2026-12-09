# Support Agent

A collection of skills for LLM agents. Each skill is a small package of instructions (plain Markdown) that teaches a model how to do one kind of task well.

Skills here follow the open [Agent Skills](https://agentskills.io) format, so they work in Claude (Code, desktop, web, API) and in any other harness that reads `SKILL.md` folders. For tools without skill support, you can still use them as plain instructions (see [Other LLMs and harnesses](#other-llms-and-harnesses)).

## Available skills

| Skill | File | What it does |
|---|---|---|
| **humanizer** | [`humanizer.skill`](humanizer.skill) | Writes or rewrites text so it reads like a real person wrote it, without typical AI patterns (em-dash overuse, "not just X, it's Y", rule of three, inflated vocabulary). Works in English and Russian. |

<!-- Add new skills to this table: name, file, one-line purpose. -->

## What's inside a `.skill` file

A `.skill` file is a zip archive containing one folder:

```
humanizer/
├── SKILL.md            # header (name, description) + main instructions
└── references/         # extra material the skill reads when it needs it
    ├── patterns.md
    └── examples.md
```

`SKILL.md` starts with a short header:

```yaml
---
name: humanizer
description: What the skill does and when to use it.
---
```

The `description` is what the agent reads to decide when to use the skill on its own. Everything is plain text: no scripts, no dependencies.

To look inside without installing:

```bash
unzip -l humanizer.skill
```

## Installation

First, get the file:

```bash
git clone https://github.com/arguv/support-agent.git
cd support-agent
```

Then pick your tool below.

### Claude Code (CLI, desktop app, IDE extensions)

Unzip the skill into a skills folder.

For all your projects:

```bash
unzip humanizer.skill -d ~/.claude/skills/
```

For one project only (commit it so your team gets it too):

```bash
unzip humanizer.skill -d /path/to/your-project/.claude/skills/
```

You should end up with `~/.claude/skills/humanizer/SKILL.md` (or the project equivalent). Start a new session and the skill is available. You can call it directly with `/humanizer`, or just ask for something it covers ("rewrite this so it sounds less like AI") and Claude picks it up.

### Claude.ai and Claude desktop (chat)

1. Open **Settings → Capabilities**.
2. Make sure code execution is turned on (skills need it).
3. In the **Skills** section, upload `humanizer.skill`.

The skill then turns on automatically in chats when your request matches it.

### Claude API and Claude Agent SDK

- **API:** upload the skill folder through the Skills API, then reference it in your requests. See the [Agent Skills docs](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview).
- **Agent SDK:** put the unzipped folder in `.claude/skills/` of the project the agent runs in, same as Claude Code.

### Other harnesses with Agent Skills support

Many agent tools now read `SKILL.md` folders. Unzip the skill into that tool's skills directory (check its docs for the exact path):

```bash
unzip humanizer.skill -d <tool-skills-directory>/
```

The folder name (`humanizer`) must stay the same as the `name` in `SKILL.md`.

### Other LLMs and harnesses

If your tool has no skill support (ChatGPT custom instructions, a system prompt, `AGENTS.md`, Cursor rules, etc.), use the skill as plain instructions:

1. Unzip it: `unzip humanizer.skill`
2. Copy the body of `humanizer/SKILL.md` (everything below the `---` header) into the tool's system prompt, custom instructions or rules file.
3. Handle the reference files. `SKILL.md` points to `references/patterns.md` and `references/examples.md`. Either paste their contents in as well, or keep the files in your project and update the paths so the agent can find them.
4. Ask for it explicitly ("use the humanizer rules on this text"), since the tool won't trigger it on its own.

## Updating a skill

Download the new `.skill` file and unzip it over the old folder (or delete the old folder first). For Claude.ai, upload the new file again in Settings.

## Adding a new skill to this repo

1. Create a folder named after the skill with a `SKILL.md` inside. The `name` in the header must match the folder name (lowercase, hyphens instead of spaces), and the `description` should say both what it does and when to use it.
2. Put long supporting material in `references/` and link to it from `SKILL.md` with relative paths.
3. Package it: `zip -r <name>.skill <name>/`
4. Add a row to the [Available skills](#available-skills) table.
