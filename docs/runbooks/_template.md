# Runbook: [Scenario name]

> Copy this file to `docs/runbooks/<scenario-name>.md` and fill in every section. Do not leave placeholder text in committed runbooks.

## Symptom

How do you know this is happening? Be specific. List observable signals:
- [e.g. Alert from monitoring: "API p95 latency > 5s for 2+ minutes"]
- [e.g. User reports: "I can't log in", and at least N reports in M minutes]
- [e.g. Health endpoint returns non-200]

If the symptoms are ambiguous or could indicate multiple issues, list the differential — which other scenarios could look the same and how to distinguish them.

## Severity

- [SEV-1 / SEV-2 / SEV-3 — define what each level means in the project's incident severity scheme]
- What user impact does this scenario have? Whom does it affect, and how many?

## Immediate response (first 5 minutes)

The first actions to take before deep diagnosis. Typically:
- [Acknowledge the alert / page]
- [Notify the on-call channel: "Investigating [scenario]"]
- [Initial defensive action if applicable: pause traffic, scale up, enable maintenance mode]

## Diagnosis

Step-by-step diagnostic procedure. Each step should narrow the cause.

1. **Check [system / metric].** Where to look, what counts as normal vs abnormal.
2. **Verify [hypothesis].** Specific commands or queries to run. Expected output. What it means if you see something else.
3. **Inspect [logs / dashboards / traces].** Where to find them. What to look for.

Note decision points clearly:
- If [observation A] → proceed to resolution path 1.
- If [observation B] → proceed to resolution path 2.
- If neither → escalate (see Escalation section).

## Resolution

For each diagnostic outcome, the corresponding resolution steps:

### Path 1: [diagnostic outcome]

1. Step one — exact command or action.
2. Step two.
3. Verify resolution — how to confirm the issue is fixed.

### Path 2: [diagnostic outcome]

1. ...

## Escalation

When to escalate, and to whom.

- If [condition], escalate to [role/person] via [channel].
- If [condition], page [on-call rotation].
- If [condition], notify [stakeholder] before continuing.

Reference `CODEOWNERS` or organisational on-call schedules — do not hardcode names that will go stale.

## Post-incident

Once the immediate issue is resolved:

- [ ] File an incident report (link to template if one exists).
- [ ] Update this runbook if the diagnostic or resolution steps need refinement.
- [ ] Identify any related runbook gaps and flag them to the Release Engineer.
- [ ] If root cause analysis indicates a code fix is needed, file an issue using `.github/ISSUE_TEMPLATE/bug_report.md`.
- [ ] If a variation from any governing document was made during response, record it in `project/variations.md`.

## References

- Related ADRs: [link any]
- Related runbooks: [link any]
- External documentation: [link any]
- Last incident invoking this runbook: [link if applicable]

---

*Last reviewed: [date] by [reviewer]. Review at least annually or after any invocation.*
