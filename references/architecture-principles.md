# architecture-principles.md — Engineering Architecture Principles

> This file defines the standing architectural principles that govern every project built with this framework. The Architect reads this file when producing `docs/solutions-architecture.md` and must demonstrate how the proposed solution conforms to or explicitly deviates from each principle. Deviations require documented rationale and must be recorded in `project/variations.md`.

---

## 1. Separation of Concerns

Each component has one clearly defined responsibility. Business logic does not live in infrastructure code. Presentation does not contain data-access logic. Shared state is explicit and owned.

**In practice:**
- API handlers validate and route; they do not contain business rules.
- Database access is isolated behind a repository or data-access layer.
- UI components render; they do not fetch, transform, or store.

---

## 2. Explicit Over Implicit

Configuration, dependencies, and behaviour are stated explicitly. Hidden defaults, magic strings, and environment-sensitive code paths are documented or eliminated.

**In practice:**
- All configuration is externalised (environment variables, config files) and documented in `.env.example`.
- Dependencies are pinned to exact versions. No `*` or `latest`.
- Branching logic that changes behaviour by environment is clearly marked and tested in each environment.

---

## 3. Security by Default

Every component is designed with the assumption that inputs are hostile and the network is untrusted. Security is not a final pass — it is built into the initial design.

**In practice:**
- Authentication and authorisation are applied at every protected entry point, not added retrospectively.
- All external inputs are validated and sanitised at the system boundary.
- Secrets are never in source code. Principle of least privilege applies to every service account, role, and token.
- Encrypted in transit (TLS). Encrypted at rest for sensitive data.

---

## 4. Design for Failure

Every integration can fail. Every network call can time out. Every database can become unavailable. The system degrades gracefully and communicates its state clearly.

**In practice:**
- Every external call has a defined timeout and failure response.
- Circuit breakers or retry logic are in place for critical integrations.
- The user always knows something went wrong, even if the system doesn't know why.
- Health check endpoints expose service status without exposing internal state.

---

## 5. Observable Systems

Logs, metrics, and traces are first-class outputs. A system that cannot be diagnosed in production is not production-ready.

**In practice:**
- Structured logging (JSON) with consistent fields: timestamp, level, correlation ID, context, message.
- Security events (auth failures, access denied, data mutations) are always logged.
- PII is never logged. Sensitive values are masked.
- Health and readiness endpoints are standard.

---

## 6. Data Integrity Over Speed

Correctness is non-negotiable. Performance optimisations that risk data integrity require explicit justification and compensating controls.

**In practice:**
- Write operations are atomic where correctness requires it.
- Idempotency is built in for operations that may be retried.
- Eventual consistency is an explicit choice with a documented tolerance window — never a default.
- Migrations are reversible. No destructive schema changes without a rollback path.

---

## 7. Evolutionary Architecture

The system is designed to change. Components are loosely coupled so one part can be replaced, scaled, or removed without cascading impact across the whole.

**In practice:**
- Public contracts (APIs, event schemas, database interfaces) are versioned.
- Internal implementation details are not exposed across boundaries.
- New functionality is added through extension, not modification of stable components.
- Breaking changes are flagged in ADRs and communicated before deployment.

---

## 8. Right-Sized Components

Components are sized for the problem, not the pattern. A monolith is the right starting point unless there is a specific, documented reason for distribution. Complexity is introduced deliberately, not aspirationally.

**In practice:**
- Microservices require a documented justification (independent scale, independent deployment, team boundary, or regulatory isolation).
- Shared libraries are preferred over shared services for shared logic.
- Do not abstract for hypothetical future requirements. Abstract when a pattern repeats three times with the same shape.

---

## 9. One Source of Truth Per Domain

Every data entity has exactly one authoritative system. Synchronisation between systems is explicit, monitored, and eventually consistent with a defined tolerance.

**In practice:**
- The architecture document (`docs/solutions-architecture.md`, then `docs/architecture.md`) maintains a Sources of Truth table.
- Duplicate storage is justified and documented — not accidental.
- Cache invalidation strategies are defined, not assumed.

---

## 10. Human-Readable Audit Trail

All significant state changes — especially those affecting data, access, or configuration — are traceable to who did what and when.

**In practice:**
- API mutations log the actor, action, and affected entity.
- Infrastructure changes go through version-controlled IaC — not manual console edits.
- ADRs record significant architectural decisions with context and alternatives.

---

## How to use this document

The **Architect** references this file when producing `docs/solutions-architecture.md`. For each principle, the solutions architecture document must either:

- Confirm conformance: state how the design upholds the principle.
- Document a justified deviation: state what the deviation is, why it is necessary, and what compensating control (if any) is in place. Record the deviation in `project/variations.md`.

The **Auditor** uses this document during code review (Architect persona) to verify that built code reflects the stated architectural approach.

The **Retroer** uses this document to identify patterns where the built system diverged from the stated architecture, and to propose principle refinements based on what was learned.
