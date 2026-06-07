# personas/ — Humans Involved in the Work

This folder contains one `.md` file per **human role** that participates in or is affected by the work — both **end users** of the software being built and **engineering or business humans** the agents collaborate with or report to.

The purpose is to give every agent a single source of truth for who the humans are, what they care about, and how to communicate with or design for them. Without this, the Auditor invents personas, the Designer makes assumptions about user behaviour, and the Architect can't ground stakeholder questions.

## Convention

Each persona has its own file at `personas/<role-name>.md` (lowercase, hyphenated).

Agents read the folder, not a hardcoded list. **Adding a new file here is enough to make it discoverable by every agent that uses personas.**

## What's added per project

The Planner generates persona files during planning, based on the user roles defined in `project/spec.md`. Examples:
- End-user personas (`shopper.md`, `b2b-buyer.md`, `admin.md`)
- Stakeholder personas (`product-owner.md`, `business-analyst.md`)
- Engineering personas (`backend-engineer.md`, `data-engineer.md`)
- Operational personas (`support-agent.md`, `ops-engineer.md`)

Reused personas from prior projects in the same organisation can be carried forward — the Planner identifies these during the clarification pass.

## File format

Use `_template.md` as the starting point. Each persona file must contain:

```markdown
# Persona: [Role Name]

## Role type
End user | Stakeholder | Engineering | Operational

## Background
Who is this person? What is their working context — industry, seniority, day-to-day responsibilities?

## Technical skill
How comfortable are they with technology, with this domain, with the specific systems involved? Be specific — "moderately technical" is too vague. "Comfortable with spreadsheets and web apps; not familiar with SQL or APIs" is useful.

## Primary goals
What is this person trying to accomplish, in their own terms? Three to five concrete goals.

## Frustrations
What gets in their way? What have they complained about in past systems? What would cause them to abandon a task?

## Communication preferences
How do they want to be communicated with by the system? Formal/casual, terse/verbose, with/without jargon, with/without confirmations.

## Success criteria
How will this person know the system has worked for them? (For end users, this becomes UAT acceptance criteria. For stakeholders, this becomes signoff criteria.)

## Out-of-scope expectations
What might this person expect that is explicitly NOT in scope for this project? Documenting this prevents the agents from over-promising and helps the Auditor stay disciplined during UAT.
```

## Which agents read which personas

| Agent | When |
|---|---|
| Architect | When spec materials reference a user role — reads the persona to ground the interview. Flags if a role appears in spec but has no file. |
| Planner | Generates per-project persona files. References them in the Designer brief and Auditor brief. |
| Designer | Designs for the personas — flows, copy, error messages, accessibility considerations are all persona-dependent. |
| Developer | Reads personas to understand expected user behaviour at the boundary (form inputs, error responses, etc.). Does not invent persona behaviour. |
| Auditor | **Adopts** personas during UAT (Phase B). Reads the persona before each scenario and stays in character. |
| Release Engineer | Reads personas to understand who the documentation serves. |
| Retroer | Reviews whether persona definitions were adequate. Auditor UAT findings that say "the persona wouldn't do this" indicate persona gaps — propose updates. |

## Rules

- Personas are **roles, not individuals.** Do not include names of real people or personally identifiable information.
- Personas evolve. When a UAT cycle reveals that a persona was inadequate, the Retroer proposes persona updates as part of the retro.
- Multiple personas can apply to the same workflow. The Designer specifies which personas a given screen or flow is designed for.
