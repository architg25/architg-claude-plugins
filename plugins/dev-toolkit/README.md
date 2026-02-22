# dev-toolkit

Development toolkit: planning, research, batch operations, code simplification, refactoring, and context management.

## What's Included

- **10 commands**: create-plan, implement-plan, validate-plan, research-problem, batch-operations-prompt, convert-to-todowrite-tasklist-prompt, tidy, refactor-code, cleanup-context, innitbruv
- **7 skills**: code-simplification-common, java/python/scala-simplification-patterns, migrate-to-junit5, skill-creator, google-docs
- **5 agents**: context-gathering, context-refinement, code-searcher, logging, memory-bank-synchronizer
- **2 hooks**: session-context (SessionStart), auto-format (PostToolUse)

## Install

```
/plugin install dev-toolkit@architg-plugins
```

## Hooks

### session-context.sh (SessionStart)

Loads context at session start:
- Current git branch and modified file count
- Recent commits (last 3)
- Active TODOs from TODO.md

### auto-format.sh (PostToolUse)

Auto-formats files after Edit/Write/MultiEdit operations:

| File type | Formatter |
|-----------|-----------|
| `.py` | ruff (fallback: black) |
| `.ts`, `.tsx`, `.js`, `.jsx`, `.json`, `.css`, `.scss`, `.md` | prettier |
| `.scala` | sbt scalafmtAll |
| `.java` | mvn fmt-maven-plugin |

## Optional Dependencies

These are needed for auto-format to work for each language:

- **Python**: `pip install ruff` or `pip install black`
- **JS/TS/Web**: `npm install -g prettier`
- **Scala**: `sbt` with scalafmt plugin configured in project
- **Java**: `mvn` with `com.spotify.fmt:fmt-maven-plugin` in project pom.xml

## Skills

### google-docs

Full CRUD operations on Google Documents. Requires:
- `pandoc`, `jq`
- `pip install google-auth google-auth-httplib2 google-api-python-client`
- `gcloud auth application-default login` with Drive/Docs scopes

### code-simplification-common + language-specific patterns

Cross-language and language-specific code simplification patterns with before/after examples. Used by the `/tidy` and `/refactor-code` commands.

### migrate-to-junit5

Automated JUnit 4 → JUnit 5 migration for Maven projects.

### skill-creator

Guide and scripts for creating new Claude Code skills.
