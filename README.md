# Project Template with Claude Skills

A starter template with 28 pre-bundled [Claude Code](https://claude.ai/code) skills from [awesome-claude-skills](https://github.com/anthropics/awesome-claude-skills).

## Quick Start

1. Use this template to create a new repository
2. Clone your new repository
3. Run `claude` in the project directory
4. Use `/help` to see available skills

## Included Skills

| Skill | Description |
|-------|-------------|
| `/artifacts-builder` | Build artifacts and exports |
| `/brand-guidelines` | Create brand guidelines |
| `/canvas-design` | Design canvas layouts |
| `/changelog-generator` | Generate changelogs |
| `/competitive-ads-extractor` | Extract competitive ad data |
| `/connect` | Connect integrations |
| `/connect-apps` | Connect applications |
| `/content-research-writer` | Research and write content |
| `/developer-growth-analysis` | Analyze developer growth |
| `/document-skills` | Document skills |
| `/domain-name-brainstormer` | Brainstorm domain names |
| `/file-organizer` | Organize files |
| `/image-enhancer` | Enhance images |
| `/internal-comms` | Internal communications |
| `/invoice-organizer` | Organize invoices |
| `/langsmith-fetch` | Fetch from LangSmith |
| `/lead-research-assistant` | Research leads |
| `/mcp-builder` | Build MCP servers |
| `/meeting-insights-analyzer` | Analyze meeting insights |
| `/raffle-winner-picker` | Pick raffle winners |
| `/skill-creator` | Create new skills |
| `/skill-share` | Share skills |
| `/slack-gif-creator` | Create Slack GIFs |
| `/tailored-resume-generator` | Generate tailored resumes |
| `/theme-factory` | Create themes |
| `/twitter-algorithm-optimizer` | Optimize Twitter algorithm |
| `/video-downloader` | Download videos |
| `/webapp-testing` | Test web applications |

## Customization

Edit `.claude/CLAUDE.md` to add project-specific instructions for Claude.

## Adding Custom Skills

Create a new folder in `.claude/skills/` with a `skill.md` file defining your custom skill.

## Note: connect-apps-plugin

The `connect-apps-plugin` is a plugin (not a skill) that requires:
```bash
claude --plugin-dir ~/.claude/awesome-claude-skills/connect-apps-plugin
```
