# CLAUDE.md - AI Assistant Guide for awesome-claude-skills

This document provides comprehensive guidance for AI assistants working with the awesome-claude-skills repository.

## Project Overview

**awesome-claude-skills** is a curated collection of practical Claude Skills maintained by ComposioHQ. Skills are customizable workflows that teach Claude how to perform specific tasks across Claude.ai, Claude Code, and the Claude API.

- **License**: Apache 2.0 (individual skills may have different licenses)
- **Owner**: ComposioHQ (tech@composio.dev)

## Repository Structure

```
awesome-claude-skills/
├── .claude-plugin/
│   └── marketplace.json      # Plugin registry for skill discovery
├── README.md                  # Main documentation and skill catalog
├── CONTRIBUTING.md            # Contribution guidelines
├── CLAUDE.md                  # This file - AI assistant guidance
│
├── [skill-name]/              # Individual skill directories
│   ├── SKILL.md               # Required: Skill instructions and metadata
│   ├── LICENSE.txt            # Optional: Skill-specific license
│   ├── scripts/               # Optional: Helper scripts
│   ├── templates/             # Optional: Document templates
│   └── resources/             # Optional: Reference files (fonts, assets)
│
├── connect-apps-plugin/       # Claude Code plugin for app integrations
│   ├── .claude-plugin/
│   ├── commands/
│   └── README.md
│
└── document-skills/           # Nested skill collection for document processing
    ├── docx/
    ├── pdf/
    ├── pptx/
    └── xlsx/
```

## Skill Categories

Skills are organized into these categories in README.md:

| Category | Description |
|----------|-------------|
| Document Processing | Word, PDF, PowerPoint, Excel manipulation |
| Development & Code Tools | Artifacts, testing, MCP builders, git workflows |
| Data & Analysis | CSV analysis, database queries, research |
| Business & Marketing | Brand guidelines, lead research, competitive analysis |
| Communication & Writing | Content writing, meeting analysis, brainstorming |
| Creative & Media | Canvas design, image enhancement, video, GIFs |
| Productivity & Organization | File organization, invoices, resumes |
| Collaboration & Project Management | Git workflows, Google Workspace |
| Security & Systems | Forensics, threat hunting |

## SKILL.md File Format

Every skill requires a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: skill-name
description: One-sentence description of what this skill does and when to use it.
license: Complete terms in LICENSE.txt  # Optional
---

# Skill Name

Detailed description of the skill's purpose and capabilities.

## When to Use This Skill

- Use case 1
- Use case 2

## What This Skill Does

1. **Capability 1**: Description
2. **Capability 2**: Description

## How to Use

### Basic Usage
[Example prompts]

### Advanced Usage
[Complex examples]

## Example

**User**: "Example prompt"

**Output**:
[Show what the skill produces]

## Tips

