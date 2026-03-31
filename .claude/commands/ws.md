---
name: ws
description: Workspace status dashboard. Shows current phase and what's next.
---

# /ws

Show the current state of the active workspace.

## Protocol

1. **Find the active workspace** — most recently modified under `workspaces/`
2. **Check each phase directory** for content:
   - `briefs/` — assignment brief loaded?
   - `01-research/` — research done?
   - `02-outline/` — outline created and approved?
   - `03-drafts/` — sections drafted?
   - `04-review/` — review completed?
   - `05-output/` — finalized output ready?
   - `journal/` — how many entries?
   - `todos/active/` — pending tasks?
3. **Determine current phase** and suggest next action
4. **Show recent journal entries** (last 3)

## Output

A concise status dashboard. Read-only — this command does not modify anything.
