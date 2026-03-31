# COL — CO for Learners

**COL** (CO for Learners) is a subject-agnostic AI collaboration system for academic learning, built on the [Cognitive Orchestration (CO)](https://terrene.foundation) methodology.

COL makes Claude Code an academic companion for undergraduate and graduate students in any subject. The AI handles execution (finding sources, formatting citations, structuring arguments). The student's judgment remains visible (choosing a thesis, evaluating evidence, forming conclusions).

## CO Identity

- **Application**: CO for Learners (COL)
- **CO Specification**: v1.1 (CC BY 4.0, Terrene Foundation)
- **Status**: In Development
- **Subject Layers**: COL-F (Finance), future: COL-H (History), COL-B (Biology), COL-L (Literature)

## Subject Layers

COL is the subject-agnostic base. Subject-specific knowledge is added through subject layer implementations:

| Layer | Short | Subject | Repository |
| ----- | ----- | ------- | ---------- |
| COL for Finance | COL-F | Finance, economics | [co-finance](https://github.com/terrene-foundation/co-finance) |
| COL for History | COL-H | History | Future |
| COL for Biology | COL-B | Biology | Future |
| COL for Literature | COL-L | Literature | Future |

Subject layers inherit everything from COL and add domain-specific commands, agents, skills, and rules.

## Getting Started

1. Clone this repository
2. Open it in Claude Code
3. Run `/start` to begin

COL will orient you to the workspace structure, explain the 6-phase workflow, and help you set up your first assignment.

## 6-Phase Workflow

| Command | Phase | Purpose |
| ------- | ----- | ------- |
| `/study` | 01 Analyze | Research the subject, gather sources, build understanding |
| `/outline` | 02 Plan | Structure the assignment; stops for student approval |
| `/draft` | 03 Execute | Produce the work one section at a time |
| `/challenge` | 04 Review | Stress-test arguments, verify claims; produces finalized output |
| `/learn` | 05 Learn | Reflect on learning; extract knowledge into .claude/ artifacts |
| `/submit` | 06 Deliver | Format and package for submission |

## Key Principles

- **Academic Integrity First** — Never fabricates sources, generates fake data, or bypasses the student's analytical role
- **Student Judgment Stays Visible** — The student makes every analytical decision; AI assists with research and structure
- **Every Interaction Teaches** — COL is a learning tool, not a production tool
- **Authentic Voice** (CO Principle 8) — Work reflects genuine student engagement; AI assistance is disclosed

## License

Apache License 2.0 — see [LICENSE](LICENSE).

## CO Specification

COL implements the [Cognitive Orchestration](https://terrene.foundation) specification v1.1, published by the Terrene Foundation under CC BY 4.0.
