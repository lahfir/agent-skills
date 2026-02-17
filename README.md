# Agent Skills

Custom agent skills for Claude Code, Codex, and other AI coding agents.

## Available Skills

| Skill | Description |
|-------|-------------|
| **progress-report** | Generate polished, stakeholder-ready progress reports as PDF. Gathers project metrics, captures live dashboard screenshots, and builds a professional report with charts, tables, and visualizations. |

## Install

```bash
# Install all skills globally
npx skills add lahfir/agent-skills -g

# Install a specific skill
npx skills add lahfir/agent-skills --skill progress-report -g

# Install to current project only
npx skills add lahfir/agent-skills --skill progress-report
```

## Usage

After installation, invoke the skill in your AI coding agent:

```
/progress-report
```

The skill supports three report scopes:
- **Full project** — All phases, architecture, security, metrics, screenshots
- **Feature / phase** — Focused on a single feature or current branch
- **Sprint / weekly** — Recent activity summary

## Creating Your Own Skills

```bash
npx skills init my-skill
```
