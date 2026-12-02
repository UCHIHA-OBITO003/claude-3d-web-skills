# Claude Code skills by @adeptus.studio

Companion files for the reel series **"Hey Claude, make me a 3D website"**. Each episode releases one Claude Code
skill here, so you can follow along and apply the same fix in your own project.

## Available now

**Claude Code: Advanced Setup** (Part 1, comment SETUP)
- [`SETUP-GUIDE.md`](SETUP-GUIDE.md): the advanced guide: CLAUDE.md, context, plan mode, permissions, rewind,
  worktrees, skills, subagents, hooks, MCP, headless `claude -p`, status line and cost habits.
- [`claude-code-setup/`](claude-code-setup/): the same guide as a skill, plus templates. It runs a pro setup
  pass on your project (rules, permissions, formatter hook, /precheck, reviewer subagent) and never overwrites
  your existing config.

Install the skill:
```bash
git clone https://github.com/UCHIHA-OBITO003/claude-3d-web-skills.git
cp -r claude-3d-web-skills/claude-code-setup ~/.claude/skills/
```
Or download `claude-code-setup-skill.zip` from [Releases](../../releases/latest) and run
`unzip claude-code-setup-skill.zip -d ~/.claude/skills/`. Then ask Claude Code: "do an advanced Claude Code setup for this project".

## Coming with the next episodes

| Part | Skill | Comment |
|---|---|---|
| 2 | 3D models | MODEL |
| 3 | Materials | MATERIAL |
| 4 | Lighting | LIGHT |
| 5 | Camera | CAMERA |
| 6 | Scroll motion | SCROLL |
| 7 | Polish and performance | POLISH |

Follow [@adeptus.studio](https://www.instagram.com/adeptus.studio/) so you don't miss them.

## Licence

MIT. See [LICENSE](LICENSE).