- Tip 1
- Tip 2
```

## Key Conventions

### Naming Conventions

- **Skill directories**: Use lowercase with hyphens (e.g., `brand-guidelines`, `mcp-builder`)
- **Files**: SKILL.md (required), LICENSE.txt, README.md (for plugins)
- **Scripts**: Use descriptive names with `.sh` extension (e.g., `init-artifact.sh`, `bundle-artifact.sh`)

### Skill Requirements

All skills must:

1. **Solve a real problem** - Based on actual usage, not theoretical applications
2. **Be well-documented** - Include clear instructions, examples, and use cases
3. **Be accessible** - Written for non-technical users when possible
4. **Include examples** - Show practical, real-world usage
5. **Be tested** - Verify across Claude.ai, Claude Code, and/or API
6. **Be safe** - Confirm before destructive operations
7. **Be portable** - Work across Claude platforms when applicable

### Design Guidelines (for visual skills)

From artifacts-builder skill:
> To avoid "AI slop", avoid using excessive centered layouts, purple gradients, uniform rounded corners, and Inter font.

## Marketplace Configuration

The `.claude-plugin/marketplace.json` file registers skills for discovery:

```json
{
  "$schema": "https://anthropic.com/claude-code/marketplace.schema.json",
  "name": "awesome-claude-skills",
  "version": "1.0.0",
  "description": "A curated marketplace of practical Claude Skills",
  "owner": {
    "name": "ComposioHQ",
    "email": "tech@composio.dev"
  },
  "plugins": [
    {
      "name": "skill-name",
      "description": "Skill description",
      "source": "./skill-name",
      "category": "category-name"
    }
  ]
}
```

**Category values**: `business-marketing`, `communication-writing`, `creative-media`, `development`, `productivity-organization`

## Common Development Tasks

### Adding a New Skill

1. Create a new directory with the skill name (lowercase, hyphenated)
2. Create `SKILL.md` with proper YAML frontmatter
3. Add optional LICENSE.txt if different from Apache 2.0
4. Add optional scripts/, templates/, resources/ directories
5. Update README.md in the appropriate category section (alphabetical order)
6. Add entry to `.claude-plugin/marketplace.json`

### Modifying an Existing Skill

1. Read the existing SKILL.md to understand current functionality
2. Maintain the existing structure and formatting
3. Update any related README.md entries if the description changes
4. Update marketplace.json if the description changes

### README.md Skill Entry Format

```markdown
- [Skill Name](./skill-name/) - One-sentence description. *By [@username](https://github.com/username)* (if external)
```

For external skills (hosted elsewhere):
```markdown
- [Skill Name](https://github.com/owner/repo/tree/main/path) - Description. *By [@username](https://github.com/username)*
```

## Technology Stack (for artifacts-builder)

When working with the artifacts-builder skill:

- **Stack**: React 18 + TypeScript + Vite + Parcel (bundling) + Tailwind CSS 3.4.1 + shadcn/ui
- **Requirements**: Node.js 18+, pnpm
- **Path aliases**: `@/` maps to `./src/*`
- **40+ shadcn/ui components** pre-installed

### Artifact Build Process

1. `scripts/init-artifact.sh <project-name>` - Initialize project
2. Develop in the generated React project
3. `scripts/bundle-artifact.sh` - Bundle to single HTML file
4. Share `bundle.html` as Claude artifact

## Plugin Structure (connect-apps-plugin)

For Claude Code plugins:

```
plugin-name/
├── .claude-plugin/
│   └── manifest.json
├── commands/
│   └── [command-files]
└── README.md
```

## External Skills Referenced

The README.md references many external skills hosted in other repositories:

- [anthropics/skills](https://github.com/anthropics/skills) - Official Anthropic skills
- [obra/superpowers](https://github.com/obra/superpowers) - Git workflows, TDD, brainstorming
- [mhattingpete/claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace) - Engineering workflows
- [sanjay3290/ai-skills](https://github.com/sanjay3290/ai-skills) - Google Workspace, Jules, Postgres
- [NeoLabHQ/context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit) - Architecture, prompt engineering

## Common Patterns

### Skill with Scripts

```
skill-name/
├── SKILL.md
├── LICENSE.txt
└── scripts/
    ├── main-script.sh
    └── helper-files.tar.gz
```

### Skill with Resources

```
skill-name/
├── SKILL.md
├── LICENSE.txt
└── resources/
    ├── fonts/
    └── templates/
```

### Nested Skill Collection

```
collection-name/
├── skill-a/
│   ├── SKILL.md
│   └── ...
├── skill-b/
│   ├── SKILL.md
│   └── ...
```

## Pull Request Guidelines

When contributing:

1. **Branch naming**: `add-skill-name`
2. **Commit message**: `Add [Skill Name] skill`
3. **PR title**: `Add [Skill Name] skill`
4. **PR description** should include:
   - What problem it solves
   - Who uses this workflow
   - Attribution/inspiration source
   - Example of how it's used

## Testing Skills

Skills should be tested across:

1. **Claude.ai** - Via skill icon in chat interface
2. **Claude Code** - Place in `~/.config/claude-code/skills/`
3. **Claude API** - Via Skills API with `skills=["skill-id-here"]`

## Important Notes for AI Assistants

1. **Read before editing**: Always read SKILL.md files before making modifications
2. **Preserve formatting**: Maintain existing YAML frontmatter structure
3. **Alphabetical ordering**: Skills in README.md are listed alphabetically within categories
4. **No emojis in README entries**: Follow existing format exactly
5. **Attribution matters**: Always credit original sources when adding skills based on others' workflows
6. **License awareness**: Check individual skill LICENSE.txt files - they may differ from the repo's Apache 2.0 license
7. **Keep descriptions concise**: One sentence for README entries, detailed explanations in SKILL.md
