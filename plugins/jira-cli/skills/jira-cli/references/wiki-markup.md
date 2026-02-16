# Jira Wiki Markup Reference

Jira uses Atlassian Wiki Markup, NOT markdown. Use this reference when writing issue descriptions, comments, or any Jira text content.

## Table of Contents

- [Headings](#headings)
- [Text Formatting](#text-formatting)
- [Lists](#lists)
- [Tables](#tables)
- [Code Blocks](#code-blocks)
- [Links](#links)
- [Other Elements](#other-elements)
- [Recommended Patterns](#recommended-patterns)
- [Common Mistakes](#common-mistakes)

---

## Headings

```
h1. Heading 1
h2. Heading 2
h3. Heading 3
```

## Text Formatting

```
*bold*
_italic_
-strikethrough-
+underline+
{{monospace/inline code}}
```

## Lists

```
* Bullet item 1
* Bullet item 2
** Nested bullet

* [ ] Unchecked checkbox
* [x] Checked checkbox
```

**WARNING:** `#` at the start of a line creates a heading-like rendering, NOT an ordered list. For numbered items, use a table instead.

## Tables

```
||Header 1||Header 2||Header 3||
|Cell 1|Cell 2|Cell 3|
|Cell 4|Cell 5|Cell 6|
```

## Code Blocks

```
{code:java}
public void main() {}
{code}

{code:sql}
SELECT * FROM orders;
{code}

{noformat}
Preformatted text without syntax highlighting
{noformat}
```

**Note:** Use `{noformat}` instead of `{code}` when content contains underscores, as underscores get escaped in `{code}` blocks.

## Links

```
[Link text|https://url.com]        External link
[SPRINT-14039]                     Issue link (auto-detected)
```

## Other Elements

```
----                               Horizontal rule
{quote}Quoted text{quote}          Block quote
{color:red}Red text{color}         Colored text
```

## Recommended Patterns

### Structured content — use tables instead of numbered lists

```
||Priority||Action||Details||
|1|Fix the bug|Description of fix|
|2|Add tests|Description of tests|
|3|Deploy|Description of deployment|
```

### Key-value summaries

```
||Metric||Value||
|Response time (worst)|17 seconds|
|Response time (target)|< 1 second|
```

### Issue description template

```
h2. Context

Brief background on the issue.

h2. Acceptance Criteria

* Criterion one
* Criterion two
* Criterion three

h2. Technical Notes

Relevant technical details.
```

## Common Mistakes

| Mistake | Correct |
|---------|---------|
| `# Heading` (markdown) | `h1. Heading` |
| `**bold**` (markdown) | `*bold*` |
| `[text](url)` (markdown) | `[text\|url]` |
| `` `inline code` `` (markdown) | `{{inline code}}` |
| ` ```code``` ` (markdown) | `{code}code{code}` |
| `#` for ordered list | Use tables with numbered rows |
