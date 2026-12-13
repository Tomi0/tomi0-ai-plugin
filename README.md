# tomi0-ai-plugin

A personal [Claude Code](https://claude.com/claude-code) plugin that bundles the agents, skills, commands, MCP servers and workflows I use to speed up my day-to-day development.

## Purpose

Every project ends up needing the same helpers: the same review checklist, the same scaffolding steps, the same prompts for planning or debugging. This plugin keeps them in one versioned place, so that:

- **Repetitive work is automated.** Common tasks become one slash command or skill instead of a prompt I retype.
- **Setup is consistent.** One install gives every project and machine the same tooling.
- **The tooling can grow.** New ideas start as a quick experiment and are added to the plugin once they prove useful.

## What it will contain

| Component | Description |
|---|---|
| **Agents** | Specialized subagents for focused tasks, such as code review, planning, testing or research. |
| **Skills** | Packaged instructions Claude loads when a task matches, such as project conventions or framework-specific know-how. |
| **Commands** | Slash commands for frequent actions, such as `/scaffold` or `/release`. |
| **MCP servers** | Integrations with external tools and services that Claude can call directly. |
| **Hooks & workflows** | Automated behavior on Claude Code events, such as formatting, linting or checks before and after tool calls. |

## Status

🚧 Early stage. The project structure and first components are still being defined.

## Installation

From Claude Code, add this repo as a local marketplace and install the plugin:

```
/plugin marketplace add /path/to/tomi0-ai-plugin
/plugin install tomi0-ai-plugin@tomi0-marketplace
```

## Structure

```
.claude-plugin/
  plugin.json        # Plugin manifest
  marketplace.json   # Local marketplace so the plugin can be installed
.mcp.json            # MCP servers (GitHub)
agents/
  developer.md       # General-purpose developer agent
  reviewer.md        # Code reviewer that checks changes are correct
commands/
  implement.md       # /implement <issue>: branch, develop, review and fix a GitHub issue
skills/
  read-github-issue/ # Reads a GitHub issue by number and owner/repo
```

## Configuration

The GitHub MCP server needs a personal access token in your environment:

```
export GITHUB_PERSONAL_ACCESS_TOKEN=<your token>
```
