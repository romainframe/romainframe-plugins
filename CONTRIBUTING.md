# Contributing to romainframe-plugins

Thank you for your interest in contributing to the Claude Code plugin marketplace. This guide walks you through everything you need to create a plugin and submit it for inclusion.

Contributions of all kinds are welcome: new plugins, improvements to existing ones, bug fixes, and documentation updates.

---

## Table of Contents

- [Creating a Plugin](#creating-a-plugin)
- [Plugin Directory Structure](#plugin-directory-structure)
- [Writing plugin.json](#writing-pluginjson)
- [Adding Optional Directories](#adding-optional-directories)
- [Writing a Plugin README](#writing-a-plugin-readme)
- [Registering in marketplace.json](#registering-in-marketplacejson)
- [Naming Conventions](#naming-conventions)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [PR Checklist](#pr-checklist)

---

## Creating a Plugin

Follow these steps to create and register a new plugin.

### 1. Fork and Clone

Fork this repository, then clone your fork locally:

```bash
git clone git@github.com:<your-username>/romainframe-plugins.git
cd romainframe-plugins
```

### 2. Create Your Plugin Directory

Create a new directory under `plugins/` with your plugin name:

```bash
mkdir -p plugins/<your-plugin-name>/.claude-plugin
```

### 3. Add the Required Files

At minimum, every plugin needs:

- `.claude-plugin/plugin.json` -- the plugin manifest
- `README.md` -- documentation for your plugin

### 4. Add Optional Directories

Add any of the following directories depending on what your plugin provides:

- `skills/` -- Skill definitions that extend Claude Code's capabilities
- `agents/` -- Custom agent configurations
- `commands/` -- Slash commands users can invoke directly
- `hooks/` -- Lifecycle hooks that run at specific points during Claude Code sessions

### 5. Register in marketplace.json

Add your plugin entry to `.claude-plugin/marketplace.json` at the repository root.

### 6. Open a Pull Request

Push your branch and open a PR against this repository.

---

## Plugin Directory Structure

Every plugin lives under `plugins/<plugin-name>/` and follows this layout:

```
plugins/<plugin-name>/
├── .claude-plugin/
│   └── plugin.json        # Required
├── skills/                 # Optional
├── agents/                 # Optional
├── commands/               # Optional
├── hooks/                  # Optional
└── README.md               # Required
```

Only include the optional directories that your plugin actually uses. Do not create empty directories.

---

## Writing plugin.json

Create `.claude-plugin/plugin.json` inside your plugin directory with the following format:

```json
{
  "name": "your-plugin-name",
  "description": "What your plugin does",
  "version": "1.0.0",
  "author": {
    "name": "Your Name",
    "email": "your@email.com"
  }
}
```

**Required fields:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Plugin name, must match your directory name |
| `description` | string | A short, clear summary of what the plugin does |
| `version` | string | Semantic version (e.g., `1.0.0`) |
| `author.name` | string | Your name or handle |
| `author.email` | string | Your contact email |

The `name` field must exactly match the directory name under `plugins/`.

---

## Adding Optional Directories

### skills/

Skill definitions that give Claude Code new capabilities. Each skill is typically a markdown file describing the skill's purpose, behavior, and any constraints.

### agents/

Custom agent configurations that define specialized agent personas or workflows.

### commands/

Slash commands that users can invoke directly in their Claude Code sessions (e.g., `/my-command`).

### hooks/

Lifecycle hooks that run automatically at specific points, such as before a commit or after a file is saved.

---

## Writing a Plugin README

Every plugin must include a `README.md` at its root. A good plugin README includes:

- **What the plugin does** -- a brief description
- **Installation** -- how to install it from this marketplace
- **Usage** -- examples showing how to use the plugin's features
- **Configuration** -- any settings or environment variables the plugin requires

Keep it practical. Show real usage examples rather than abstract descriptions.

---

## Registering in marketplace.json

After creating your plugin, register it in the root-level marketplace file at `.claude-plugin/marketplace.json`.

Add an entry to the `plugins` array:

```json
{
  "name": "your-plugin-name",
  "description": "What your plugin does",
  "version": "1.0.0",
  "author": {
    "name": "Your Name",
    "email": "your@email.com"
  },
  "source": "./plugins/your-plugin-name",
  "category": "development"
}
```

**Required fields:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Must match the plugin directory name and plugin.json name |
| `description` | string | Same description as in plugin.json |
| `version` | string | Same version as in plugin.json |
| `author` | object | Same author info as in plugin.json |
| `source` | string | Relative path to the plugin directory (e.g., `./plugins/your-plugin-name`) |
| `category` | string | One of the valid categories listed below |

### Valid Categories

| Category | Description |
|----------|-------------|
| `development` | Code generation, refactoring, language tools |
| `productivity` | Workflow automation, time-saving utilities |
| `security` | Security scanning, vulnerability detection, secrets management |
| `testing` | Test generation, test runners, coverage tools |
| `monitoring` | Logging, observability, performance tracking |
| `design` | UI/UX, design systems, accessibility |
| `database` | Database management, migrations, query tools |
| `deployment` | CI/CD, infrastructure, release management |
| `learning` | Tutorials, documentation helpers, code explanation |

Choose the single most relevant category for your plugin.

---

## Naming Conventions

Follow these rules when naming your plugin:

- Use **lowercase** letters only
- Use **kebab-case** for multi-word names (e.g., `git-review`, `test-runner`)
- Be **descriptive** -- the name should hint at what the plugin does
- Avoid generic names like `utils` or `helper`
- Do not include `claude` or `plugin` in the name (the context already implies both)

Good examples: `commit-lint`, `pr-review`, `sql-explain`, `api-mock`

Bad examples: `MyPlugin`, `claude_utils`, `tool1`, `misc`

---

## Submitting a Pull Request

1. Create a feature branch from `main`:
   ```bash
   git checkout -b add-plugin/<your-plugin-name>
   ```

2. Add your plugin directory, plugin.json, README, and any skill/agent/command/hook files.

3. Add your entry to `.claude-plugin/marketplace.json`.

4. Commit your changes with a clear message:
   ```bash
   git commit -m "feat: add <your-plugin-name> plugin"
   ```

5. Push and open a pull request against this repository.

---

## PR Checklist

Before submitting, verify that your pull request meets all of the following requirements:

- [ ] Plugin directory follows the standard structure (`plugins/<plugin-name>/`)
- [ ] `plugin.json` has all required fields (`name`, `description`, `version`, `author`)
- [ ] Entry added to `.claude-plugin/marketplace.json` with matching name, version, and valid category
- [ ] Plugin has a `README.md` with description, installation, and usage sections
- [ ] No secrets or credentials committed (API keys, tokens, passwords, private keys)

---

## Questions

If something in this guide is unclear or you run into issues, open an issue on this repository. We are happy to help.
