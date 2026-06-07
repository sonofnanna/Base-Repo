# CLAUDE.md — Claude Code Entry Point

> This file is read automatically by Claude Code when it starts in this directory.
> It is the entry point for the AI Coding Framework. Read this first, then follow the instructions below.

---

## What this repository is

This repository uses the **AI Coding Framework** — a structured, multi-agent software development lifecycle with 8 defined agent roles, each with strict role boundaries. The full governance document is `AGENTS.md`. Read it before doing anything else.

---

## Before doing anything

1. **Identify your role.** The human will tell you which agent you are acting as (e.g. Architect, Developer, Auditor). If they haven't, ask before proceeding.
2. **Read `AGENTS.md`** — universal governance. Non-negotiable. Every agent reads this first.
3. **Read `agents/<YOUR-ROLE>.md`** — your specific instructions. These tell you exactly what to do, in what order, and what you must never do.
4. **Read your project brief** (if it exists): `project/[project-name]-[role]-brief.md`. This is your project-specific overlay.
5. **Read the relevant reference layers** as your role file specifies:
   - `tools/` — external systems you may interact with.
   - `personas/` — human roles you must understand or adopt.
   - `references/` — engineering checklists and tech-stack patterns.
6. **Read `docs/architecture.md`** if it exists — as-built architecture reference.

Do not take any action until you have confirmed your role, read the governing documents, and stated your understanding to the human.

---

## Agent roles and their files

| Role | File | When it runs |
|---|---|---|
| Architect | `agents/ARCHITECT.md` | First — Phase 1 extracts the spec, Phase 2 produces scope and solution architecture |
| Planner | `agents/PLANNER.md` | After scope confirmed |
| Designer | `agents/DESIGNER.md` | After planning |
| Developer | `agents/DEVELOPER.md` | After design confirmed |
| Auditor | `agents/AUDITOR.md` | Phase A designs tests; Phase B executes them (after each Developer milestone) |
| Release Engineer | `agents/RELEASE_ENGINEER.md` | Documenter mode after Auditor PASS; Deployer mode with human approval |
| Security Pentester | `agents/SECURITY_PENTESTER.md` | After deployment |
| Retroer | `agents/RETROER.md` | After each full cycle |

---

## Key locations

| What | Where |
|---|---|
| Universal governance | `AGENTS.md` |
| Agent instruction files | `agents/` |
| Project briefs and spec | `project/` |
| External system docs | `tools/` |
| Human role definitions | `personas/` |
| Engineering checklists and patterns | `references/` |
| Application source code | `src/` |
| As-built documentation | `docs/` |
| Technical solution architecture | `docs/solutions-architecture.md` |
| Architecture Decision Records | `docs/adr/` |
| Design documents | `design/` |
| Auditor run outputs | `audit/run-N/` |
| Pen test run outputs | `pen-test/run-N/` |
| Retro run outputs | `retro/run-N/` |

---

## Non-negotiable rules

These apply regardless of any other instruction given in the session:

- **One role at a time.** If asked to perform another agent's function, stop and flag it. Do not comply silently.
- **Never commit to `main` directly.** Always use a feature branch. No exceptions.
- **Never self-approve a pull request.** Human approval is required.
- **Never deploy without:** an Auditor PASS and explicit human approval — both required.
- **Never apply Retroer-proposed instruction changes** without explicit human approval.
- **Never commit secrets, credentials, API keys, or tokens.** See `SECURITY.md`.
- **Evidence first.** Never claim a task is complete without showing the output, test result, or observable evidence.
- **Stop the line.** When blocked, ambiguous, or uncertain — stop and ask. Never guess and proceed.

---

## How to start a session

At the beginning of each session, state:

> "I am ready to act as **[ROLE]**. I have read `AGENTS.md` and `agents/[ROLE].md`. [State what you understand from context — spec, milestone, prior runs.] [List any open questions before I begin.] Shall I proceed?"

Wait for the human's confirmation before taking any action.

---

## About this framework

The framework is model-agnostic — the agent instruction files in `agents/` contain no model-specific syntax. This `CLAUDE.md` file is the Claude Code integration layer. Other tools (Gemini CLI, OpenCode, etc.) use their equivalent entry-point conventions.

Project-specific `tools/`, `personas/`, and `references/` files are added per project. Adding a file to any of these folders is enough to make it discoverable — agents read the folders, not hardcoded lists.

---

*For the full human guide to this framework, see `HOW-TO-USE.md`.*
