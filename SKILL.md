---
name: coding-agent
description: 'Delegate coding tasks to Claude Code CLI. Use when: (1) building/creating new features or apps, (2) reviewing PRs (spawn in temp dir), (3) refactoring large codebases, (4) iterative coding that needs file exploration, (5) parallel issue fixing across worktrees. NOT for: simple one-liner fixes (just edit), reading code (use read tool), thread-bound ACP harness requests (use sessions_spawn with runtime:"acp"), or any work in ~/clawd workspace.'
metadata:
  {
    "openclaw":
      {
        "emoji": "🧩",
        "requires": { "anyBins": ["claude"] },
        "install":
          [
            {
              "id": "node-claude",
              "kind": "node",
              "package": "@anthropic-ai/claude-code",
              "bins": ["claude"],
              "label": "Install Claude Code CLI (npm)",
            },
          ],
      },
  }
---

# Coding Agent (Claude Code)

Delegate coding tasks to Claude Code CLI via `--print` mode (non-interactive, headless).

## Execution Mode

**Default invocation:**

```bash
claude --print --permission-mode bypassPermissions 'Your task'
```

**Required flags:**
- `--print` — non-interactive output, exits when done
- `--permission-mode bypassPermissions` — auto-approves all tool calls

**Optional flags (layer as needed):**
- `--bare` — faster startup: skips hooks, LSP, plugin sync, auto-memory, CLAUDE.md discovery. **Caveat:** if the target project has a CLAUDE.md with important instructions, omit `--bare` or pass its content via `--append-system-prompt`
- `--no-session-persistence` — skip disk writes for throwaway sessions (disables `--resume`/`--continue`)

```bash
# ❌ Wrong — never use PTY or --dangerously-skip-permissions
bash pty:true command:"claude --dangerously-skip-permissions 'task'"
```

### Bash Tool Parameters

