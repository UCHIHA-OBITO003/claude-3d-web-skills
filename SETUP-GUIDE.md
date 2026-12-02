# Claude Code: quick setup guide

A beginner's guide to getting Claude Code running and keeping sessions fast and cheap. Each section below fits
on about one phone screen.

---

## 1. What you need

- A **Claude Pro, Max, Ultra, Team, or Enterprise plan** (claude.com/pricing) — or a **Claude Console / API
  key** if you'd rather pay per use.
- A **terminal** (Terminal on Mac, PowerShell or Command Prompt on Windows, any shell on Linux).
- **Node.js is only needed** if you choose the `npm install` method below (Node.js 22+). The native installer
  doesn't need Node.js at all.

---

## 2. Install

Pick the native installer — it's the recommended method and keeps itself updated.

**macOS, Linux, WSL:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**Alternative — npm** (needs Node.js 22+, never use `sudo`):
```bash
npm install -g @anthropic-ai/claude-code@latest
```

Check it worked:
```bash
claude --version
```

---

## 3. First run

```bash
cd your-project
claude
```

Claude Code opens an interactive session and prompts you to log in through your browser the first time. Pick
your Claude plan (or paste an API key) and follow the prompts.

---

## 4. Run `/init`

Inside a session, type:
```
/init
```
This reads your project and writes a **`CLAUDE.md`** file — project memory and ground rules Claude reads at the
start of every session in that folder. Re-run it any time the project changes shape.

---

## 5. Five simple rules

1. **`/compact`** when a session has been running a while and feels sluggish — it summarises the conversation so
   far and frees up room, without losing the thread.
2. **`/clear`** between unrelated tasks — start each new task with an empty, focused context.
3. **One task per session.** Don't stack three unrelated jobs in one long conversation.
4. **Plan first.** Press `Shift+Tab` to cycle into plan mode before a big change — Claude proposes the plan
   before touching any files.
5. **Review diffs before accepting.** Read what Claude changed before you approve it, especially the first few
   times.

---

## 6. Skills

A **skill** is a folder with a `SKILL.md` file that teaches Claude Code how to do one kind of task well. Drop a
skill folder into:
- `~/.claude/skills/<name>/` — available in **every** project, or
- `.claude/skills/` (inside a project) — available in **that project only**.

Claude loads a skill automatically when your request matches its description — you can also ask for it by name.
The `3d-scene-models`, `3d-materials`, `3d-lighting`, `3d-camera`, `3d-scroll-motion` and `3d-polish-performance`
skills from this series' episodes install the same way.

---

## 7. Handy commands

| Command | What it does |
|---|---|
| `/help` | Show available commands |
| `/model` | Switch the AI model (opens a picker) |
| `/compact` | Summarise the conversation to free up context |
| `/clear` | Start a new conversation with an empty context |
| `/init` | Generate or refresh `CLAUDE.md` for the current project |
| `/usage` (alias `/cost`) | Show session cost and plan usage |
| `Esc` | Interrupt Claude mid-response, or close a dialog |
| `Shift+Tab` | Cycle permission modes (including plan mode) |

---

Verified against the official docs (code.claude.com/docs) on 2 Dec 2026. Commands and flags can change between
releases — if something above doesn't match what you see, type `/help` inside Claude Code to check the current
list.

— @adeptus.studio
