# Claude Code: Advanced Setup

The advanced guide. Assumes Claude Code is installed and you've run `/init`.
New? Install: `curl -fsSL https://claude.ai/install.sh | bash`

## 1. CLAUDE.md that works

Claude reads these at the start of every session:

| Scope | File |
|---|---|
| User (all projects) | `~/.claude/CLAUDE.md` |
| Project (commit it) | `./CLAUDE.md` or `./.claude/CLAUDE.md` |
| Local (gitignore it) | `./CLAUDE.local.md` |

- Keep each file under 200 lines. Longer files cost context and get followed less.
- Write rules you can check: "Run `npm test` before committing", not "test your changes".
- Add a line when Claude makes the same mistake twice. Multi-step procedures go in a skill (section 7).
- `@path` imports a file: `See @README and @package.json`. Imports still load every session.
- Rules for one area go in `.claude/rules/*.md` with a `paths:` list in the frontmatter. They load only when Claude touches matching files.
- `/context all` lists loaded memory files. `/doctor prompt-audit` finds stale or conflicting rules.

```markdown
# Project
Next.js app. API in src/api/, UI in src/components/.

## Commands
- Dev: npm run dev
- Test one file: npx vitest run path/to/file
- Lint: npm run lint

## Working rules
- TypeScript strict. No `any`.
- Plan first for changes over ~3 files.
- Run lint and the relevant tests before saying done.
- Never read or print .env files.

# Compact instructions
When compacting, keep test output and the list of changed files.
```

## 2. Context control

- `/context` shows what is using space.
- One task per session. `/clear` between unrelated tasks; `/rename` first so you can find the old one.
- `/compact <focus>` summarises and keeps what you name: `/compact keep the API changes and test commands`.
- `/btw <question>` asks a side question without adding it to the conversation.
- `claude -c` (`--continue`) reopens the last session in this folder.
- `claude -r` (`--resume`) opens a picker, or takes a name or ID. Name a session with `claude -n auth-fix`.

## 3. Plan mode, effort, model

Plan mode: Claude reads and proposes; nothing is edited until you approve. `Shift+Tab` until the status bar shows `plan mode on`, or `/plan fix the auth bug`, or `claude --permission-mode plan`.

Effort controls how hard the model thinks:
- `/effort low|medium|high|xhigh|max|auto`, or `claude --effort high`. Levels depend on the model; `max` lasts for the current session only.
- `ultrathink` anywhere in a prompt raises reasoning for that one turn.

Model by task (`/model <alias>` or `claude --model <alias>`):
- `haiku`: simple, fast tasks
- `sonnet`: daily coding
- `opus`: hard reasoning, architecture
- `opusplan`: Opus while planning, Sonnet while executing

Each model has its own prompt cache. Switching mid-task makes the next turn slower and more expensive, so pick at the start.

## 4. Permissions

Settings files, highest priority first:

| File | Applies to |
|---|---|
| `.claude/settings.local.json` | You, this project (not committed) |
| `.claude/settings.json` | Everyone on the project (commit it) |
| `~/.claude/settings.json` | You, every project |

