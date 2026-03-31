---
name: start
description: Orientation. Explains the workflow, checks workspace, asks about the assignment.
---

# /start

Welcome the student and orient them to COL.

## First, check for existing workspaces

Look for directories under `workspaces/` (excluding `_template/`). If workspaces exist, list them with last-modified dates.

## Then explain the workflow

This COL workspace has six phases:

| Phase            | What happens                                              | Command      |
| ---------------- | --------------------------------------------------------- | ------------ |
| **01 Study**     | Research the subject, gather sources, build understanding | `/study`     |
| **02 Outline**   | Structure the assignment; stops for your approval         | `/outline`   |
| **03 Draft**     | Produce the work one section at a time                    | `/draft`     |
| **04 Challenge** | Stress-test your work; produces finalized output          | `/challenge` |
| **05 Learn**     | Reflect on learning; upgrade the COL system               | `/learn`     |
| **06 Submit**    | Format and package for submission                         | `/submit`    |

Phase 05 is special — its output goes into the COL system itself (.claude/), not the workspace. Every assignment makes the system stronger.

**Specialist commands**: `/research` (literature search), `/explain` (concept explanation), `/thesis` (paper planning), `/cite` (citation formatting), `/present` (presentations), `/review` (peer review), `/redteam` (stress-test), `/exam-prep` (exam preparation).

**Utility commands**: `/ws` (status), `/wrapup` (save progress), `/journal` (knowledge trail), `/checkpoint` (review learning).

## Then ask

- What assignment or project are you working on?
- What subject is this for?
- Do you have an existing workspace, or should we create one?
