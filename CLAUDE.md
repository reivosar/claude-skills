# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repository is a Claude Code skill bundle — a collection of custom `SKILL.md` files that extend Claude Code's capabilities. Skills are distributed via the Claude Code plugin/marketplace system and are auto-discovered by Claude Code when the plugin is installed.

## Repository Structure

```
claude-skills/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata (required for marketplace distribution)
└── skills/
    └── <skill-name>/
        ├── SKILL.md          # Required — skill definition and instructions
        ├── references/       # Optional — detailed docs loaded as needed
        ├── examples/         # Optional — working code examples
        └── scripts/          # Optional — executable utilities
```

## Skill Anatomy

Each skill is a directory under `skills/` containing at minimum a `SKILL.md`.

### SKILL.md Frontmatter

```yaml
---
name: skill-name
description: This skill should be used when the user asks to "phrase 1", "phrase 2", or "phrase 3".
version: 0.1.0
user-invocable: true          # optional — expose as /skill-name slash command
allowed-tools:                # optional — restrict available tools
  - Read
  - Bash(ls *)
---
```

- `description` determines when Claude auto-loads the skill — be specific with quoted trigger phrases
- Use **third person** in description: `"This skill should be used when..."` not `"Use this skill when..."`

### SKILL.md Body

- Write in **imperative/infinitive form**: `"Validate the input"` not `"You should validate the input"`
- Target **1,500–2,000 words**; hard cap at 5,000 words
- Move detailed content to `references/` files; reference them explicitly in SKILL.md
- Core concepts, essential workflows, and pointers to bundled resources belong here

### Bundled Resources

| Directory | Purpose | Loaded |
|-----------|---------|--------|
| `references/` | Detailed docs, schemas, API refs, patterns | On demand by Claude |
| `examples/` | Complete, runnable working examples | On demand by Claude |
| `scripts/` | Utility/validation scripts (Python, Bash, etc.) | Executed without reading into context |

Always reference bundled resources explicitly in SKILL.md so Claude knows they exist.

## Plugin Manifest

`plugin.json` declares the plugin for marketplace distribution:

```json
{
  "name": "claude-skills",
  "description": "Brief description of what these skills provide.",
  "author": {
    "name": "Your Name"
  }
}
```

## Testing Skills Locally

```bash
# Launch Claude Code with this plugin loaded
cc --plugin-dir /path/to/claude-skills

# Then ask questions that should trigger each skill
# Verify skill loads and responds correctly
```

## Writing Conventions

**Description (frontmatter)** — third person with specific trigger phrases:
```yaml
# Good
description: This skill should be used when the user asks to "create a migration", "add a database table", or "write a schema change".

# Bad
description: Use this skill when working with databases.
```

**Body** — imperative form, no second person:
```
# Good
Parse the config file before running.
Validate input at system boundaries.

# Bad
You should parse the config file.
Claude needs to validate input.
```

**Progressive disclosure** — keep SKILL.md lean; push detailed reference material to `references/`:
- Core overview + essential procedures → SKILL.md
- Detailed patterns, advanced techniques, API specs → `references/`
- Working code to copy/adapt → `examples/`
- Validation/automation utilities → `scripts/`

## Validation Checklist

Before committing a new or updated skill:

- [ ] `SKILL.md` exists with valid YAML frontmatter (`name`, `description`)
- [ ] Description uses third person and includes specific trigger phrases
- [ ] Body uses imperative form (not second person)
- [ ] Body is ≤ 5,000 words (ideally 1,500–2,000)
- [ ] All files referenced in SKILL.md actually exist
- [ ] Scripts in `scripts/` are executable (`chmod +x`)
- [ ] Skill triggers on expected user queries when tested locally
