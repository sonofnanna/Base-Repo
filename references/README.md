# references/ — Reusable Engineering Practices and Patterns

This folder contains **reusable checklists and pattern guides** that agents consult during their work. The purpose is to avoid duplicating standards across agent instruction files and to make standards updateable in one place.

## What lives here vs. elsewhere

| Concern | Lives in |
|---|---|
| How an agent should behave | `agents/<AGENT>.md` |
| What an external system is and how to interact with it | `tools/<system>.md` |
| Who the humans are | `personas/<role>.md` |
| **Engineering checklists and pattern guides** | `references/` ← this folder |

## Convention

Each reference has its own file at `references/<topic>.md` (lowercase, hyphenated).

Agents read the folder, not a hardcoded list. **Adding a new file here is enough to make it discoverable.** This is how tech-stack-specific guidance gets layered into the framework over time: when you add `references/react.md` or `references/postgres.md`, agents working on those technologies will pick them up automatically.

## What's always present

- `testing-patterns.md` — generic testing principles (pyramid, DAMP, fixtures, fakes vs mocks, deterministic tests).
- `security-checklist.md` — generic security review checklist (OWASP-aligned, tech-agnostic).
- `performance-checklist.md` — generic performance considerations.
- `accessibility-checklist.md` — generic WCAG-aligned accessibility checklist.

## What's added over time

Tech-stack-specific guidance is added as separate files. Examples (none included by default — these are illustrative):
- `react.md` — React patterns, hooks, state management conventions.
- `nodejs.md` — Node.js patterns, error handling, async conventions.
- `postgres.md` — Postgres conventions, indexing, migration patterns.
- `python.md` — Python conventions, typing, virtualenv conventions.
- `rest-api-design.md` — REST API conventions for this organisation.
- `monorepo-layout.md` — folder structure for monorepos.

When a new tech stack or pattern emerges across projects, it gets a reference file. The agent files do not need to be updated — they read the folder.

## File format

Reference files do not need a rigid template, but they must:

1. **State scope** at the top — what this reference covers and what it does not.
2. **Be actionable** — each section gives concrete guidance, not just principles.
3. **Cite sources** — link to official documentation or recognised authorities. Reference files inherit the framework's source-driven-development principle.
4. **Be tech-stack-specific or tech-stack-agnostic, not both.** Mixing the two confuses agents. If a reference is generic (e.g. `testing-patterns.md`), it stays generic; if it's stack-specific (e.g. `react.md`), it stays stack-specific.

## Which agents read which references

| Agent | Typical references consulted |
|---|---|
| Architect | `architecture-principles.md` — Phase 2 conformance table requires addressing all ten principles. |
| Planner | All — cites the relevant references in each downstream brief so agents know exactly what to read. |
| Designer | `accessibility-checklist.md`, `architecture-principles.md`, any stack-specific UI references (e.g. `react.md`). |
| Developer | `testing-patterns.md`, `security-checklist.md`, `performance-checklist.md`, `architecture-principles.md`, plus every tech-stack reference matching the chosen stack. |
| Auditor | All four core checklists. Stack-specific references to verify the Developer applied them. `architecture-principles.md` for the Architect persona code review. |
| Release Engineer | `security-checklist.md` (deployment-time security checks). |
| Security Pentester | `security-checklist.md` is the floor; the Pentester goes beyond it. |
| Retroer | Reviews whether the references were adequate for this cycle. Recommends new additions. |

## Rules

- A reference file does not override an agent's instructions. It supplements them. If an agent file and a reference file conflict, raise the conflict via the deviation protocol.
- References are versioned with the framework via `CHANGELOG.md`. When a reference changes meaningfully, log it.
- References must be reviewed periodically. Stale guidance is worse than no guidance.
