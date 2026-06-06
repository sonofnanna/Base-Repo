<!--
Pull request template for repositories using this AI coding framework.
Fill in every section. Empty sections suggest incomplete work.
-->

## Summary

What does this PR do? One or two paragraphs. Focus on outcome, not mechanics.

## Agent and milestone

- **Agent producing this change:** [Specifier / Scoper / Planner / Designer / Developer / Verifier / User / Deployer / Security Pentester / Retroer / Human]
- **Milestone:** [Milestone number and title from `project/scope.md`, or N/A]
- **Run number (if applicable):** [e.g. `verifier/run-3`, `uat/run-2`]

## Linked agent outputs

- Specification: `project/spec.md`
- Scope: `project/scope.md`
- Brief: `project/[project]-[agent]-brief.md`
- Prior run outputs that motivated this change: [list]

## Checklist

- [ ] All acceptance criteria for the milestone are met.
- [ ] Tests added for new behaviour (see `references/testing-patterns.md`).
- [ ] Security review applied per `references/security-checklist.md` for code changes.
- [ ] No hardcoded secrets, credentials, or tokens.
- [ ] `project/sources.md` updated if new framework/library usage was introduced.
- [ ] Architecture Decision Record(s) added to `docs/adr/` if a significant architectural choice was made.
- [ ] `project/variations.md` updated if this PR includes any approved deviation from a governing document.
- [ ] `CHANGELOG.md` updated if this PR changes the framework itself (not the application).

## Verifier and User PASS evidence (for Deployer PRs only)

- Verifier PASS: `verifier/run-N/summary.md`
- User PASS: `uat/run-N/summary.md`
- Security Pentester PASS (if required): `pen-test/run-N/summary.md`

## Reviewer notes

Anything reviewers should pay special attention to. Known risks, areas of uncertainty, alternative approaches considered.

## Out of scope

Anything related but explicitly **not** in this PR. Prevents reviewer scope creep.
