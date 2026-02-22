# docs-and-design

Documentation and design: RFC writing and review, feedback documents, README generation, architecture explanations, and UX design guidance.

## What's Included

- **5 commands**: write-rfc, rfc-review, write-feedback, create-readme-section, explain-architecture-pattern
- **1 skill**: google-docs-visual-formatter
- **2 agents**: service-documentation, ux-design-expert

## Install

```
/plugin install docs-and-design@architg-plugins
```

## Commands

| Command | Description |
|---------|-------------|
| `/write-rfc` | Write high-quality RFCs with structured guidance |
| `/rfc-review` | Comprehensive RFC review using specialized subagents |
| `/write-feedback` | Transform notes into polished feedback documents |
| `/create-readme-section` | Generate README sections for projects |
| `/explain-architecture-pattern` | Explain architecture patterns clearly |

## Skills

### google-docs-visual-formatter

Automated visual comparison and formatting correction for Google Docs. Captures screenshots, compares pixel-by-pixel, and fixes formatting discrepancies.

**Dependencies:**
- `pip install playwright scikit-image`
- `playwright install chromium`
- `npm install -g odiff-bin`

## Agents

- **service-documentation** - Updates CLAUDE.md files and module docs to reflect current implementation
- **ux-design-expert** - UX/UI design guidance including data visualization and Tailwind CSS
