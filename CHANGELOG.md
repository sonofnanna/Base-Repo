# Changelog

All notable changes to this AI coding framework are recorded here.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

This changelog tracks changes to the **framework itself** — the agent instruction files, governance documents, and folder conventions. Project-specific changes belong in the project repository's own changelog.

---

## [Unreleased]

Use this section to track changes since the last release. The Retroer proposes entries here as part of each retrospective cycle. Move them to a new version section when cutting a release.

### Added
- **`agents/TEST_MANAGER.md`** — thirteenth agent. Produces comprehensive UAT test scripts covering happy path, edge cases, boundary cases (screen limits, data volume, time-based), usability scenarios, and anticipated misuse patterns. Sits between Designer and Developer in the pipeline. Reviews UAT run results and proposes additional test cases based on findings. Outputs to `project/[project]-test-scripts.md`. Future expansion: could plan all test pyramid levels (unit, integration, e2e).
- **Test Manager checkpoint** added to the human checkpoint matrix in `AGENTS.md` — UAT test scripts require approval before Developer begins.
- **`agents/GITWRANGLER.md`** — twelfth agent. Handles Git/GitHub operations: creates commits and PRs, monitors CI/CD pipeline status (polling at 1 minute then 15 seconds), diagnoses failures without fixing code, maintains repository health (detects dead branches, merge conflicts, stale PRs). Requires human approval for all branch deletions. Logs all CI/CD failures and health check findings in `observations/gitwrangler/` for Retroer review.
- **GitWrangler checkpoint** added to the human checkpoint matrix in `AGENTS.md` — branch deletions require explicit approval before execution.
- **`CLAUDE.md`** — Claude Code entry point. Read automatically at session start. Tells Claude Code which agent role to adopt, where the governing documents are, the non-negotiable rules, and how to open a session.
- **`.claude/settings.example.json`** — committed base permissions template. Copy to `.claude/settings.json` per project and add stack-specific `allow` rules.
- **`.gitignore`** — covers Claude Code local settings, `.env` files, OS artefacts, and common build outputs. Stack-specific entries added when tech stack is confirmed.
- **`SETUP-BASE-REPO.md`** — one-time guide for framework owners: create the GitHub Template Repository, configure branch protection, fill CODEOWNERS, connect the GitHub MCP server.
- **`SETUP-NEW-PROJECT.md`** — per-project guide: use the template to create a new repo, connect VS Code (including auto-save configuration), install and authenticate Claude Code, configure `.claude/settings.json`, and run the first Specifier session.
- **`CODEOWNERS`** entries added for `CLAUDE.md`, `.claude/`, `SETUP-BASE-REPO.md`, `SETUP-NEW-PROJECT.md`, `.gitignore`, `TEST_MANAGER.md`, `GITWRANGLER.md`.
- **`README.md` as scaffold staple** — present from project start, initialised by the Planner from `project/spec.md` content, updateable by both Documenter and human contributors. Independent of the Documenter so every project has a front door regardless of whether the Documenter is run.
- **`docs/runbooks/`** — folder convention with `README.md` and `_template.md` defining a consistent runbook format (symptom → severity → immediate response → diagnosis → resolution → escalation → post-incident).
- **Documenter checkpoint** added to the human checkpoint matrix in `AGENTS.md` — run scope is approved before any document is produced.
- **12th Retroer analysis dimension** — Documentation Adequacy. Tracks whether docs stayed current, whether runbooks proved accurate when invoked, whether `README.md` drift occurred.

### Changed
- **`AGENTS.md`** — role table, pipeline diagram, repo structure, human checkpoint matrix all updated to include Test Manager and GitWrangler.
- **`agents/PLANNER.md`** — now produces test-manager-brief (#2) and gitwrangler-brief (#4), plus initialises `README.md` at project start, and produces an eighth output: `[project]-documenter-brief.md`. All briefs renumbered to 1-11.
- **`agents/RETROER.md`** — twelve analysis dimensions instead of eleven.
- **`HOW-TO-USE.md`** — repo structure, agent overview (now 13 agents), starting prompts, and human checkpoints all updated to include Test Manager and GitWrangler.

### Removed
- (none)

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
