---
name: journal
description: View, create, or search journal entries — the knowledge trail for your project.
argument-hint: "[view | new TYPE topic | search query]"
---

# /journal $ARGUMENTS

Manage the project journal.

## Actions

**View recent entries** (`/journal` or `/journal view`):
List the most recent journal entries with type, date, and topic.

**Create a new entry** (`/journal new DECISION chose-methodology`):

1. Check the highest existing number in `journal/`
2. Create `NNNN-TYPE-topic.md` with proper frontmatter:

```yaml
---
type: DECISION | DISCOVERY | TRADE-OFF | RISK | CONNECTION | GAP
date: YYYY-MM-DD
created_at: [ISO-8601]
author: human | agent | co-authored
session_id: [if available]
session_turn: [approximate turn]
project: [project name]
topic: [brief description]
phase: analyze | plan | execute | review | learn | deliver
tags: [relevant tags]
---
```

3. Include a `## For Discussion` section with 2-3 probing questions

**Search entries** (`/journal search [query]`):
Search journal entries by type, tag, topic, or date.

## Entry Types

| Type       | When to Use                                                       |
| ---------- | ----------------------------------------------------------------- |
| DECISION   | Made a choice (methodology, source selection, argument structure) |
| DISCOVERY  | Learned something new (finding, pattern, insight)                 |
| TRADE-OFF  | Balanced competing concerns (depth vs breadth, rigor vs time)     |
| RISK       | Found a potential problem (weak evidence, gap in argument)        |
| CONNECTION | Noticed a link between concepts or sources                        |
| GAP        | Something is missing and needs attention                          |
