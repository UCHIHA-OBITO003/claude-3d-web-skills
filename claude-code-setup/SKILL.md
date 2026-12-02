---
name: claude-code-setup
description: Advanced Claude Code setup for a project. Use when the user asks for an advanced or pro Claude Code setup, to "configure Claude Code here", to set up hooks, add a subagent, add a custom command or skill, set up MCP servers, set up permissions or settings.json, or to "make my sessions faster/cheaper". Runs a one-question-at-a-time setup pass (CLAUDE.md rules, permissions, formatter hook, precheck skill, reviewer subagent) that never overwrites existing config, and answers advanced questions from GUIDE.md.
---

# Advanced Claude Code setup

Two jobs:
- **Questions** about CLAUDE.md, context, plan mode, effort, permissions, checkpoints, worktrees, skills,
  subagents, hooks, MCP, headless mode, status line or cost: answer from `GUIDE.md` (next to this file).
  It was checked against code.claude.com/docs. If the user's version behaves differently, trust `/help`
  and the docs, and say the guide may be dated.
- **Project setup pass**: the steps below.

## Ground rules for the setup pass

- One question at a time. Short questions with a default the user can accept.
- Skip any step the project already has. Say "already present" and move on.
- **Never overwrite.** For an existing file, merge: add only missing keys or list entries, keep
  everything else exactly as it is. If a merge is ambiguous, show the diff and ask.
- **Never add secrets.** No API keys, tokens or passwords in any file. Use placeholders and tell the
  user where to put the real value (their shell env, or `.claude/settings.local.json`, not committed).
- Use the project's real commands. Read them from the files; don't guess. If you can't find one, ask.
- Templates live in `templates/` next to this file. Adapt them; don't paste blindly.

## 0. Detect

Before asking anything, read (don't modify):
- `CLAUDE.md`, `.claude/CLAUDE.md`, `CLAUDE.local.md`
- `.claude/settings.json`, `.claude/settings.local.json`
- `.claude/skills/`, `.claude/commands/`, `.claude/agents/`, `.mcp.json`
- Build files: `package.json` (scripts, and which lock file: npm, pnpm, yarn or bun), `pyproject.toml`,
  `requirements*.txt`, `Makefile`, `go.mod`, `Cargo.toml`, `Gemfile`, `composer.json`
- Formatter config: `.prettierrc*` or `prettier` in package.json, `[tool.ruff]` or `[tool.black]` in
  pyproject, `ruff.toml`, `go.mod` (gofmt)
- Whether this is a git repo, and whether `jq` is installed (`command -v jq`)

Write down the real build / test / single-test / lint / format commands you found.

## 1. CLAUDE.md

- **Missing:** offer to run `/init` first. If the user declines, create `CLAUDE.md` with only the
  blocks below.
- **Present:** read it. Don't rewrite or reorder it.

Then, using `templates/CLAUDE.md`:
- Add a `## Commands` block if there isn't one, filled with the commands from step 0. Delete lines for
  commands the project doesn't have. Never leave a `<placeholder>`.
- Add the `## Working rules` block if that heading isn't there. Drop any rule that duplicates or
  contradicts one the user already wrote.
- Add `# Compact instructions` if missing.
- Keep the file under 200 lines. If it's already long, suggest moving procedures into skills or
  `.claude/rules/` instead of adding more.

## 2. Permissions

Ask: "Add a shared `.claude/settings.json` that pre-approves your lint/test commands and blocks
reading .env and key files?" Default yes.

Start from `templates/settings.json`:
- Replace the npm entries with the project's real commands, e.g. `Bash(pnpm test *)`,
  `Bash(pytest *)`, `Bash(make lint)`, `Bash(go test *)`, `Bash(cargo test *)`.
- Put the `*` after the subcommand. Never add broad rules like `Bash(git *)`, `Bash(npm *)` or `Bash(*)`.
- Keep the whole `deny` list. Add paths for other secret files you saw (e.g. `Read(./config/credentials*)`).
- If `.claude/settings.json` exists, merge into its `permissions.allow` / `ask` / `deny` arrays without
  duplicates. Don't touch other keys.
- If the user wants rules only for themselves, write to `.claude/settings.local.json` instead and make
  sure it's in `.gitignore`.
- Validate: `python3 -m json.tool .claude/settings.json`.

## 3. Formatter hook

Only if a formatter was detected in step 0. Ask: "Auto-format every file Claude edits with <formatter>?"

| Detected | Template |
|---|---|
| Prettier | `templates/hooks/prettier.json` |
| Ruff | `templates/hooks/ruff.json` |
| Black (no Ruff) | `templates/hooks/black.json` |
| Go | `templates/hooks/gofmt.json` |

- Needs `jq`. If it's missing, tell the user how to install it (`brew install jq`,
  `apt-get install jq`) and skip until they have it.
- Merge the `PostToolUse` entry into `.claude/settings.json` under `hooks`. If a `PostToolUse` hook
  with matcher `Edit|Write` already exists, show both and ask.
- Validate the JSON. Tell the user to check it with `/hooks`.

## 4. Precheck skill and reviewer subagent

Ask: "Add a `/precheck` command (lint + tests + review of your diff) and a `reviewer` subagent?"

- Copy `templates/agents/reviewer.md` to `.claude/agents/reviewer.md`, unless a reviewer agent exists.
- Copy `templates/skills/precheck/SKILL.md` to `.claude/skills/precheck/SKILL.md`. Replace the
  `allowed-tools` lint/test entries with the project's real commands (same as step 2).
- Don't name it `review` or `code-review`: those are built-in commands.
- If a `precheck` skill or command already exists, skip and say so.

## 5. MCP servers (only if asked)

Don't suggest MCP servers unprompted. If the user asks for one:
- Use the server's own documented install command, in this form:
  `claude mcp add --transport http <name> <url>` or
  `claude mcp add --transport stdio <name> -- <command> [args...]`.
- Ask the scope: `local` (default, just them), `project` (writes `.mcp.json`, shared), `user` (all projects).
- Credentials go in `--env KEY=value` or `--header` on the user's machine, never in `.mcp.json` or
  any committed file. Prefer read-only credentials.
- If a CLI exists for the service (e.g. `gh`), mention it uses less context than an MCP server.
- Confirm with `claude mcp list` or `/mcp`.

## 6. Optional extras (offer once, at the end)

- Status line showing model and context use: merge `templates/statusline.json` into
  `~/.claude/settings.json` (user scope; ask first, it's outside the project).
- Add `.claude/worktrees/` to `.gitignore` if the user wants parallel sessions with `claude -w <name>`.

## 7. Summary

End with a table. One row per step, nothing hidden:

```
| Step            | Result                                  | File                              |
|-----------------|-----------------------------------------|-----------------------------------|
| CLAUDE.md       | added Commands + Working rules          | CLAUDE.md                         |
| Permissions     | 3 allow, 1 ask, 5 deny (merged)         | .claude/settings.json             |
| Formatter hook  | ruff on Edit/Write                      | .claude/settings.json             |
| /precheck       | added                                   | .claude/skills/precheck/SKILL.md  |
| reviewer agent  | already present, skipped                | .claude/agents/reviewer.md        |
| MCP             | not requested                           | -                                 |
```

Then three next steps:
- Check what loaded with `/status`, `/hooks` and `/skills`. Skills and agents are picked up live;
  if something is missing, restart Claude Code.
- Try `/precheck` on your next change.
- Commit `.claude/settings.json`, `.claude/skills/` and `.claude/agents/` so the team gets them.
