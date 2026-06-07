# Changelog

All notable changes to this AI coding framework are recorded here.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

This changelog tracks changes to the **framework itself** — the agent instruction files, governance documents, and folder conventions. Project-specific changes belong in the project repository's own changelog.

---

## [Unreleased]

Use this section to track changes since the last release. The Retroer proposes entries here as part of each retrospective cycle. Move them to a new version section when cutting a release.

---

## [0.2.0] — Agent Roster Re-architecture

### Added
- **`agents/ARCHITECT.md`** — merges former Specifier and Scoper agents into one two-phase agent. Phase 1 extracts the specification; Phase 2 produces `project/scope.md` and `docs/solutions-architecture.md`. A hard human checkpoint separates the phases.
- **`docs/solutions-architecture.md` template** — produced by Architect Phase 2. Consumed by Designer (sections 3, 6, 7), Developer (all sections, must conform), Auditor (Architect persona verifies implementation conforms), and Release Engineer (compares intended vs as-built). Twelve sections covering System Overview through Architectural Risks.
- **`agents/AUDITOR.md`** — merges former Test Manager, Verifier, and User agents into one two-phase agent. Phase A designs all tests; Phase B executes them. Unified output under `audit/run-N/` with subfolders `test-design/`, `code-review/`, `uat/`, `integration/`, `agent-tests/`, plus `summary.md` and `delta.md`.
- **`agents/RELEASE_ENGINEER.md`** — merges former Documenter and Deployer agents into one two-mode agent. Mode is declared at each invocation. Documenter mode produces as-built docs; Deployer mode deploys validated code.
- **`references/architecture-principles.md`** — ten standing principles (Separation of Concerns, Explicit Over Implicit, Security by Default, Design for Failure, Observable Systems, Data Integrity Over Speed, Evolutionary Architecture, Right-Sized Components, One Source of Truth Per Domain, Human-Readable Audit Trail). Consumed by Architect (conformance table), Developer (implementation choices), Auditor (review criteria), Retroer (adequacy review).
- **`references/nodejs.md`**, **`references/python.md`**, **`references/react.md`**, **`references/postgres.md`** — one-shot stack references for Developer and Auditor: conventions, patterns, pitfalls, testing setup, error handling idioms — specific to how this framework uses each stack.
- **`observations/README.md`** — format and ownership guidance for the cross-agent observation log.
- **`personas/project-lead.md`** — persona definition for the human approver role. Agents interact with "the human" at every checkpoint; this file defines their profile, goals, communication preferences, and escalation path.
- **`.claude/settings.example.json`** — PowerShell (`powershell:*`, `pwsh:*`) added to allow list. Destructive git operations (`push --force`, `reset --hard`, `checkout -- .`, `clean -f`, `branch -D`) added to deny list to enforce agent instruction guardrails at the permission layer.
- **Scaffold `.gitkeep` files** — `design/`, `src/`, `docs/adr/`, `observations/`, `audit/`, `pen-test/`, `retro/` — all empty directories are now tracked in git.

### Changed
- **`agents/DEVELOPER.md`** — absorbs all GitWrangler functions: commits, PRs, CI/CD monitoring (1 min then 15s polling, 30 min timeout), repository health checks (dead branches >90 days, stale PRs >30 days). Reads `docs/solutions-architecture.md` and `references/architecture-principles.md` at pre-commencement. Creates `src/`, `docs/adr/`, `observations/` if they don't exist.
- **`agents/PLANNER.md`** — reduced to six downstream briefs (Designer, Developer, Auditor, Release Engineer, Security Pentester, Retroer). Reads `docs/solutions-architecture.md` to ensure briefs are consistent with architectural decisions. Reads all `retro/run-N/report.md` files to incorporate prior-cycle failure patterns into downstream briefs.
- **`agents/DESIGNER.md`** — reads `docs/solutions-architecture.md` sections 3, 6, 7 at pre-commencement. Creates `design/`, `design/screens/`, `design/flows/`, `design/assets/` if they don't exist.
- **`agents/RETROER.md`** — updated to reference 8-agent roster, unified `audit/run-N/` output structure, and `observations/` folder.
- **`AGENTS.md`** — pipeline, roster table, repo structure, and human checkpoint matrix updated to 8-agent roster. All agents read `retro/run-N/applied-changes.md` at pre-commencement. Cycle limits codified: Auditor↔Developer 3 max, Pentester↔Developer 2 max.
- **`HOW-TO-USE.md`** — 8-agent roster, updated starting prompts, updated repo structure diagram, updated human checkpoint matrix.
- **`CLAUDE.md`** — 8-agent roster, updated key locations (including `docs/solutions-architecture.md`), updated non-negotiable rules.
- **`references/README.md`** — agent-reference table updated to 8-agent names.

