# HOW-TO-USE.md — Human Guide to the AI Coding Framework

> This guide explains how to run a project using the 8-agent AI SDLC framework. Read this before starting any project.
>
> **First time?** Start with the setup guides:
> - **`SETUP-BASE-REPO.md`** — create the GitHub Template Repository (done once by the framework owner).
> - **`SETUP-NEW-PROJECT.md`** — create a new project from the template, connect VS Code and Claude Code (done per project).

---

## What This Framework Is

A structured multi-agent software development lifecycle. Eight AI agents, each with one job, operating in sequence with human checkpoints at every handoff. The result is production-quality code without drift, guesswork, or inconsistency.

**Claude Code integration:** When Claude Code starts in a project directory, it automatically reads `CLAUDE.md` — the framework's Claude Code entry point. `CLAUDE.md` loads the governance context and tells Claude Code which agent it is acting as.

The agents are:

| # | Agent | Job |
|---|---|---|
| 1 | **Architect** | Extracts the complete specification (Phase 1), then decomposes it into testable milestones (Phase 2) — hard checkpoint between phases |
| 2 | **Planner** | Produces all per-project instruction files for every downstream agent |
| 3 | **Designer** | Designs UIs and logical flows for every interface in the spec |
| 4 | **Developer** | Writes the code, manages commits/PRs/CI/CD |
| 5 | **Auditor** | Designs all tests (Phase A), then executes them (Phase B) — hard checkpoint between phases |
| 6 | **Release Engineer** | Produces as-built docs (Documenter mode) and deploys validated code (Deployer mode) |
| 7 | **Security Pentester** | Tests the deployed application for security vulnerabilities |
| 8 | **Retroer** | Reviews the cycle and proposes framework improvements |

---

## Repository Structure

When you start a project, the repo looks like this:

```
/
├── README.md                        ← Project front door (staple — initialised by Planner)
├── AGENTS.md                        ← Universal governance — every agent reads this first
├── HOW-TO-USE.md                    ← This file
├── CHANGELOG.md                     ← Framework version history
├── SECURITY.md                      ← What's safe to commit, what isn't
├── CODEOWNERS                       ← Required reviewers per path
├── .editorconfig                    ← Cross-editor baseline formatting
├── .vscode/                         ← VS Code recommendations + settings
├── .github/                         ← PR template + issue templates
├── agents/                          ← Generic agent instructions (always present)
│   ├── ARCHITECT.md
│   ├── PLANNER.md
│   ├── DESIGNER.md
│   ├── DEVELOPER.md
│   ├── AUDITOR.md
│   ├── RELEASE_ENGINEER.md
│   ├── SECURITY_PENTESTER.md
│   └── RETROER.md
├── tools/                           ← External system docs (GitHub + VS Code by default)
├── personas/                        ← Human role definitions (added per project by the Planner)
├── references/                      ← Reusable checklists + tech-stack guides
├── project/                         ← Created during the project (by Architect + Planner)
├── design/                          ← Created by Designer
├── docs/                            ← Application documentation (Architect + Release Engineer)
│   ├── solutions-architecture.md
│   ├── architecture.md
│   ├── setup.md
│   ├── runbooks/
│   └── adr/
├── src/                             ← Created by Developer
├── audit/                           ← Auditor run outputs
│   └── run-N/
│       ├── summary.md
│       ├── test-design/
│       ├── code-review/
│       ├── uat/
│       ├── integration/
│       ├── agent-tests/
│       └── delta.md
├── pen-test/                        ← Security Pentester run outputs
├── retro/                           ← Retroer run outputs
└── observations/                    ← Cross-agent observation log
```

### Adding tech-stack guidance

When you want the framework to know about a tech stack, add a file to `references/`:

```
references/react.md
references/postgres.md
references/python.md
```

Use the format described in `references/README.md`. Once the file is in the folder, the Developer and Auditor will pick it up automatically — no edits to agent files required. This is the **referenceability** mechanism: agents read folders, not hardcoded lists. The same applies to `tools/` and `personas/`.

---

## How to Start Each Agent

### Starting the Architect — Phase 1 (Specification)

```
You are the Architect. Read AGENTS.md and agents/ARCHITECT.md before doing anything.

I want to build: [one-sentence description]

Run Phase 1 — specification extraction.

[Attach any: meeting notes, existing requirements, mockups, brand guides]
```

### Starting the Architect — Phase 2 (Scope + Solution Architecture)

```
You are the Architect. Read AGENTS.md and agents/ARCHITECT.md before doing anything.

The confirmed specification is in project/spec.md. Run Phase 2 — produce project/scope.md and docs/solutions-architecture.md.
```

### Starting the Planner

```
You are the Planner. Read AGENTS.md and agents/PLANNER.md before doing anything.

The confirmed specification is in project/spec.md.
The confirmed scope is in project/scope.md.
```

### Starting the Designer

```
You are the Designer. Read AGENTS.md and agents/DESIGNER.md before doing anything.

Your project-specific brief is in project/[project]-designer-brief.md.
The spec is in project/spec.md.
```

### Starting the Developer

```
You are the Developer. Read AGENTS.md and agents/DEVELOPER.md before doing anything.

Your project-specific brief is in project/[project]-developer-brief.md.
Design documents are in design/.
[For existing codebases: The existing codebase is in src/. Read it fully before planning.]
```

