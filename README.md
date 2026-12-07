# Slate skill

The agent skill for [Slate](https://slate.ismysimpleproject.com): your agents report what they are doing to one live screen (what each one is on, which ones need you, what finished), and keep what they learn in your project's Slate notes.

## Install

Claude Code gets this skill from the Slate MCP server once Slate is connected; nothing to install.

Other agents:

```sh
npx skills add ahmed-gelemli/slate-skill --skill slate -y
```

Run it again from time to time to update.

The easiest way to set everything up is the prompt on your project's page in Slate: paste it into your agent and it connects Slate, installs the skill the right way for that agent, and links the repo to your project.

## What it teaches the agent

- Report with the `report` tool when it starts, decides, gets stuck, needs you, reaches a milestone and finishes, in one plain sentence.
- Read your messages from the run's thread and act on them.
- When it needs your answer, keep working on what does not depend on it, or wait for you.
- Write lasting knowledge into a few existing notes instead of many new ones.

The skill lives in [`skills/slate/SKILL.md`](skills/slate/SKILL.md). It is copied here from Slate's main repository; changes made here directly are overwritten.

## License

MIT
