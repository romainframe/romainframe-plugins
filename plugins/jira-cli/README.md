# jira-cli

Claude Code skill for managing Jira using the [jira CLI](https://github.com/ankitpokhrel/jira-cli) by ankitpokhrel.

## Prerequisites

- [jira-cli](https://github.com/ankitpokhrel/jira-cli) installed and configured (`jira me` should return your email)

## What it does

Gives Claude procedural knowledge for operating jira-cli non-interactively:

- **Issue management** — create, view, edit, list, move, assign, comment, link, clone, delete
- **Sprint operations** — list sprints, view current/next/previous sprint issues, add issues to sprints
- **Epic operations** — create epics, add/remove issues from epics
- **Wiki markup** — correct Jira formatting (not markdown) for descriptions and comments
- **Gotcha avoidance** — known pitfalls like `-b` hanging, `--template` not working on edit, `#` not being ordered lists

## Installation

```bash
claude plugin install romainframe-plugins/jira-cli
```

## Usage

The skill triggers automatically when you ask Claude to work with Jira. Examples:

- "Create a task in PROJECT for this bug we found"
- "What's in the current sprint?"
- "Move SPRINT-123 to In Progress"
- "Add a comment to KEY-456 summarizing the investigation"
- "List all high-priority bugs assigned to me"
