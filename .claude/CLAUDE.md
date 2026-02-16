# romainframe-plugins

Claude Code plugin marketplace monorepo. Community-contributed plugins that extend Claude Code with skills, agents, commands, and hooks.

## Repository Layout

```
.claude-plugin/marketplace.json   # Marketplace manifest (all plugin entries)
plugins/<name>/                   # Individual plugins
  .claude-plugin/plugin.json      # Plugin manifest (required)
  skills/                         # Skill definitions (optional)
  agents/                         # Agent configurations (optional)
  commands/                       # Slash commands (optional)
  hooks/                          # Lifecycle hooks (optional)
  README.md                       # Plugin documentation (required)
```

## Adding a New Plugin

1. Create `plugins/<plugin-name>/` with at minimum:
   - `.claude-plugin/plugin.json` containing `name`, `description`, `version`, `author.name`, `author.email`
   - `README.md` with description, installation, and usage
2. Add optional directories (`skills/`, `agents/`, `commands/`, `hooks/`) only if the plugin uses them
3. Register the plugin in `.claude-plugin/marketplace.json` by appending to the `plugins` array

## Marketplace Manifest

Located at `.claude-plugin/marketplace.json`. Each entry in the `plugins` array requires:

| Field | Description |
|-------|-------------|
| `name` | Must match plugin directory name and plugin.json name |
| `description` | Short summary of what the plugin does |
| `version` | Semver string matching plugin.json |
| `author` | Object with `name` and `email` |
| `source` | Relative path: `./plugins/<plugin-name>` |
| `category` | One of the valid categories below |

## Valid Categories

`development`, `productivity`, `security`, `testing`, `monitoring`, `design`, `database`, `deployment`, `learning`

## Naming Rules

- Lowercase kebab-case only (e.g., `commit-lint`, `pr-review`)
- Descriptive names; avoid generic terms like `utils`
- Do not include `claude` or `plugin` in the name
