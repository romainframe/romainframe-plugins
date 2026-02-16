# romainframe-plugins

**A community marketplace of plugins for Claude Code.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Browse, install, and share plugins that extend Claude Code with new skills, agents, commands, and hooks.

---

## Quick Start

Add this marketplace to your Claude Code installation:

```
/plugin marketplace add romainframe/romainframe-plugins
```

Once added, you can browse and install any plugin from this collection.

---

## Available Plugins

| Plugin | Description | Category | Install |
|--------|-------------|----------|---------|
| — | — | — | — |

Plugins coming soon -- check back or contribute your own!

---

## Installing a Plugin

To install a plugin from this marketplace, use the following pattern:

```
/plugin install <plugin-name>@romainframe-plugins
```

Replace `<plugin-name>` with the name of the plugin you want to install.

---

## Plugin Structure

Each plugin lives in the `plugins/` directory and follows this layout:

```
plugins/<plugin-name>/
├── .claude-plugin/
│   └── plugin.json
├── skills/           # Optional
├── agents/           # Optional
├── commands/         # Optional
├── hooks/            # Optional
└── README.md
```

- **plugin.json** -- Required. Declares the plugin name, version, description, and any dependencies.
- **skills/** -- Skill definitions that extend Claude Code's capabilities.
- **agents/** -- Custom agent configurations.
- **commands/** -- Slash commands that users can invoke directly.
- **hooks/** -- Lifecycle hooks that run at specific points during Claude Code sessions.
- **README.md** -- Documentation for the plugin, including usage examples and configuration.

---

## Contributing

Contributions are welcome. Whether you want to share a plugin you have built, improve an existing one, or fix a bug, see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get started.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
