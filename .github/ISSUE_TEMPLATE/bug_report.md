---
name: Bug report
about: Report a defect in an application built with this framework
title: "[Bug] "
labels: bug
assignees: ''
---

## Summary

One sentence describing what is wrong.

## Where it happened

- **Application area / screen / endpoint:** [e.g. login page, `/api/orders` endpoint]
- **User role (persona):** [reference `personas/<role>.md` if applicable]
- **Environment:** [production / staging / dev / local]
- **Date and time observed:** [include timezone]

## What was expected

What should have happened?

## What actually happened

What did happen? Include error messages verbatim. Include screenshots, log lines, request/response payloads where relevant — with sensitive data redacted.

## Steps to reproduce

1. Step one — be specific
2. Step two
3. Step three

If the bug is intermittent, state how often it occurs and what differs between successful and failing attempts.

## Impact

Who is affected? How many users? What can they not do? Is there a workaround?

## Severity (suggested)

- [ ] Blocker — feature unusable, no workaround
- [ ] Major — feature degraded or workaround required
- [ ] Minor — small defect, low user impact
- [ ] Cosmetic — visual or wording only

Final severity is set by the Verifier or Security Pentester, not the reporter.

## Linked findings

If this bug was found by an agent, link the run output:
- `verifier/run-N/...` or
- `uat/run-N/...` or
- `pen-test/run-N/...`

## Additional context

Anything else relevant — browser, device, network conditions, recent changes that may relate.
