---
description: Lint, test and review the current changes before a commit or PR. Use when the user types /precheck or asks whether a change is ready.
disable-model-invocation: true
allowed-tools:
  - Bash(git diff *)
  - Bash(git status *)
  - Bash(npm run lint)
  - Bash(npm run test *)
---

## Changed files
!`git status --short`

## Diff
!`git diff HEAD`

## Steps
1. If the diff is empty, say there is nothing to check and stop.
2. Run the project's lint command, then the tests that cover the changed files (see CLAUDE.md for the commands).
3. Ask the `reviewer` subagent to review the diff above.
4. Report in this order:
   - Lint: pass / fail (first errors only)
   - Tests: pass / fail (failing test names)
   - Review: findings by severity, high first
   - Verdict: ready, or the short list of what to fix first
Don't fix anything unless the user asks.
