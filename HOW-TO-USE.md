# HOW-TO-USE.md — Human Guide to the AI Coding Framework

> This guide explains how to run a project using the 13-agent AI SDLC framework. Read this before starting any project.
>
> **First time?** Start with the setup guides:
> - **`SETUP-BASE-REPO.md`** — create the GitHub Template Repository (done once by the framework owner).
> - **`SETUP-NEW-PROJECT.md`** — create a new project from the template, connect VS Code and Claude Code (done per project).

---

## What This Framework Is

A structured multi-agent software development lifecycle. Thirteen AI agents, each with one job, operating in sequence with human checkpoints at every handoff. The result is production-quality code without drift, guesswork, or inconsistency.

**Claude Code integration:** When Claude Code starts in a project directory, it automatically reads `CLAUDE.md` — the framework's Claude Code entry point. `CLAUDE.md` loads the governance context and tells Claude Code which agent it is acting as. You do not need to paste `AGENTS.md` into the prompt; `CLAUDE.md` handles that bootstrapping.

The agents are:

| # | Agent | Job |
|---|---|---|
| 1 | **Specifier** | Extracts the complete project specification through structured interview |
| 2 | **Scoper** | Breaks the spec into logical, testable milestones |
| 3 | **Planner** | Produces all per-project instruction files for every downstream agent |
| 4 | **Designer** | Designs UIs and logical flows for every interface in the spec |
| 5 | **Test Manager** | Produces comprehensive UAT test scripts covering edge/boundary cases, usability, and misuse scenarios |
| 6 | **Developer** | Writes the code, milestone by milestone |
| 7 | **GitWrangler** | Creates commits/PRs, monitors CI/CD, diagnoses failures, maintains repo health |
| 8 | **Verifier** | Inspects code from three engineering personas — finds bugs, never fixes them |
| 9 | **User** | Tests the running app as real users with defined personas |
| 10 | **Documenter** | Produces and maintains as-built docs (setup, architecture, runbooks) — never writes code |
| 11 | **Deployer** | Deploys validated code to production |
| 12 | **Security Pentester** | Tests the deployed application for security vulnerabilities |
| 13 | **Retroer** | Reviews the cycle and proposes framework improvements |

---

## Repository Structure

When you start a project, the repo should look like this:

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
│   ├── SPECIFIER.md
│   ├── SCOPER.md
│   ├── PLANNER.md
│   ├── DESIGNER.md
│   ├── TEST_MANAGER.md
│   ├── DEVELOPER.md
│   ├── GITWRANGLER.md
│   ├── VERIFIER.md
│   ├── USER.md
│   ├── DOCUMENTER.md
│   ├── DEPLOYER.md
│   ├── SECURITY_PENTESTER.md
│   └── RETROER.md
├── tools/                           ← External system docs (GitHub + VS Code by default, more added per project)
├── personas/                        ← Human role definitions (added per project by the Planner)
├── references/                      ← Reusable checklists + tech-stack guides (testing, security, performance, accessibility by default)
├── project/                         ← Created during the project (by Planner)
├── design/                          ← Created by Designer
├── docs/                            ← Application documentation
│   ├── architecture.md              ← As-built architecture (Documenter)
│   ├── setup.md                     ← Local development setup (Documenter)
│   ├── runbooks/                    ← Operational runbooks (Documenter)
│   │   ├── README.md
│   │   ├── _template.md
│   │   └── <scenario>.md
│   └── adr/                         ← Architecture Decision Records (Developer)
├── src/                             ← Created by Developer
├── verifier/                        ← Created by Verifier
├── uat/                             ← Created by User agent
├── pen-test/                        ← Created by Security Pentester
└── retro/                           ← Created by Retroer
```

### Adding tech-stack guidance

When you want the framework to know about a tech stack — React, Postgres, Python, whatever — add a file to `references/`:

```
references/react.md
references/postgres.md
references/python.md
```

Use the format described in `references/README.md`. Once the file is in the folder, the Developer and Verifier will pick it up automatically on their next run — no edits to agent files required. This is the **referenceability** mechanism: agents read folders, not hardcoded lists.

The same applies to `tools/` (add `tools/aws.md` and the Deployer will read it) and `personas/` (the Planner generates these per project; you can also add reusable ones across projects).

---

## How to Start Each Agent

### Starting the Specifier
```
You are the Specifier. Read AGENTS.md and agents/SPECIFIER.md before doing anything.

I want to build: [one-sentence description]

[Attach any: meeting notes, existing requirements, mockups, brand guides]
```

### Starting the Scoper
```
You are the Scoper. Read AGENTS.md and agents/SCOPER.md before doing anything.

The confirmed specification is in project/spec.md.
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

### Starting the Test Manager
```
You are the Test Manager. Read AGENTS.md and agents/TEST_MANAGER.md before doing anything.

Your project-specific brief is in project/[project]-test-manager-brief.md.

The spec is in project/spec.md.
The scope is in project/scope.md.
Design documents are in design/.
Personas are in personas/.

Produce comprehensive UAT test scripts at project/[project]-test-scripts.md.
```

**For UAT review after a User agent run:**
```
You are the Test Manager. Read AGENTS.md and agents/TEST_MANAGER.md before doing anything.

Review the UAT findings from uat/run-N/summary.md.

Identify coverage gaps, new edge cases, and test cases that need refinement.

Produce test-scripts/uat-review-run-N.md with proposed additions to the test script.
```

