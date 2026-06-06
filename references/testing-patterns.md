# Testing Patterns

> Scope: generic testing principles. Tech-stack-agnostic. Specific frameworks and assertion libraries belong in their own reference files (e.g. `references/jest.md`, `references/pytest.md`).

## The test pyramid

Aim for roughly:

- **80% unit tests** — fast, isolated, deterministic. Test individual functions and modules.
- **15% integration tests** — verify components work together. Touch the database, file system, or other modules — but not external networks.
- **5% end-to-end tests** — verify the full system from the outside. Slow, expensive, brittle. Few but high-leverage.

If your distribution is inverted (lots of e2e, few unit tests), the suite will be slow, flaky, and resistant to refactoring. Re-balance.

## DAMP over DRY in test code

In production code: **DRY** (Don't Repeat Yourself).

In test code: **DAMP** — Descriptive And Meaningful Phrases.

A test should read top to bottom. The reader should understand what's being tested without traversing helpers or fixtures. Repetition in tests is acceptable; obscurity is not. A clever helper that DRYs three tests but obscures what each one verifies is a step backwards.

## The Beyoncé Rule

If you liked the behaviour, you should have put a test on it.

Every observable behaviour another agent, user, or system depends on must have a test. There are no exemptions for "small" features, "obvious" code, or "trivial" fixes. The Beyoncé Rule is universal.

## Test naming

A test name should describe **what is being verified**, not **what is being called**.

- Bad: `test_login` — what about login?
- Bad: `test_login_function_works` — what does "works" mean?
- Good: `test_login_with_valid_credentials_returns_session_token`
- Good: `test_login_with_expired_password_returns_403_with_password_expired_message`

A failing test name should tell you what's broken without reading the test body.

## Determinism

Tests must produce the same result every time they run, regardless of:
- The order tests run in.
- The time of day, day of week, or timezone.
- Network conditions.
- The machine they run on.

Flaky tests are bugs. Quarantine them, fix them, and re-enable them — do not ignore them. A flaky test in CI erodes trust in the entire suite.

## Fakes, fixtures, mocks, stubs

Use the right tool:

- **Fixtures** — pre-built data used as input. Best for unit and integration tests with deterministic shape.
- **Fakes** — working implementations with shortcuts (e.g. in-memory database). Best when behaviour matters more than identity.
- **Stubs** — return canned answers. Best when the dependency's behaviour isn't under test.
- **Mocks** — assert on how a collaborator was called. Use sparingly. Heavy mock usage creates tests coupled to implementation, not behaviour.

Mock the *boundary*, not the *internals*. Mocking your own classes is a code smell.

## Guard tests (regression prevention)

Every bug fix gets a test that fails before the fix and passes after. Without the guard, the bug returns. This is non-negotiable.

The guard test must reproduce the original issue. A "test the fix" that doesn't fail without the fix is theatre.

## Test scope

A unit test verifies one thing. If a test name uses "and", it is probably two tests.

Multiple assertions in a single test are fine if they verify a single behaviour from multiple angles. They are not fine if they verify two independent behaviours.

## Coverage as a metric

Coverage is a leading indicator, not a target.

- 100% coverage with shallow assertions is worse than 70% coverage with deep assertions.
- Coverage on critical paths matters more than coverage on logging code.
- Use coverage to find *untested* code, not to declare *tested* code complete.

## Test data

- Never use production data in tests. Generate or use anonymised fixtures.
- Test data must be self-explanatory. `User { name: "Alice", role: "admin" }` is better than `User { name: "x1", role: 1 }`.
- Beware of data coupling — when ten tests share one fixture, changing the fixture breaks all ten. Localise.

## Tests as documentation

Read tests to learn the system. The best test suites teach the reader what the system does, what it doesn't do, and what the edge cases are.

If a new contributor can't understand the system from its tests, the tests are documentation in name only.

## References

- Test Pyramid — Martin Fowler: https://martinfowler.com/articles/practical-test-pyramid.html
- Software Engineering at Google (Chapters 11–14 on testing): https://abseil.io/resources/swe-book
- DAMP not DRY in tests — discussion: https://stackoverflow.com/questions/6453235/what-does-damp-not-dry-mean-when-talking-about-unit-tests