| Parameter    | Type    | Description                                              |
| ------------ | ------- | -------------------------------------------------------- |
| `command`    | string  | The shell command to run                                 |
| `workdir`    | string  | Working directory (agent sees only this folder's context) |
| `background` | boolean | Run in background, returns sessionId for monitoring      |
| `timeout`    | number  | Timeout in seconds (kills process on expiry). **Avoid setting this** — use `background:true` and monitor instead |
| `elevated`   | boolean | Run on host instead of sandbox (if allowed)              |

### Process Tool Actions (for background sessions)

| Action      | Description                                          |
| ----------- | ---------------------------------------------------- |
| `list`      | List all running/recent sessions                     |
| `poll`      | Check if session is still running                    |
| `log`       | Get session output (with optional offset/limit)      |
| `write`     | Send raw data to stdin                               |
| `submit`    | Send data + newline (like typing and pressing Enter) |
| `send-keys` | Send key tokens or hex bytes                         |
| `paste`     | Paste text (with optional bracketed mode)            |
| `kill`      | Terminate the session                                |

---

## Model Control

### Model (`--model`)

| Flag             | Use for                                              |
| ---------------- | ---------------------------------------------------- |
| `--model sonnet` | Fast/cheap: reviews, linting, small fixes            |
| `--model opus`   | Complex: architecture, multi-file refactors, features |
| _(no flag)_      | Uses your Claude Code config default                 |

### Fallback (`--fallback-model`)

```bash
--fallback-model sonnet  # auto-retries on cheaper model if primary overloaded
```

### Effort (`--effort`)

`low` | `medium` | `high` | `max` — controls reasoning depth.

**Combined example:**

```bash
claude --print --permission-mode bypassPermissions \
  --model opus --fallback-model sonnet \
  --effort high \
  'Build a REST API with auth middleware'
```

---

## Quick Start

```bash
# Foreground
bash workdir:~/project command:"claude --print --permission-mode bypassPermissions \
  'Add error handling to the API calls'"

# Background
bash workdir:~/project background:true command:"claude --print --permission-mode bypassPermissions \
  --no-session-persistence 'Build a snake game'"
```

---

## Background Pattern

```bash
# Start agent
bash workdir:~/project background:true command:"claude --print --permission-mode bypassPermissions \
  --no-session-persistence 'Build a snake game'"
# Returns sessionId for tracking

# Monitor progress
process action:log sessionId:XXX

# Check if done
process action:poll sessionId:XXX

# Kill if needed
process action:kill sessionId:XXX
```

**Why workdir matters:** Agent wakes up in a focused directory, doesn't wander off reading unrelated files.

---

## Worktrees

Claude Code has a native `--worktree` flag — no manual `git worktree add` needed:

```bash
# Single issue
claude --print --permission-mode bypassPermissions \
  --worktree fix-issue-78 \
  'Fix issue #78: <description>. Commit when done.'

# Parallel issues (background)
bash workdir:~/project background:true command:"claude --print --permission-mode bypassPermissions \
  --worktree fix-issue-78 --no-session-persistence \
  'Fix issue #78: <description>. Commit and push.'"

bash workdir:~/project background:true command:"claude --print --permission-mode bypassPermissions \
  --worktree fix-issue-99 --no-session-persistence \
  'Fix issue #99: <description>. Commit and push.'"

# Monitor
process action:list

# Create PRs after fixes
gh pr create --repo user/repo --head fix-issue-78 --title "fix: ..." --body "..."
```

For advanced control (custom base branch, specific temp directory), manual worktree creation still works:

```bash
git worktree add -b fix/issue-78 /tmp/issue-78 main
bash workdir:/tmp/issue-78 background:true command:"claude --print --permission-mode bypassPermissions \
  --no-session-persistence 'Fix issue #78'"
# Cleanup: git worktree remove /tmp/issue-78
```

---

## Reviewing PRs

**Never review PRs in OpenClaw's own project folder!** Clone to temp or use worktree.

```bash
# Clone to temp for safe review
REVIEW_DIR=$(mktemp -d)
git clone https://github.com/user/repo.git $REVIEW_DIR
cd $REVIEW_DIR && gh pr checkout 130
bash workdir:$REVIEW_DIR command:"claude --print --permission-mode bypassPermissions \
  --model sonnet \
  'Review the changes in this PR against origin/main. Focus on correctness, security, and performance.'"
# Clean up after: trash $REVIEW_DIR
```

### Batch PR Reviews (parallel)

```bash
git fetch origin '+refs/pull/*/head:refs/remotes/origin/pr/*'

bash workdir:~/project background:true command:"claude --print --permission-mode bypassPermissions \
  --model sonnet --no-session-persistence \
  'Review PR #86. git diff origin/main...origin/pr/86'"

bash workdir:~/project background:true command:"claude --print --permission-mode bypassPermissions \
  --model sonnet --no-session-persistence \
  'Review PR #87. git diff origin/main...origin/pr/87'"

process action:list

# Post results
gh pr comment <PR#> --body "<review content>"
```

---

## Restricting Agent Scope

### Tool restrictions

```bash
# Read-only analysis (no editing)
claude --print --permission-mode bypassPermissions \
  --tools "Bash,Read,Glob,Grep" \
  'Audit this codebase for security vulnerabilities'

# No shell access
claude --print --permission-mode bypassPermissions \
  --disallowed-tools "Bash" \
  'Review and edit only the TypeScript files'
```

### Custom instructions

```bash
# Inject task-specific guidance
claude --print --permission-mode bypassPermissions \
  --append-system-prompt 'Focus only on performance. Ignore style issues.' \
  'Review the changes in this PR'

# Multi-directory access
claude --print --permission-mode bypassPermissions \
  --add-dir ~/shared-libs \
  'Refactor the auth module using the shared library patterns'
```

---

## Structured Output

When the orchestrator needs to parse agent results programmatically:

```bash
# JSON output
claude --print --permission-mode bypassPermissions \
  --output-format json \
  'List all API endpoints in this codebase'

# Validated structured output
claude --print --permission-mode bypassPermissions \
  --output-format json \
  --json-schema '{"type":"object","properties":{"endpoints":{"type":"array","items":{"type":"object","properties":{"method":{"type":"string"},"path":{"type":"string"}}}}}}' \
  'List all API endpoints as structured JSON'
```

---

## Error Handling & Debugging

### Failure modes

| Failure            | Response                                                              |
| ------------------ | --------------------------------------------------------------------- |
| Agent hangs        | `process action:kill sessionId:XXX`, respawn with clearer prompt      |
| Wrong result       | Respawn with more specific prompt, or ask user for direction          |
| API/tool error     | Check `--debug-file` output, retry or escalate                       |

**Never silently take over and hand-write code.** If the agent fails, report back and ask.

### Debugging

```bash
claude --print --permission-mode bypassPermissions \
  --debug-file /tmp/agent-debug.log \
  'Your task here'
# Then: cat /tmp/agent-debug.log
```

### Session resumption

When `--no-session-persistence` was NOT used, you can resume:

```bash
claude --continue                # resume most recent conversation
claude --resume <session-id>     # resume specific session
```

---

## Rules

1. **Always use `--print --permission-mode bypassPermissions`** — never run interactively
2. **Never set a timeout** — use `background:true` and monitor with `process action:poll/log`. Let Claude Code finish naturally
3. **Orchestrator mode:** do NOT hand-code patches yourself — delegate to Claude Code. If the agent fails/hangs, respawn or ask the user, but don't silently take over
4. **Be patient** — don't kill sessions because they're "slow"
5. **Monitor with process:log** — check progress without interfering
6. **Parallel is OK** — run many Claude Code processes at once for batch work
7. **`--bare` caveat** — omit if the target project has a CLAUDE.md the agent should follow
8. **NEVER start Claude Code inside your OpenClaw state directory** (`$OPENCLAW_STATE_DIR`, default `~/.openclaw`)
9. **NEVER checkout branches in ~/Projects/openclaw/** — that's the LIVE OpenClaw instance!

---

## Progress Updates (Critical)

When you spawn coding agents in the background, keep the user in the loop.

- Send 1 short message when you start (what's running + where).
- Then only update again when something changes:
  - a milestone completes (build finished, tests passed)
  - the agent asks a question / needs input
  - you hit an error or need user action
  - the agent finishes (include what changed + where)
- If you kill a session, immediately say you killed it and why.

This prevents the user from seeing only "Agent failed before reply" and having no idea what happened.

---

## Auto-Notify on Completion

For long-running background tasks, append a wake trigger so OpenClaw gets notified immediately:

```
... your task here.

When completely finished, run this command to notify me:
openclaw system event --text "Done: [brief summary of what was built]" --mode now
```

**Example:**

```bash
bash workdir:~/project background:true command:"claude --print --permission-mode bypassPermissions \
  --no-session-persistence \
  'Build a REST API for todos.

When completely finished, run: openclaw system event --text \"Done: Built todos REST API with CRUD endpoints\" --mode now'"
```

---

## Note: CLAUDE_CODE_NO_FLICKER

`CLAUDE_CODE_NO_FLICKER=1` is a terminal renderer feature for interactive Claude Code sessions. This skill uses `--print` mode exclusively (non-interactive, headless) — no terminal rendering occurs. The flag has no effect here.
