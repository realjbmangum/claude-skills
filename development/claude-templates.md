# Claude Code Templates

> Quick reference for installing pre-built agents, commands, hooks, MCPs, and skills using the aitmpl.com ecosystem

---

## When to Use

- Setting up a new Claude Code project quickly
- Adding pre-built agents, skills, or MCP servers
- Exploring what community templates are available
- Running diagnostics on your Claude Code setup

## Trigger Phrases

- "claude templates"
- "install a template"
- "claude code templates"
- "aitmpl"

---

## Quick Start

```bash
# Interactive menu - browse and install components
npx claude-code-templates@latest

# Stack Builder - install curated bundles
npx claude-code-templates@latest stack-builder
```

---

## Component Categories

### Agents
Pre-built agent configurations (CLAUDE.md patterns, personas, workflows).

```bash
npx claude-code-templates@latest agents
```

### Commands
Custom slash commands for Claude Code.

```bash
npx claude-code-templates@latest commands
```

### Settings
Pre-configured settings profiles (permissions, model preferences, etc.).

```bash
npx claude-code-templates@latest settings
```

### Hooks
Shell commands that execute on Claude Code events (pre-commit, post-tool, etc.).

```bash
npx claude-code-templates@latest hooks
```

### MCP Servers
Model Context Protocol server configurations for external tool integrations.

```bash
npx claude-code-templates@latest mcps
```

### Skills
Reusable skill files (like the ones in this repo).

```bash
npx claude-code-templates@latest skills
```

---

## Stack Builder

The Stack Builder installs curated bundles of components for specific workflows:

```bash
npx claude-code-templates@latest stack-builder
```

This walks you through selecting a pre-configured stack (e.g., "Full-Stack Web Dev", "Data Science", "DevOps") and installs all relevant agents, commands, hooks, MCPs, and skills at once.

---

## Diagnostic Tools

```bash
# Health check - verify Claude Code setup
npx claude-code-templates@latest health

# Analytics - session stats and usage
npx claude-code-templates@latest analytics

# Conversation monitor
npx claude-code-templates@latest monitor
```

---

## Where Templates Get Installed

| Component | Install Location |
|-----------|-----------------|
| Agents | `.claude/agents/` |
| Commands | `.claude/commands/` |
| Settings | `.claude/settings.json` |
| Hooks | `.claude/hooks/` |
| MCPs | `.claude/mcp.json` |
| Skills | `skills/` or `.claude/skills/` |

---

## Resources

- **Website:** [aitmpl.com](https://aitmpl.com)
- **npm:** `claude-code-templates`
- **Usage:** Always use `@latest` to get the newest templates

---

## Output Checklist

- [ ] Ran `npx claude-code-templates@latest` successfully
- [ ] Selected and installed desired components
- [ ] Verified installed files in correct locations
- [ ] Tested that installed components work with Claude Code
