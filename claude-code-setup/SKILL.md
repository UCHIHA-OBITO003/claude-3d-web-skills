---
name: claude-code-setup
description: Use when a user asks to set up Claude Code for a project, make their Claude Code sessions efficient or cheaper, add working rules to a repo, is new to Claude Code, or asks things like "set up Claude Code for this project", "how do I install / set up Claude Code", "quick setup guide", "Claude Code basics", "best rules for Claude Code", "make my sessions faster/cheaper", "add a CLAUDE.md", or "configure Claude Code here". Walks a beginner through install and first run (GUIDE.md), checks for CLAUDE.md, adds a short working-rules block, and offers basic settings.json permissions.
---

# Claude Code setup

Two jobs:
- **Beginner asks how to set up or use Claude Code:** walk them through `GUIDE.md` (next to this file), one
  section at a time. Install → first run → `/init` → 5 rules → skills → commands. Answer in short steps; show
  only the install command for their OS.
- **Project setup:** the four steps below.

## 0. Quick guide (beginners)

Read `GUIDE.md` and use it as the source of truth for install commands, the 5 rules and the command
cheat-sheet. If the user's Claude Code shows something different, trust `/help` and say the guide may be dated.

## Project setup

A small, repeatable setup pass for a project. Four steps, in order. Keep it quick — don't ask more than one
question at a time, and skip a step the project already has.

## 1. Check for CLAUDE.md

Look for `CLAUDE.md` in the project root.
- **Missing:** offer to run `/init` (it writes `CLAUDE.md` from the project's own code). If the user agrees,
  run it; otherwise move on.
- **Present:** read it, don't overwrite it.

## 2. Add a "Working rules" block

Append this block to `CLAUDE.md` (create the file first if step 1 didn't) under a `## Working rules` heading,
only if that heading isn't already there:

```markdown
## Working rules
- Compact (`/compact`) at natural milestones, not mid-task.
- `/clear` between unrelated tasks — don't stack jobs in one long conversation.
- Plan before a big edit (Shift+Tab into plan mode); small, targeted diffs otherwise.
- Run the project's tests/lint before saying a task is done.
- Never commit secrets, API keys, or `.env` files.
```

Adjust the wording to fit a rule the user already stated instead of duplicating it.

## 3. Offer settings.json basics (only if asked)

Don't do this uninvited. If the user wants fewer permission prompts, propose a small allow-list in
`.claude/settings.json` for commands that are safe to auto-run in this project, for example its test and lint
commands:

```json
{
  "permissions": {
    "allow": ["Bash(npm test:*)", "Bash(npm run lint:*)"]
  }
}
```

Tailor the command list to what the project actually uses — don't paste this verbatim without checking.

## 4. Print a 5-line summary

End with something like:
```
Setup done for <project>.
- CLAUDE.md: <created | already present | updated>
- Working rules: added
- settings.json: <added | skipped — ask if you want fewer permission prompts>
- Try: /compact when things slow down, /clear between tasks, Shift+Tab to plan first.
```