### Starting the Auditor — Phase A (Test Design)

```
You are the Auditor. Read AGENTS.md and agents/AUDITOR.md before doing anything.

Your project-specific brief is in project/[project]-auditor-brief.md.

Run Phase A — test design. This is run-[N].
```

### Starting the Auditor — Phase B (Execution)

```
You are the Auditor. Read AGENTS.md and agents/AUDITOR.md before doing anything.

Your project-specific brief is in project/[project]-auditor-brief.md.
The approved test designs are in audit/run-[N]/test-design/.
The codebase is in src/.
[For UAT: The application is running at: URL or local address.]

Run Phase B — execution. This is run-[N].
```

### Starting the Release Engineer — Documenter Mode

```
You are the Release Engineer. Read AGENTS.md and agents/RELEASE_ENGINEER.md before doing anything.

Your project-specific brief is in project/[project]-release-engineer-brief.md.
Run mode: Documenter.

The codebase is in src/. ADRs are in docs/adr/. The deployment log (if it exists) is in project/deployment-log.md.

Run scope for this session: [one of:
- "Initial creation after first milestone PASS — produce docs/setup.md and the skeleton of docs/architecture.md."
- "Incremental update after Milestone N PASS — update docs/architecture.md for what changed."
- "Post-deployment — create docs/runbooks/deploy.md and docs/runbooks/rollback.md."
- "On-demand: <describe the one-off document needed>."]
```

### Starting the Release Engineer — Deployer Mode

```
You are the Release Engineer. Read AGENTS.md and agents/RELEASE_ENGINEER.md before doing anything.

Your project-specific brief is in project/[project]-release-engineer-brief.md.
Run mode: Deployer.

Auditor PASS is confirmed: audit/run-[N]/summary.md
[State your explicit deployment approval here.]
```

### Starting the Security Pentester

```
You are the Security Pentester. Read AGENTS.md and agents/SECURITY_PENTESTER.md before doing anything.

Your project-specific brief is in project/[project]-pentester-brief.md.
The deployed application is at: [URL].
[Specify run number if not run-1: This is run-N.]
```

### Starting the Retroer

```
You are the Retroer. Read AGENTS.md and agents/RETROER.md before doing anything.

Your project-specific brief is in project/[project]-retroer-brief.md.
Review all outputs from this cycle:
- Auditor runs: audit/
- Pen test runs: pen-test/
- Deployment log: project/deployment-log.md
- Variations log: project/variations.md
- Observations: observations/
```

---

## The Human Checkpoints

You must explicitly approve these things. Agents will stop and wait for you.

| When | What you're approving |
|---|---|
| After Architect Phase 1 | The specification document — is it complete and accurate? |
| After Architect Phase 2 | The milestone breakdown and solution architecture — do both make sense? |
| After Planner | The planning summary and all briefs |
| After Designer | The design documents — before the Developer starts |
| Before Developer writes code | The Developer's numbered work plan |
| Before Developer merges a PR | Standard PR approval |
| After Auditor Phase A | The test scripts — before any execution begins |
| After Auditor Phase B | The findings — before the Developer starts fixing |
| Before each Release Engineer Documenter run | The run scope — which docs will be produced or updated |
| Before Release Engineer Deployer run | Explicit deployment approval |
| After each Pen Test run | The findings — before patching begins |
| After Retroer run | Each proposed instruction diff — before any change is applied |

---

## Cycle Limits

Avoid letting agent cycles run indefinitely. If you're past these limits, stop and review the spec or design rather than cycling further:

| Agent pair | Limit |
|---|---|
| Auditor ↔ Developer | 3 cycles max before reviewing spec/design |
| Pentester ↔ Developer | 2 cycles max before a deeper security review |

---

## Working With Existing Codebases

All agents handle existing codebases — but you need to tell them:
1. State explicitly in your starting prompt that this is an existing codebase.
2. Ensure the Developer performs a Milestone 0 codebase audit before planning new work.
3. Ensure the Designer reads existing patterns before designing new interfaces.
4. Point the Auditor at both existing and new code.

---

## Frequently Asked Questions

**Can I use any AI model?**
Yes. These instructions are model-agnostic. Match the model to the job: stronger reasoning models for Architect and Planner; coding-optimised models for Developer; thorough, methodical models for Auditor and Security Pentester.

**Can I skip agents for a small project?**
You can collapse roles for simple projects, but the minimum useful set is: Architect → Developer → Auditor. Never let a single agent plan and build. Never let an agent review its own work.

**What if an agent refuses to stay in its lane?**
That is a finding for the Retroer. Stop the agent, report the behaviour, and restart with a clearer prompt. The agent's instructions include hard role boundaries — if an agent is crossing them, reference the relevant section of `AGENTS.md` in your prompt.

**Where are the project-specific files?**
All in `project/`. The Planner generates them. The generic agent files in `agents/` are the permanent framework — they travel with the repository forever and improve via Retroer cycles.

**Where do Auditor outputs go?**
All under `audit/run-N/`. This replaces the old separate `verifier/`, `uat/`, and `test-scripts/` folders. The `audit/run-N/summary.md` is the first file the Developer reads after each Auditor run.

---

*This framework is continuously improved by the Retroer agent. Improvements are proposed as diffs and applied only after human approval.*