### Starting the Developer
```
You are the Developer. Read AGENTS.md and agents/DEVELOPER.md before doing anything.

Your project-specific brief is in project/[project]-developer-brief.md.
Design documents are in design/.
[For existing codebases: The existing codebase is in src/. Read it fully before planning.]
```

### Starting the GitWrangler

**For full workflow (health check + commit + PR + monitor):**
```
You are the GitWrangler. Read AGENTS.md and agents/GITWRANGLER.md before doing anything.

Your project-specific brief is in project/[project]-gitwrangler-brief.md.

The Developer has completed work on [branch name]. The following files have changed:
[list of changed files]

Summary of work: [Developer's description of what was built/fixed]

Run a health check first, then create a commit, push it, and create a PR. Monitor CI/CD status and report any failures.
```

**For health check only:**
```
You are the GitWrangler. Read AGENTS.md and agents/GITWRANGLER.md before doing anything.

Run a repository health check. Report findings and wait for human approval before taking any cleanup actions.
```

**For cleanup after approval:**
```
You are the GitWrangler. Read AGENTS.md and agents/GITWRANGLER.md before doing anything.

Human approval received to delete the following branches:
[branch-name-1], [branch-name-2]

Delete these branches from the remote repository and log the deletions in observations/.
```

### Starting the Verifier
```
You are the Verifier. Read AGENTS.md and agents/VERIFIER.md before doing anything.

Your project-specific brief is in project/[project]-verifier-brief.md.
The codebase is in src/.
[Specify run number if not run-1: This is run-N.]
```

### Starting the User Agent
```
You are the User agent. Read AGENTS.md and agents/USER.md before doing anything.

Your project-specific brief is in project/[project]-user-brief.md.
The application is running at: [URL or local address].
[Specify run number if not run-1: This is run-N.]
```

### Starting the Documenter
```
You are the Documenter. Read AGENTS.md and agents/DOCUMENTER.md before doing anything.

Your project-specific brief is in project/[project]-documenter-brief.md.
The codebase is in src/. ADRs are in docs/adr/. The deployment log (if it exists) is in project/deployment-log.md.

Run scope for this session: [one of:
- "Initial creation after first milestone PASS — produce docs/setup.md and the skeleton of docs/architecture.md."
- "Incremental update after Milestone N PASS — update docs/architecture.md for what changed."
- "Post-deployment — create docs/runbooks/deploy.md and docs/runbooks/rollback.md, and update the deployment topology section of docs/architecture.md."
- "On-demand: <describe the one-off document needed>."]
```

### Starting the Deployer
```
You are the Deployer. Read AGENTS.md and agents/DEPLOYER.md before doing anything.

Your project-specific brief is in project/[project]-deployer-brief.md.
Verifier PASS is confirmed: verifier/run-[N]/summary.md
User PASS is confirmed: uat/run-[N]/summary.md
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
- Verifier runs: verifier/
- UAT runs: uat/
- Pen test runs: pen-test/
- Deployment log: project/deployment-log.md
- Variations log: project/variations.md
```

---

## The Human Checkpoints

You must explicitly approve these things. Agents will stop and wait for you.

| When | What you're approving |
|---|---|
| After Specifier finishes | The specification document — is it complete and accurate? |
| After Scoper finishes | The milestone breakdown — does it make sense? |
| After Planner finishes | The planning summary and all briefs — before the Designer and Developer start |
| After Designer finishes | The design documents — before the Developer starts |
| Before Developer writes code | The Developer's numbered work plan |
| After each Verifier run | The findings — before the Developer starts fixing |
| After each UAT run | The findings — before the Developer starts fixing |
| Before each Documenter run | The run scope — which docs will be produced or updated |
| Before deployment | Explicit deployment approval |
| After each Pen Test run | The findings — before patching begins |
| After Retroer run | Each proposed instruction diff — before any change is applied |

---

## Cycle Limits

Avoid letting agent cycles run indefinitely. If you're past these limits, stop and review the spec or design rather than cycling further:

| Agent pair | Recommended cycle limit |
|---|---|
| Verifier ↔ Developer | 3 cycles max before reviewing the spec |
| User ↔ Developer | 3 cycles max before reviewing design or spec |
| Pentester ↔ Developer | 2 cycles max before a deeper security review |

---

## Working With Existing Codebases

All agents handle existing codebases — but you need to tell them:
1. State explicitly in your starting prompt that this is an existing codebase.
2. Ensure the Developer performs a Milestone 0 codebase audit before planning new work.
3. Ensure the Designer reads existing patterns before designing new interfaces.
4. Point the Verifier at both existing and new code.

---

## Frequently Asked Questions

**Can I use any AI model?**
Yes. These instructions are model-agnostic. Any capable model can execute any agent role. Match the model to the job: stronger reasoning models for Specifier and Planner; coding-optimised models for Developer; thorough, methodical models for Verifier and Security Pentester.

**Can I skip agents for a small project?**
You can collapse roles for simple projects, but the minimum useful set is: Specifier → Developer → Verifier → User. Never let a single agent plan and build. Never let an agent review its own work.

**What if an agent refuses to stay in its lane?**
That is a finding for the Retroer. Stop the agent, report the behaviour, and restart with a clearer prompt. The agent's instructions include hard role boundaries — if an agent is crossing them, reference the relevant section of `AGENTS.md` in your prompt.

**Where are the project-specific files?**
All in `project/`. The Planner generates them. The generic agent files in `agents/` are the permanent framework — they travel with the repository forever and improve via Retroer cycles.

---

*This framework is continuously improved by the Retroer agent. Improvements are proposed as diffs and applied only after human approval.*
