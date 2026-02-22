# git-workflow

Git workflow automation: smart commits, PR creation, code review, and security guards.

## What's Included

- **7 commands**: commit, ship, pr-description, pr-review, pr-review-claudit, add-allowlist, apply-thinking-to
- **1 agent**: code-review
- **2 hooks**: security-block (PreToolUse), commit-reminder (PreToolUse)

## Install

```
/plugin install git-workflow@architg-plugins
```

## Commands

| Command | Description |
|---------|-------------|
| `/commit` | Smart commit with conventional message generation |
| `/ship` | Chain commit → push → PR in one command |
| `/pr-description` | Generate PR descriptions from branch diff |
| `/pr-review` | Multi-agent code review |
| `/pr-review-claudit` | PR review with inline comment submission via claudit |
| `/add-allowlist` | Add tool permissions to settings.json |
| `/apply-thinking-to` | Apply extended thinking to prompts |

## Hooks

### security-block.py (PreToolUse)

Blocks dangerous commands and protects sensitive files:

- **Blocked commands**: `rm -rf`, fork bombs, `curl | sh`, `mkfs`, `dd if=`
- **Protected files**: `.env`, `.git/`, credentials, secrets, SSH keys, `.pem`, `.key`

### commit-reminder (PreToolUse)

Adds context before `git commit` commands reminding to run tests and format code first.

## Requirements

- `gh` CLI for PR operations
- `git` (obviously)
