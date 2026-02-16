# Jira CLI Command Reference

Full reference for `jira` CLI (ankitpokhrel/jira-cli). All commands assume `--no-input` for non-interactive use.

## Table of Contents

- [Authentication](#authentication)
- [Issue Create](#issue-create)
- [Issue View](#issue-view)
- [Issue Edit](#issue-edit)
- [Issue List](#issue-list)
- [Issue Move](#issue-move)
- [Issue Assign](#issue-assign)
- [Issue Comment](#issue-comment)
- [Issue Link](#issue-link)
- [Issue Clone / Delete](#issue-clone--delete)
- [Sprint Operations](#sprint-operations)
- [Epic Operations](#epic-operations)
- [Other Commands](#other-commands)

---

## Authentication

```bash
jira me                  # Current user email
jira serverinfo          # Server details
```

## Issue Create

```bash
# Basic
jira issue create -p PROJECT -t Task -s "Summary" -y High --no-input

# With labels
jira issue create -p PROJECT -t Bug -s "Summary" -y High -l backend -l urgent --no-input

# With body from file (RECOMMENDED for long descriptions)
cat /tmp/body.md | jira issue create -p PROJECT -t Task -s "Summary" -y High --template - --no-input

# With inline body (short only)
jira issue create -p PROJECT -t Task -s "Summary" -b "Short description" --no-input

# Sub-task under parent
jira issue create -p PROJECT -t Sub-task -P PARENT-KEY -s "Sub-task summary" --no-input

# With custom fields
jira issue create -p PROJECT -t Task -s "Summary" --custom story-points=3 --no-input

# Assign on create
jira issue create -p PROJECT -t Task -s "Summary" -a "user@example.com" --no-input
```

**Flags:**
| Flag | Description |
|------|-------------|
| `-p` | Project key |
| `-t` | Issue type (Task, Bug, Sub-task, Story, Epic, Spike, etc.) |
| `-s` | Summary |
| `-b` | Body (short text only — hangs with long content) |
| `-y` | Priority (Highest, High, Medium, Low, Lowest) |
| `-l` | Label (repeatable) |
| `-a` | Assignee email |
| `-P` | Parent issue key (for sub-tasks) |
| `--custom` | Custom field (key=value) |
| `--template -` | Read body from stdin |
| `--no-input` | Suppress interactive prompts |

## Issue View

```bash
jira issue view KEY                  # Interactive view
jira issue view KEY --plain          # Plain text
jira issue view KEY --raw            # Raw JSON
jira issue view KEY --comments 5     # With N comments
```

## Issue Edit

```bash
# Edit summary
jira issue edit KEY -s "New summary" --no-input

# Edit description via pipe (RECOMMENDED)
cat /tmp/body.md | jira issue edit KEY --no-input

# Edit description via echo (short text only)
echo "Updated description" | jira issue edit KEY --no-input

# Edit priority
jira issue edit KEY -y Critical --no-input

# Add label (appends)
jira issue edit KEY -l newlabel --no-input

# Remove label (prefix with -)
jira issue edit KEY --label -oldlabel --no-input

# Change assignee
jira issue edit KEY -a "user@example.com" --no-input

# Replace components
jira issue edit KEY -C Backend --no-input

# Set custom field
jira issue edit KEY --custom story-points=5 --no-input
```

**Note:** `--template` is NOT available on `edit`. Piping from stdin replaces the description entirely.

## Issue List

```bash
# Basic
jira issue list --plain

# Filter by status
jira issue list -s "In Progress" --plain

# Filter by type and priority
jira issue list -t Bug -y High --plain

# Filter by label
jira issue list -l performance --plain

# Filter by assignee
jira issue list -a "user@example.com" --plain

# Unassigned issues
jira issue list -a x --plain

# Text search
jira issue list "search terms" --plain

# Custom JQL
jira issue list -q "status = 'In Progress' AND priority = High" --plain

# Specific columns
jira issue list --plain --columns key,summary,status,assignee

# Paginate
jira issue list --paginate 0:50 --plain

# Date filters
jira issue list --created month --plain
jira issue list --updated -7d --plain
jira issue list --created-after 2026-01-01 --plain

# Status negation
jira issue list -s~Open --plain

# Output formats
jira issue list --csv
jira issue list --raw
```

## Issue Move

```bash
jira issue move KEY "In Progress"
jira issue move KEY Done
jira issue move KEY Done --comment "Completed in PR #123"
jira issue move KEY "In Progress" -a "user@example.com"
```

## Issue Assign

```bash
jira issue assign KEY "user@example.com"     # Assign to user
jira issue assign KEY $(jira me)             # Assign to self
jira issue assign KEY default                # Default assignee
jira issue assign KEY x                      # Unassign
```

## Issue Comment

```bash
# Inline comment
jira issue comment add KEY "Comment text"

# Multi-line
jira issue comment add KEY $'Line 1\n\nLine 2'

# From file
jira issue comment add KEY --template /tmp/comment.md

# From stdin
cat /tmp/comment.md | jira issue comment add KEY
echo "Piped comment" | jira issue comment add KEY --template -
```

## Issue Link

```bash
jira issue link KEY1 KEY2 Blocks
jira issue link KEY1 KEY2 "is blocked by"
jira issue link KEY1 KEY2 Duplicates
jira issue link KEY1 KEY2 Relates
```

**Note:** `--no-input` is NOT supported on `issue link`. Omit it. The link type must be an exact match from the available types — run the command with an invalid type to see the list.

## Issue Clone / Delete

```bash
jira issue clone KEY
jira issue delete KEY
```

## Sprint Operations

```bash
# List sprints
jira sprint list                                          # Interactive
jira sprint list --table --plain                          # Table view
jira sprint list --table --plain --columns id,name,start,end,state

# Filter by state
jira sprint list --state active
jira sprint list --state future
jira sprint list --state closed

# View sprint issues
jira sprint list --current --plain                        # Current sprint
jira sprint list --prev --plain                           # Previous sprint
jira sprint list --next --plain                           # Next sprint
jira sprint list SPRINT_ID --plain                        # Specific sprint

# Add issues to sprint
jira sprint add SPRINT_ID KEY1 KEY2
```

## Epic Operations

```bash
# Create epic
jira epic create -p PROJECT -s "Epic title" --no-input

# List epics
jira epic list --plain

# Add issues to epic
jira epic add EPIC_KEY KEY1 KEY2 KEY3

# Remove issue from epic
jira epic remove KEY
```

## Other Commands

```bash
jira open KEY                # Open issue in browser
jira project list            # List projects
jira serverinfo              # Server info
```