### Removed
- **`agents/SPECIFIER.md`**, **`agents/SCOPER.md`** — merged into `agents/ARCHITECT.md`.
- **`agents/TEST_MANAGER.md`**, **`agents/VERIFIER.md`**, **`agents/USER.md`** — merged into `agents/AUDITOR.md`.
- **`agents/GITWRANGLER.md`** — absorbed into `agents/DEVELOPER.md`.
- **`agents/DOCUMENTER.md`**, **`agents/DEPLOYER.md`** — merged into `agents/RELEASE_ENGINEER.md`.
- **`verifier/run-N/`**, **`uat/run-N/`** folder conventions — replaced by unified `audit/run-N/`.

---

## [0.1.0] — Initial Release

### Added
- Universal governance file (`AGENTS.md`) covering: role boundaries, ambiguity protocol, deviation protocol, run preservation, observations vs. actions, evidence-first principle, stop-the-line rule, greenfield vs. existing codebase handling, coding standards, git conventions, and the human checkpoint matrix.
- Ten agent instruction files in `agents/`: Specifier, Scoper, Planner, Designer, Developer, Verifier, User, Deployer, Security Pentester, Retroer.
- Per-agent Anti-Rationalisations and Red Flags sections — tailored to each agent's specific failure modes.
- Developer agent: source-driven development, debugging triage, test pyramid + DAMP + Beyoncé Rule, Architecture Decision Records.
- Verifier agent: three personas (Architect, Senior Engineer, Security Engineer), Chesterton's Fence, ADR review.
- `tools/` folder with starter docs for GitHub and VS Code (constants).
- `personas/` folder with template for project-specific persona definitions.
- `references/` folder with generic checklists for testing, security, performance, accessibility.
- Root governance scaffolding: `SECURITY.md`, `CODEOWNERS`, `.editorconfig`, `.vscode/extensions.json`, `.vscode/settings.json`.
- GitHub templates: pull request template, bug report and feature request issue templates.
- `HOW-TO-USE.md` with starting prompts for each agent and cycle limits.

### Conventions established
- Generic agent instruction files in `agents/` are stable across projects.
- Per-project briefs in `project/` are generated by the Planner each cycle.
- The Specifier and Scoper are self-contained — they do not receive per-project briefs.
- Run-based folder structure for cyclic outputs: `verifier/run-N/`, `uat/run-N/`, `pen-test/run-N/`, `retro/run-N/`.
- All deviations from governance documents are recorded in `project/variations.md`.
- Agents read folders (`tools/`, `personas/`, `references/`), not hardcoded lists — adding a file to a folder is enough to make it discoverable.

---

## How to update this changelog

The Retroer agent proposes entries for `[Unreleased]` as part of each retrospective. Humans accept or reject the proposals and bump the version when cutting a release.

Version bump guidance:
- **Patch** (`0.1.0` → `0.1.1`): wording clarifications, fixes to references, no behavioural change.
- **Minor** (`0.1.0` → `0.2.0`): new sections, new references, new agent capabilities, backward-compatible.
- **Major** (`0.1.0` → `1.0.0`): breaking changes to agent contracts, folder structure, or universal rules.

Releases are tagged in git. The `CHANGELOG.md` entry for a release must exist before the tag is created.
