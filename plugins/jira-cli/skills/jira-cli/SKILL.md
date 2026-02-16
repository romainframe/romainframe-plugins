---
name: jira-cli
description: Manage Jira issues, sprints, and epics using the jira CLI (ankitpokhrel/jira-cli). Use when asked to create, view, edit, list, move, assign, comment on, link, or delete Jira issues. Also use for sprint operations (list sprints, view current sprint, add issues to sprints) and epic operations (create epics, add/remove issues). Triggers on any Jira-related task, ticket management, sprint planning, or board workflow request.
---

# Jira CLI

Procedural guide for using the `jira` CLI tool (ankitpokhrel/jira-cli) non-interactively from Claude Code.

## Critical Rules

1. **Always use `--no-input`** to suppress interactive prompts
2. **Never use `-b` for long descriptions** — it causes the CLI to hang. Use file + pipe instead
3. **`--template` flag only works on `create` and `comment add`**, not on `edit`
4. **Jira uses wiki markup, NOT markdown** — see [references/wiki-markup.md](references/wiki-markup.md)
5. **Pipe from stdin for descriptions** longer than 2-3 lines

## Quick Reference

### Check auth
```bash
jira me
```

### Create issue
```bash
# Short description
jira issue create -p PROJECT -t Task -s "Summary" -y High --no-input

# Long description (ALWAYS use this pattern)
cat /tmp/jira-body.md | jira issue create -p PROJECT -t Task -s "Summary" -y High --template - --no-input
```

### View issue
```bash
jira issue view KEY --plain        # Human-readable
jira issue view KEY --raw          # JSON for scripting
```

### Edit issue
```bash
jira issue edit KEY -s "New summary" --no-input
echo "New description" | jira issue edit KEY --no-input    # Replaces description entirely
```

### List issues
```bash
jira issue list --plain                                    # All issues
jira issue list -s "In Progress" --plain                   # By status
jira issue list -q "assignee = currentUser()" --plain      # Custom JQL
```

### Transition issue
```bash
jira issue move KEY "In Progress"
jira issue move KEY Done --comment "Completed in PR #123"
```

### Sprint operations
```bash
jira sprint list --state active              # Active sprints
jira sprint list --current --plain           # Issues in current sprint
jira sprint add SPRINT_ID KEY1 KEY2          # Add issues to sprint
```

For the full command reference, see [references/commands.md](references/commands.md).

## Long Description Workflow

For any description longer than 2-3 lines, ALWAYS write to a temp file and pipe:

```bash
# 1. Write description in Jira wiki markup (NOT markdown)
cat > /tmp/jira-body.md << 'DESCRIPTION'
h2. Context

Description content here...

h2. Acceptance Criteria

* Criterion one
* Criterion two
DESCRIPTION

# 2a. Create issue
cat /tmp/jira-body.md | jira issue create -p PROJECT -t Task -s "Summary" -y High --template - --no-input

# 2b. OR edit existing issue (no --template flag)
cat /tmp/jira-body.md | jira issue edit KEY --no-input

# 3. Clean up
rm /tmp/jira-body.md
```

## Common Gotchas

| Pitfall | Solution |
|---------|----------|
| `-b` with long content hangs | Use file + pipe with `--template -` |
| `--template` on `edit` | Not supported — pipe from stdin instead |
| `#` for numbered lists in descriptions | Use tables instead: `\|\|#\|\|Item\|\|` |
| Underscores in `{code}` blocks | Use `{noformat}` instead |
| Create command takes 5-10s | Normal for Jira Cloud API |

## Resources

- **[references/commands.md](references/commands.md)** — Full CLI command reference with all flags and examples
- **[references/wiki-markup.md](references/wiki-markup.md)** — Jira wiki markup formatting guide (headings, tables, code blocks, links)
