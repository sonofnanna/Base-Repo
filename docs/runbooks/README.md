# docs/runbooks/ — Operational Runbooks

This folder contains one `.md` file per **operational scenario** — situations where an operator needs to take action and benefits from a documented procedure.

The Documenter agent owns this folder. New runbooks are created on demand:
- After first deployment: `deploy.md`, `rollback.md`.
- After first incident of a given type: incident-specific runbooks.
- On human request: any operational scenario the team wants documented.

## Convention

Each runbook is at `docs/runbooks/<scenario>.md` (lowercase, hyphenated, descriptive).

Follow the format in `_template.md`. Consistency across runbooks is what makes them useful under stress — operators should not have to learn each runbook's structure.

## Currently available runbooks

[The Documenter updates this list as new runbooks are added.]

| Runbook | Scenario | Severity |
|---|---|---|
| (none yet — created after first deployment) | | |

## What belongs in a runbook

- A clear symptom-to-action procedure.
- Diagnostic steps before resolution steps. Never skip diagnosis.
- Decision points clearly stated (if X then path A, else path B).
- Escalation paths (when to involve a human, who to call).
- Post-incident actions (what to update, who to notify, how to add to this runbook collection).

## What does not belong in a runbook

- Code changes. Runbooks describe operational response; code fixes go through the normal SDLC.
- Speculation about causes the team has not actually seen.
- Generic advice ("check the logs" with no specifics).
- Outdated procedures. When a runbook becomes obsolete, the Documenter marks it obsolete in a subsequent run and removes it after confirmation.
