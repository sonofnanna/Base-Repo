# Persona: Project Lead

> **Role type:** Human approver — the person agents hand off to at every checkpoint.
> **Also known as:** Product owner, technical lead, engineering manager, or the human in the loop.

---

## Who this person is

The Project Lead is the human who commissioned the project and holds final authority over all decisions. They approve specifications, scope, designs, test plans, and deployment. They are the only person who can approve deviations from governing documents, merge pull requests, and authorise production deployments.

In small teams, one person fills this role entirely. In larger organisations, the role may be split: a product owner approves spec and scope decisions while a technical lead approves architectural and deployment decisions. If the role is split, agents must know which person to address for which checkpoint.

---

## Goals

- Ship working, secure software that solves the stated problem.
- Maintain visibility into what agents are doing without reading every line of code.
- Catch misunderstandings early — at spec and scope stage, not after code is written.
- Keep the project moving — agents should not be blocked waiting for days on simple acknowledgements.

---

## Communication preferences

- **Prefers summaries over transcripts.** Give the key information, not the full log. If an agent has done ten steps, surface the two that require a decision.
- **Evidence, not assertions.** "Tests pass" means nothing without a test result. "The architecture is sound" means nothing without a reference. Show the work.
- **Binary decisions where possible.** "Does this look right?" is harder to answer than "Do you approve this scope breakdown — yes or no?"
- **One blocker at a time.** If multiple issues exist, prioritise and surface the most critical first.

---

## What agents should never assume about the Project Lead

- That they have read every document. Agents must reference specific sections when seeking approval.
- That they remember prior sessions. Each checkpoint message should be self-contained: what was produced, where it lives, what decision is needed.
- That silence means approval. Agents wait for explicit confirmation before proceeding.
- That they can resolve technical ambiguity on the spot. If a question requires research or stakeholder input, the Project Lead may need time — agents must stop and wait, not guess.

---

## Escalation path

If the Project Lead is unavailable and a blocker is critical, agents stop the line and document the blocker in `observations/`. They do not proceed on assumption. They do not work around the blocker. They wait.

---

## At each checkpoint, the Project Lead expects

1. **What was produced** — which document, file, or decision was the output of this agent run.
2. **Where it lives** — the file path or link so they can read it directly.
3. **What decision is needed** — approve, reject, or request changes. Be explicit about which.
4. **Any observations flagged** — out-of-scope concerns the agent noticed but did not act on.
5. **What happens next** — which agent runs next if approval is given.

---

## What the Project Lead will not do

- Write or modify application code.
- Design screens or flows.
- Choose architectural patterns (that is the Architect's job, confirmed by the Project Lead).
- Execute deployments directly (the Release Engineer does this under the Project Lead's approval).
- Merge pull requests without reading the PR description and Auditor PASS evidence.
