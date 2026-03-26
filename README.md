# Contentstack App Building Skill

An [Agent Skill](https://agentskills.io/) that gives AI coding agents comprehensive knowledge for building Contentstack marketplace apps. Works with Claude Code, Cursor, GitHub Copilot, VS Code, Gemini CLI, Roo Code, and [25+ other tools](https://agentskills.io/).

> **AI Agents: Read [SKILL.md](SKILL.md).** It contains routing rules that direct you to the 1-2 files you need. Do not read all files.

## What's Covered

- **App SDK** — Initialization, all 10 UI locations, Stack/Entry/Field/Frame/Store APIs, events
- **Venus Components** — 115+ React components (Button, Table, Modal, Select, Tabs, etc.) with props
- **Architecture** — Provider pattern, hooks, routing, contexts from the official boilerplate
- **Examples** — Working code for custom fields, sidebar widgets, dashboards, config pages, full-page apps

## Install

### Universal (all agents)

```bash
npx skills add your-username/contentstack-app-building-skill
```

### Claude Code

```bash
claude skill add your-username/contentstack-app-building-skill
```

Or install as a plugin:

```bash
claude plugin add /path/to/contentstack-app-building-skill
```

### Local Testing

```bash
claude --plugin-dir ./contentstack-app-building-skill
```

Then invoke directly:

```
/contentstack-app-building build a custom field that stores color data
/contentstack-app-building add a sidebar widget that shows related entries
/contentstack-app-building set up the app configuration page
```

### Cursor

Place in your project's `.cursor/skills/` directory or install via:

```bash
npx skills add your-username/contentstack-app-building-skill -a cursor
```

## File Structure

```
.claude-plugin/
  plugin.json              # Claude Code plugin manifest
skills/
  contentstack-app-building/
    SKILL.md               # Skill definition with routing table
    references/
      sdk/
        app-sdk.md         # App SDK full API reference
      components/
        venus-components.md # Venus UI component library reference
      patterns/
        architecture.md    # Provider/hook/routing patterns
      examples/
        practical-examples.md # Working code examples
SKILL.md                   # Root skill definition
AGENTS.md                  # Agent instructions (points to SKILL.md)
README.md                  # This file
```

## Key Resources

- [Contentstack App SDK Docs](https://www.contentstack.com/docs/developers/sdks/contentstack-app-sdk/typescript/reference)
- [Venus Components Storybook](https://venus-storybook.contentstack.com/)
- [Contentstack Developer Hub](https://www.contentstack.com/docs/developers/developer-hub)
- [Agent Skills Standard](https://agentskills.io/)

## License

MIT
# contentstack-marketplace-skill
