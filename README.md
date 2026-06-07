# [Project Name]

> Replace this entire file's bracketed placeholders during project initialisation. The Planner fills in the project-specific sections from `project/spec.md`. Both the Documenter and human contributors may update this file as the project evolves — typically when new documentation is added (update the doc map) or when project status changes.

## Overview

[One paragraph: what this project does, who it serves, and what success looks like. Derived from `project/spec.md` section 1.]

## Status

[Pre-spec | In specification | In development | In testing | Deployed (dev) | Deployed (production) | Maintenance]

Last updated: [date]

## Quickstart

For developers joining this project: see [`docs/setup.md`](docs/setup.md) for full local setup. (If `docs/setup.md` does not yet exist, the project is still in early development — the Documenter agent produces it after the first milestone-complete.)

For an overview of the system as built: see [`docs/architecture.md`](docs/architecture.md).

For operational scenarios: see [`docs/runbooks/`](docs/runbooks/).

## Tech stack

[Tech stack from `project/spec.md` section 5 — languages, frameworks, databases, deployment target. The Planner fills this in at project initialisation. Update only when the stack changes (which should be rare and recorded in an ADR).]

| Component | Technology |
|---|---|
| [e.g. Frontend] | [e.g. React 18 + TypeScript] |
| [Backend] | [e.g. Node.js 20 + Express] |
| [Database] | [e.g. PostgreSQL 15] |
| [Hosting] | [e.g. AWS, GCP, Azure, on-prem] |

## Repository map

This repository uses the AI Coding Framework. Key documents and locations:

| Path | Purpose |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Universal governance — every agent reads this first |
| [`HOW-TO-USE.md`](HOW-TO-USE.md) | Guide to the AI development workflow |
| [`agents/`](agents/) | Generic agent instruction files |
| [`tools/`](tools/) | External system documentation |
| [`personas/`](personas/) | Human role definitions |
| [`references/`](references/) | Engineering practice checklists and tech-stack patterns |
| [`project/spec.md`](project/spec.md) | Confirmed project specification |
| [`project/scope.md`](project/scope.md) | Milestone breakdown |
| [`project/variations.md`](project/variations.md) | Approved deviations from governing documents |
| [`docs/architecture.md`](docs/architecture.md) | As-built architecture (produced by Release Engineer) |
| [`docs/setup.md`](docs/setup.md) | Local development setup (produced by Release Engineer) |
| [`docs/runbooks/`](docs/runbooks/) | Operational runbooks (produced by Release Engineer) |
| [`docs/adr/`](docs/adr/) | Architecture Decision Records (produced by Developer) |
| [`design/`](design/) | UI designs and flow specifications |
| [`src/`](src/) | Application source code |

## Current milestone

[The Planner fills in the current milestone from `project/scope.md`. Update at each milestone transition.]

- **In progress:** [Milestone N — Title]
- **Last completed:** [Milestone N-1 — Title]
- **Up next:** [Milestone N+1 — Title]

## Team and ownership

Code ownership and required reviewers are defined in [`CODEOWNERS`](CODEOWNERS).

Personas (the humans this project serves and works with) are in [`personas/`](personas/).

## Contributing

This project follows the AI Coding Framework. Contributions — whether by humans or AI agents — must follow the rules in [`AGENTS.md`](AGENTS.md) and the workflow in [`HOW-TO-USE.md`](HOW-TO-USE.md).

Before opening a pull request, read:
- [`AGENTS.md`](AGENTS.md) — universal governance.
- The relevant agent instruction file for the role you're working in (`agents/<ROLE>.md`).
- [`SECURITY.md`](SECURITY.md) — what is and is not safe to commit.

## License

[License — project-specific. Replace this section with the actual license terms or a reference to the LICENSE file.]

---

*Generated initially by the Planner from `project/spec.md`. Maintained by the Release Engineer and human contributors as the project evolves.*
