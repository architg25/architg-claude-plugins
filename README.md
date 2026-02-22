# architg-claude-plugins

A curated collection of Claude Code plugins for git workflows, development tooling, documentation, and Spotify platform engineering.

## Plugins

| Plugin | What it does | Components |
|--------|-------------|------------|
| **git-workflow** | Smart commits, PR creation/review, security guards | 7 commands, 1 agent, 2 hooks |
| **dev-toolkit** | Planning, research, refactoring, code simplification, context management | 10 commands, 7 skills, 5 agents, 2 hooks |
| **docs-and-design** | RFC writing/review, feedback docs, architecture explanations, UX design | 5 commands, 1 skill, 2 agents |
| **spotify-platform** | Apollo, Backstage, K8s, ML serving, experimentation, data endpoints | 13 skills |

## Installation

### Add the marketplace

```
/plugin marketplace add architg/claude-plugins
```

### Install individual plugins

```
/plugin install git-workflow@architg-plugins
/plugin install dev-toolkit@architg-plugins
/plugin install docs-and-design@architg-plugins
/plugin install spotify-platform@architg-plugins
```

### Verify installation

```
/plugin list
```

## Plugin Details

### git-workflow

For any dev shipping code. Automates the commit-push-PR cycle with security guardrails.

**Commands:**
- `/commit` - Smart commit with conventional message generation
- `/ship` - Chain commit, push, and PR creation in one command
- `/pr-description` - Generate comprehensive PR descriptions from diffs
- `/pr-review` - Multi-agent code review with domain-specific analysis
- `/pr-review-claudit` - PR review with inline comment submission
- `/add-allowlist` - Add permissions to settings.json allowlist
- `/apply-thinking-to` - Apply extended thinking to prompts

**Agent:** `code-review` - Specialized code review subagent

**Hooks:**
- `security-block.py` (PreToolUse) - Blocks dangerous commands (rm -rf, fork bombs, piped curl-to-shell) and protects sensitive files (.env, credentials, keys)
- Commit reminder (PreToolUse) - Reminds to run tests before committing

### dev-toolkit

For devs doing deep feature work. Planning, research, batch operations, and code quality.

**Commands:**
- `/create-plan` - Create implementation plans from tickets or requirements
- `/implement-plan` - Execute approved plans phase by phase
- `/validate-plan` - Validate plan completeness and feasibility
- `/research-problem` - Deep research with multi-source investigation
- `/batch-operations-prompt` - Batch operations across multiple files
- `/convert-to-todowrite-tasklist-prompt` - Convert prompts to TodoWrite format
- `/tidy` - Comprehensive code tidy-up with tests and simplification
- `/refactor-code` - Refactoring analysis and execution
- `/cleanup-context` - Memory bank context optimization
- `/innitbruv` - Initialize project with CLAUDE.md and documentation

**Skills:**
- `code-simplification-common` - Cross-language simplification patterns
- `java-simplification-patterns` - Java-specific refactoring patterns
- `python-simplification-patterns` - Python-specific refactoring patterns
- `scala-simplification-patterns` - Scala-specific refactoring patterns
- `migrate-to-junit5` - JUnit 4 to JUnit 5 migration
- `skill-creator` - Guide for creating new skills
- `google-docs` - Google Docs CRUD operations

**Agents:** `context-gathering`, `context-refinement`, `code-searcher`, `logging`, `memory-bank-synchronizer`

**Hooks:**
- `session-context.sh` (SessionStart) - Loads git status, branch info, and TODOs on session start
- `auto-format.sh` (PostToolUse) - Auto-formats files after edits (Python/JS/TS/Scala/Java)

**Dependencies (optional):** `ruff`/`black`, `prettier`, `sbt`, `mvn`

### docs-and-design

For tech leads and RFC writers. Documentation and architecture communication.

**Commands:**
- `/write-rfc` - Write high-quality RFCs
- `/rfc-review` - Comprehensive RFC review with specialized subagents
- `/write-feedback` - Transform notes into polished feedback documents
- `/create-readme-section` - Generate README sections
- `/explain-architecture-pattern` - Explain architecture patterns clearly

**Skill:** `google-docs-visual-formatter` - Automated visual comparison and formatting correction for Google Docs

**Agents:** `service-documentation`, `ux-design-expert`

**Dependencies (optional):** `playwright`, `odiff`

### spotify-platform

For Spotify engineers. Platform-specific skills covering the Spotify tech stack.

**Skills:**
- `apollo-configuration` - HOCON/.conf patterns for Apollo services
- `backstage-techdocs` - Read Backstage techdocs by URL
- `data-endpoints` - View data, check partitions, validate PII
- `decibel` - Key-value SDK patterns for Cloud Bigtable
- `experimentation-patterns` - A/B testing and experiment setup
- `exposure-filtering` - Experiment exposure filtering
- `java-ml-serving-patterns` - Salem/Fonzie ML serving from Java
- `kubernetes-deployments` - K8s deployment patterns for Apollo services
- `locus-caching` - Managed Memcached caching patterns
- `ml-model-patterns` - ML model architecture and training patterns
- `mma-templates` - Grafana dashboards and alerts
- `moshpit` - Load testing configuration
- `rcs-patterns` - Remote configuration service patterns

## License

MIT
