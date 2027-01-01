# save-game

A skill for AI coding agents. It tells the agent to commit and push after every small step, so a usage limit, a crash or a lost session costs you minutes of work, not hours.

The agent also keeps a short `HANDOFF.md` with what is done and what comes next. A new session, on any computer, can find the last save and continue from there.

## Install

Claude Code:

```bash
git clone https://github.com/saiarung27/save-game ~/.claude/skills/save-game
```

Codex:

```bash
git clone https://github.com/saiarung27/save-game ~/.agents/skills/save-game
```

Other agents that read `SKILL.md` files can use it too. Put this folder where your agent looks for skills.

## Use

The agent should pick it up by itself on longer coding tasks. You can also say:

- "save game" or "save progress" to save right away
- "continue from the last save" to pick up in a new session

## Good to know

- Your project needs git, and a remote such as GitHub. Without a remote, saves stay on your machine.
- Saves go to a `work/<task>` branch, never to `main`. Some of them hold unfinished or broken code, marked `WIP:`.
- These are instructions, not a program. They work as well as your agent follows them.

## License

MIT
