# Formatting for Jira CLI Descriptions

The `jira` CLI (ankitpokhrel/jira-cli) pipes content through a **markdown-to-ADF (Atlassian Document Format) parser** before sending to the Jira API. This means neither pure Jira wiki markup nor pure markdown works perfectly. You must use a hybrid approach.

## Table of Contents

- [What Works](#what-works)
- [What Breaks](#what-breaks)
- [Hybrid Formatting Rules](#hybrid-formatting-rules)
- [Code Blocks](#code-blocks)
- [Tables](#tables)
- [Links](#links)
- [Description Template](#description-template)
- [Characters to Avoid in Code Blocks](#characters-to-avoid-in-code-blocks)

---

## What Works

These survive the CLI's markdown-to-ADF conversion:

| Syntax | Type | Example |
|--------|------|---------|
| `h2. Title` | Wiki headings | `h2. Context` |
| `*bold*` | Bold text | `*important*` |
| `* item` | Bullet lists | `* First item` |
| `** nested` | Nested bullets | `** Sub-item` |
| Triple backtick blocks | Fenced code | See below |
| `\|\|H1\|\|H2\|\|` | Wiki tables | See below |
| `SPRINT-123` | Issue keys | Auto-linked by Jira |
| Plain text | Body content | No special handling needed |

## What Breaks

These get mangled by the CLI's markdown parser:

| Syntax | Problem | What Happens |
|--------|---------|-------------|
| `# item` | Markdown heading | Renders as h1/h2 instead of numbered list |
| `{code:sql}...{code}` | Content escaped | `()` becomes `\(\)`, `->` becomes `\->`, `_` becomes `\_` |
| `{noformat}...{noformat}` | Content escaped | Same escaping as `{code}` |
| `{{inline code}}` | Not recognized | Renders as literal text or breaks |
| `[text\|url]` | Wiki link conflict | Double URL rendering or broken link |
| `<->` or any `<>` | Angle brackets | Interpreted as HTML, escaped or stripped |
| `()` inside code blocks | Parentheses escaped | `(nullable!)` becomes `\(nullable\!\)` |
| `_word_` inside code blocks | Underscore escaped | `my_var` becomes `my\_var` |

## Hybrid Formatting Rules

### Headings — use wiki syntax
```
h1. Main Title
h2. Section
h3. Subsection
```

### Bold — use wiki syntax
```
*bold text*
```

### Bullet lists — use wiki syntax
```
* First item
* Second item
** Nested item
```

### Numbered items — use tables, NOT `#`
```
||Nr||Step||Details||
|1|First step|Description|
|2|Second step|Description|
```

### Code blocks — use markdown fenced blocks
Use triple backticks. Do NOT use `{code}` or `{noformat}`.

### Links — use plain text or markdown
```
SPRINT-123                          Jira auto-links ticket keys
https://example.com                 Jira auto-links bare URLs
[Link text](https://example.com)    Markdown links work
```

Do NOT use `[text|url]` wiki link syntax.

### Inline code — avoid wiki syntax
Do not use `{{inline code}}`. Write technical terms in plain text.

## Code Blocks

Always use triple backtick fenced blocks:

````
```
SELECT id, name FROM users
WHERE active = true
```
````

Inside code blocks, avoid characters that get escaped:
- `()` parentheses — write "nullable" not "(nullable)"
- `->` arrows — write "returns" or "=" instead
- `_` underscores — write hyphens or describe without underscores
- `<>` angle brackets — write "less than" or avoid

If a code block needs many special characters, use a wiki table instead:

```
||Field||Type||Notes||
|user_id|INTEGER|FK to users table|
|buyer_workspace_id|INTEGER|FK to catalogs, nullable|
```

## Tables

Wiki table syntax survives the conversion:

```
||Header 1||Header 2||Header 3||
|Cell 1|Cell 2|Cell 3|
|Cell 4|Cell 5|Cell 6|
```

Use tables for:
- Structured data and field definitions
- Numbered steps instead of `#` lists
- Key-value pairs and comparison matrices
- Schema/API endpoint documentation

## Links

```
SPRINT-123                          Auto-linked by Jira (PREFERRED)
https://example.com                 Auto-linked bare URL
[Link text](https://example.com)    Markdown link syntax
```

Do NOT use wiki link syntax `[text|url]`.

## Description Template

```
h2. Context

Brief background on the issue.

h2. Acceptance Criteria

* Criterion one
* Criterion two
* Criterion three

h2. Technical Notes

||Component||Details||
|Module|Description of the module|
|Impact|What this affects|
```

## Characters to Avoid in Code Blocks

The markdown parser escapes these inside fenced code blocks:

| Character | Escaped To | Workaround |
|-----------|-----------|------------|
| `(` `)` | `\(` `\)` | Rephrase without parentheses |
| `_` | `\_` | Use hyphens or plain description |
| `->` | `\->` | Use `=` or "maps to" |
| `<` `>` | Stripped or escaped | Use "less than" or "greater than" |
| `!` | `\!` | Omit or rephrase |

When a code block has many special characters, convert to a wiki table:

```
||Field||Type||Description||
|id|SERIAL PRIMARY KEY|Auto-increment|
|buyer_workspace_id|INTEGER NOT NULL|FK catalogs|
|seller_workspace_id|INTEGER NOT NULL|FK catalogs|
```
