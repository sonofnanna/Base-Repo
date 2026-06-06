# Security Policy

This document describes what content is and is not safe to include in a repository based on this framework, and how to report a security concern.

## Scope

This policy covers:
- The framework itself (this repository).
- Repositories created by copying this framework as a starting scaffold.

It does **not** cover the security of applications built with the framework. That is governed by the project's own security review process — see `agents/SECURITY_PENTESTER.md` and `references/security-checklist.md`.

## What is safe to commit

- Generic agent instruction files (`agents/*.md`).
- Generic reference checklists (`references/*.md`).
- Persona descriptions that describe **roles**, not real individuals.
- Tool documentation that describes **conventions**, not credentials.
- Project-level non-sensitive metadata (project names, milestone titles, run summaries).
- Architecture Decision Records (`docs/adr/`) — assuming they reference systems but not credentials.

## What must never be committed

- **Secrets, credentials, API keys, tokens.** These live in a secrets manager, a CI secret store, or a local `.env` file (which must be in `.gitignore`).
- **Production database connection strings** with embedded credentials. Use environment variables.
- **Personal data of real users.** Test data must be synthetic.
- **Internal infrastructure identifiers that grant access** — e.g. cloud account IDs combined with role names that map to those accounts, in a way that an external attacker could use for reconnaissance.
- **Customer or client data.** Even with permission, raw customer data does not belong in source control.
- **PII of team members** beyond what is necessary for `CODEOWNERS` (which uses GitHub handles, not personal emails or phone numbers).

## What may or may not be safe — depends on context

The following are **sometimes safe** and **sometimes not.** A human must decide per repository:

- Internal system identifiers (project IDs, group emails, account names) that are useful for agents but expose internal structure to anyone who reads the repository.
- Real persona profiles derived from actual stakeholders — useful for design but potentially sensitive about real people.
- Tool conventions that imply internal access patterns (e.g. "all engineers can read the prod logs") — useful for context but informative to an attacker.

If in doubt, **make the repository private** or move sensitive content into a separate, access-controlled location.

## Public vs. private repositories

If this framework is being used to build software for an organisation, the framework instance should typically be in a **private repository**. The framework itself (this scaffold) may be public; instances populated with organisation-specific tool docs, personas, and project context typically should not be.

When forking or cloning to a public location:
- Remove or genericise all `tools/<system>.md` files that contain organisation-specific identifiers.
- Remove or genericise all `personas/*.md` files that describe real people or roles in identifiable detail.
- Audit `CHANGELOG.md` and `variations.md` for references to specific infrastructure or personnel.
- Audit `project/` for anything that should not be public.

## Reporting a security issue with the framework

If you discover a security issue with the framework itself — for example, an instruction that could be misused to bypass intended controls, or a default that exposes sensitive content — please report it:

1. Do **not** open a public GitHub issue describing the vulnerability.
2. Contact the repository owner directly via the channels listed in `CODEOWNERS`.
3. Include: a description of the issue, steps to reproduce, the potential impact, and any suggested mitigation.

Security reports are triaged within reasonable time. Fixes are documented in `CHANGELOG.md` once available.

## Reporting a security issue with an application built using the framework

That belongs to the application's own security policy, not this one. See the application repository.

## Agent behaviour and security

Agents in this framework operate under the rules in `AGENTS.md`. Specifically:

- Agents must **never commit secrets** or include credentials in any output.
- Agents must **never modify** secrets, credentials, or security configuration without explicit human approval.
- Agents must **stop and report** if they encounter a secret in the codebase (it should not be there).
- Agents must **stop and report** if they encounter behaviour that appears designed to bypass security controls.

These rules apply to every agent regardless of role.
