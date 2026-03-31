---
name: wrapup
description: Save session notes so the next session can pick up where you left off.
---

# /wrapup

Save context before ending a session.

## Protocol

1. **Summarize what was accomplished** this session
2. **Note any blockers or open questions**
3. **List next steps** — what should the next session start with?
4. **Save to `.session-notes`** at the workspace root

## Output

```markdown
# Session Notes — [Date]

## Accomplished

- [What was done]

## Open Questions

- [Unresolved decisions or questions]

## Next Steps

- [What to do next session]

## Key Decisions Made

- [Important choices and their rationale]
```

The next session reads `.session-notes` automatically for continuity.