Managed (organisation) settings and `--settings` sit above all three. Rules are checked deny, then ask, then allow. A deny always wins.

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": ["Bash(npm run lint)", "Bash(npm run test *)", "Bash(git diff *)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)"]
  }
}
```

- `*` matches anything. The space before it matters: `Bash(ls *)` doesn't match `lsof`.
- Put the `*` after the subcommand. `Bash(git *)` allows every git command.
- Bash rules match command text, not the program. Treat them as guard rails, not a security boundary.
- `.claudeignore` does nothing. Use `Read(...)` deny rules.
- Edit rules live with `/permissions`. Check which files loaded with `/status`.

Permission modes (`Shift+Tab`, `--permission-mode`, or `"defaultMode"` under `permissions`):

| Mode | Runs without asking |
|---|---|
| `default` | Reads in your working folders |
| `acceptEdits` | Reads, edits, basic file commands |
| `plan` | Reads; proposes, doesn't edit |
| `auto` | Everything, with background safety checks |
| `dontAsk` | Only pre-approved tools; the rest is denied |
| `bypassPermissions` | Everything. Isolated containers and VMs only |

## 5. Checkpoints and rewind

Every prompt you send creates a checkpoint of the files Claude edits.

- `Esc` stops Claude mid-turn. Work so far is kept.
- `Esc` `Esc` on an empty prompt, or `/rewind`, opens the rewind menu.
- Restore code and conversation, conversation only, or code only. "Summarize from here" frees context.
- Files changed only by Bash (`rm`, `mv`, codegen) are not tracked. Checkpoints don't replace git.

## 6. Parallel work with worktrees

A worktree is a separate checkout on its own branch in the same repo. Sessions in different worktrees never edit the same files.

```bash
claude --worktree feature-auth   # terminal 1
claude --worktree bugfix-123     # terminal 2
```

- Created at `.claude/worktrees/<name>/` on branch `worktree-<name>`. Add `.claude/worktrees/` to `.gitignore`.
- It's a fresh checkout: install dependencies in it. List gitignored files to copy in (such as `.env`) in a `.worktreeinclude` file at the project root.
- On exit, a clean worktree is removed. If it has work, Claude asks whether to keep it.
- Mid-session, you can say "work in a worktree".

## 7. Skills (custom commands)

Custom commands were merged into skills. Old `.claude/commands/*.md` files still work; write new ones as skills.

Project: `.claude/skills/<name>/SKILL.md`. Personal: `~/.claude/skills/<name>/SKILL.md`. The folder name becomes the command: `.claude/skills/precheck/` gives `/precheck`.

```markdown
---
description: Lint, test and review the diff before a commit. Use when the user says precheck or asks if a change is ready.
disable-model-invocation: true
allowed-tools:
  - Bash(git diff *)
  - Bash(npm run lint)
  - Bash(npm run test *)
---

## Changes
!`git diff HEAD`

## Steps
1. Run npm run lint and the tests for changed files.
2. Ask the reviewer subagent to review the diff above.
3. Report pass/fail per check, then findings by severity.
```

- `description`: when Claude should use it. Trigger first.
- `disable-model-invocation: true`: only you can run it, with `/name`.
- `allowed-tools`: tools that run without a prompt while the skill is active.
- `context: fork`: runs it in a subagent, keeping its output out of your context.
- `$ARGUMENTS` is replaced by what you type after the command.
- `` !`command` `` runs first and its output is inserted.

`/review` and `/code-review` are built in, so name yours differently. `/skills` lists what's loaded.

## 8. Subagents

A subagent works in its own context window and returns a summary. Use them for noisy work: test runs, logs, reviews, doc lookups.

Project: `.claude/agents/<name>.md`. Personal: `~/.claude/agents/<name>.md`. Write the file, or ask Claude to. Example `.claude/agents/reviewer.md`:

```markdown
---
name: reviewer
description: Reviews a diff for bugs, security issues and missing tests. Use proactively after code changes.
tools: Read, Grep, Glob, Bash
model: sonnet
---

You are a senior code reviewer. Review only the changed code.
Report each finding as: file:line, severity, problem, fix.
Check logic errors, unhandled errors, injection, secrets, missing tests.
Don't edit files. If nothing is wrong, say so in one line.
```

Call it by name ("have the reviewer check this") or with `@`.
Other fields: `effort`, `permissionMode`, `isolation: worktree`, `memory: project`, `skills`, `maxTurns`. A cheaper `model` lowers its cost.

## 9. Hooks

Hooks run your commands at fixed points. Unlike CLAUDE.md, they always run.

Events include `SessionStart`, `UserPromptSubmit`, `PreToolUse` (can block), `PostToolUse`, `Notification`, `Stop`, `PreCompact`, `SessionEnd`.

Format every file Claude edits. In `.claude/settings.json` (needs `jq`):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\"" }]
      }
    ]
  }
}
```

- The hook gets JSON on stdin; `tool_input.file_path` is the edited file.
- Other formatters: guard by extension, e.g. `case "$f" in *.py) ruff format "$f";; esac`.
- Exit code 2 blocks a `PreToolUse` call and sends your stderr to Claude. Other non-zero codes show an error but don't block.
- Reference scripts as `${CLAUDE_PROJECT_DIR}/.claude/hooks/<script>.sh`.
- `/hooks` shows what's configured.

## 10. MCP servers

MCP connects Claude to outside tools and data.

```bash
# Remote (HTTP)
claude mcp add --transport http notion https://mcp.notion.com/mcp
# Local process (stdio). Everything after -- starts the server.
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly:pass@localhost:5432/app"
```

| `--scope` | Loads in | Stored in |
|---|---|---|
| `local` (default) | This project, only you | `~/.claude.json` |
| `project` | This project, whole team | `.mcp.json` (commit it) |
| `user` | All your projects | `~/.claude.json` |

- `claude mcp list`, `claude mcp get <name>`, `claude mcp remove <name>`. In a session, `/mcp` shows status and login.
- Use read-only credentials for databases.
- A CLI like `gh` costs less context than an MCP server. Prefer it when one exists.

## 11. Headless and scripting

`-p` runs one prompt and exits. Use it in scripts, CI and git hooks.

```bash
claude -p "Explain what src/auth does"
cat build-error.txt | claude -p "Explain the root cause" > out.txt
claude -p "Summarize this project" --output-format json | jq -r '.result'
```

- `--output-format text|json|stream-json`. JSON includes `session_id` and `total_cost_usd`.
- `--allowedTools "Read,Edit,Bash(npm test *)"` pre-approves tools.
- `--permission-mode acceptEdits` lets it edit without prompts.
- `--max-turns 5` and `--max-budget-usd 2` cap a run. `--continue` or `--resume "$session_id"` chains runs.
- `--bare` skips CLAUDE.md, hooks, skills and MCP discovery for a faster start.

## 12. Status line

Model and context use under the prompt. In `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "jq -r '\"[\\(.model.display_name)] \\(.context_window.used_percentage // 0)% context\"'"
  }
}
```

Or run `/statusline` and describe what you want. Other fields include `workspace.current_dir` and `cost.total_cost_usd`.

## 13. Cost habits

- `/usage` (alias `/cost`) shows session cost and plan limits.
- Sonnet for most work, Opus for hard problems, a cheaper model on simple subagents.
- Lower `/effort` for simple tasks.
- Specific prompts: "add input validation to login() in auth.ts", not "improve the code".
- Move rarely used CLAUDE.md sections into skills. Skills load only when used.
- Plan big changes first, and send test runs and logs to subagents.
- Disable MCP servers you aren't using (`/mcp`).

## Cheat sheet

| Do this | Type |
|---|---|
| See context use | `/context` |
| Fresh start / shrink | `/clear` / `/compact <focus>` |
| Resume last / pick | `claude -c` / `claude -r` |
| Plan first | `Shift+Tab` or `/plan` |
| Think harder once | `ultrathink` in the prompt |
| Effort / model | `/effort high` / `/model sonnet` |
| Stop / undo | `Esc` / `Esc Esc` or `/rewind` |
| Rules, hooks, MCP, skills | `/permissions` `/hooks` `/mcp` `/skills` |
| Run a shell command | `!` then the command |
| Parallel session | `claude -w <name>` |
| One-shot script | `claude -p "..."` |
| Cost / health check | `/usage` / `/doctor` |

---

Verified against code.claude.com/docs on 2 Dec 2026. Claude Code changes fast; if your version differs, trust `/help` and the docs.

— @adeptus.studio
