# observations/ — Cross-Agent Observation Log

This folder is the shared observation log for all agents. Any agent may write to it. No agent acts on another agent's observation without explicit human direction.

---

## What observations are

An observation is something noticed **outside an agent's own scope** — a potential issue, gap, risk, or question that belongs to a different agent's domain or requires human judgement. Observations are not action items for the observing agent. They are flags.

Examples:
- The Developer notices a spec requirement that appears impossible to implement as written → observation.
- The Auditor notices a folder structure inconsistency that should be flagged to the Retroer → observation.
- The Release Engineer notices the solutions architecture and the as-built code diverge → observation.

Observations do **not** replace the `## Observations` section in run outputs (which is the immediate in-run flag to the human). The `observations/` folder is the persistent cross-session record.

---

## Folder structure

```
observations/
└── run-N/
    ├── [agent-name]-observations.md    ← one file per agent per run
    └── ...
```

Each development cycle gets a `run-N/` subfolder matching the current Auditor run number. This keeps observations aligned with the audit trail.

---

## File format

Each observation file follows this format:

```markdown
# Observations — [Agent Name] — Run N

**Date:** [date]
**Session:** [brief description of what the agent was doing]

---

## OBS-[N]: [Short title]

**Raised by:** [Agent name]
**Directed to:** [Which agent or "Human"]
**Severity:** Blocker / High / Medium / Low / Informational
**Status:** Open / Acknowledged / Resolved

**Description:**
[What was observed. Be specific — file path, line number, or document section where possible.]

**Why it matters:**
[What goes wrong if this is ignored.]

**Suggested action:**
[What the observing agent thinks should happen — but does NOT act on without human approval.]

---
```

---

## Rules

- **Any agent may write.** Observations are not gated.
- **No agent acts on another's observation.** Acting requires human direction.
- **Every open observation must be reviewed by the Retroer** at the end of the cycle. The Retroer surfaces patterns across observations and proposes systemic fixes.
- **Never overwrite a previous run's folder.** Observations are part of the audit trail.
- **Observations ≠ findings.** Auditor findings go in `audit/run-N/`. Pentester findings go in `pen-test/run-N/`. This folder is for out-of-scope flags from any agent.

---

## Who reads observations/

| Reader | When | Purpose |
|---|---|---|
| Human | Any time | To stay informed of cross-cutting concerns between agent runs |
| Auditor | Phase A | To understand prior cross-agent flags before designing tests |
| Retroer | End of cycle | Primary consumer — aggregates patterns and proposes systemic improvements |
| Planner | Next cycle start | To incorporate recurring observations into downstream briefs |
