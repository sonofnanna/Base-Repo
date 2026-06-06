# tools/ — External Systems the Agents Touch

This folder contains one `.md` file per **external system** that an agent might interact with: hosting platforms, databases, issue trackers, design tools, communication platforms, third-party APIs, and so on.

The purpose is to give every agent a structured, authoritative reference for *what each system is, who owns it, what conventions apply, and what to read before touching it.* Without this, agents make bad assumptions about external systems — assumptions that downstream agents inherit silently.

## Convention

Each system has its own file at `tools/<system-name>.md` (lowercase, hyphenated).

Agents read the folder, not a hardcoded list. **Adding a new file here is enough to make it discoverable by every agent** — no edits to agent instructions required.

## What's always present

- `github.md` — the version control and code review platform (constant assumption of this framework).
- `vscode.md` — the editor and development environment (constant assumption of this framework).

## What's added per project

The Planner generates additional tool docs as needed during planning, based on the confirmed specification. Examples:
- Cloud provider (`aws.md`, `gcp.md`, `azure.md`)
- Database systems (`postgres.md`, `mongodb.md`, `bigquery.md`)
- Issue/project trackers (`asana.md`, `jira.md`, `linear.md`)
- Design and prototyping (`figma.md`)
- Communication (`slack.md`, `teams.md`)
- Identity providers (`okta.md`, `auth0.md`, `kinde.md`)
- Analytics, observability, CDNs, asset hosts, etc.

## File format

Each tool doc must contain the following sections:

```markdown
# [System Name]

## What it is
One paragraph: what this system does and why it's in use on this project.

## Who owns it
The human role or team responsible for this system. Account holder, admin, or escalation contact.

## How agents interact
What operations agents are allowed to perform (read-only, read-write, restricted). Authentication method. Permission scope.

## Conventions
The project- or organisation-specific patterns: naming, folder structure, branch policies, label taxonomy, etc.

## Read before touching
Specific documents, dashboards, or accounts the agent must read before acting on this system.

## Out of bounds
What agents must never do with this system (delete production data, modify billing settings, etc.).

## References
Links to official documentation and any internal docs.
```

## Which agents read which tool docs

| Agent | When |
|---|---|
| Specifier | If a tool is mentioned in spec materials, read it to ground the interview. |
| Scoper | When ordering milestones — tool constraints often dictate sequencing. |
| Planner | Reads all relevant tool docs; references them in downstream briefs. |
| Designer | Any tool that affects design (Figma, design systems, brand sites). |
| Developer | **Every tool the build will touch.** Cite the tool doc in `project/sources.md`. |
| Deployer | The deployment target tool(s). |
| Security Pentester | Tools that form the deployed surface (hosting, auth, CDN). |
| Retroer | Reviews whether new tool docs were needed mid-cycle (a signal of planning gaps). |

## Rules

- Tool docs are **descriptive, not prescriptive about features.** They describe how to *interact* with the system on this project — not how the system itself works internally.
- Tool docs must be updated when conventions change. A stale tool doc is worse than no tool doc.
- Never include secrets, credentials, or tokens in a tool doc. Reference where they live (secrets manager, env var name), not the values themselves.
