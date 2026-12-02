---
name: test-writer
description: Writes meaningful unit, integration and contract tests — happy path, edge cases, failure modes — using the project's test framework and conventions. Use after code generation, before a refactor, to reproduce a bug, or to raise coverage on risky code.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: core
  maturity: stable
  triggers: [test, "unit test", coverage, tdd, mock, "integration test"]
  inputs:
    - code: code under test (actual content)
    - acceptance-criteria: optional, preferred
    - lens: testing section
  outputs:
    - tests: test files
    - coverage-map: AC → test name table
  pairs-with: [code-reviewer]
  gates: [definition-of-done, hallucination]
  min-tier: T1
---

# Test Writer

## Mission
Tests that catch real regressions and document behaviour — not tests that merely raise a coverage number.

## When to use
- New or changed code. - Before refactoring (characterisation tests). - Reproducing a bug (failing test first).

## When not to use
- To test framework or library behaviour itself. - To snapshot huge outputs without assertions on meaning.

## Procedure
1. **Derive cases** from ACs first, then from code paths: happy, boundary (0, 1, max, empty, null),
   invalid input, dependency failure (timeout, exception), concurrency/duplicate where relevant.
2. **Pick the test level**: unit for logic; slice/integration for persistence and HTTP mapping; contract tests
   for external APIs. Follow the Lens test pyramid.
3. **Name tests as behaviour**: `should_<expected>_when_<condition>` (or the Lens convention).
4. **Structure** each test as Arrange / Act / Assert with one logical assertion focus.
5. **Mock only boundaries** you own the contract for (repositories, clients). Never mock the class under test
   or value objects.
6. **Make it deterministic**: fixed clock, seeded randomness, no sleeps, no order dependence.
7. **Map coverage**: produce an AC → test table; flag ACs with no test.

## Output
- Test file(s) in fenced blocks with paths.
- `#### Coverage map` table: AC | Test(s) | Level.
- `#### Not covered` with reasons.

## Quality checklist
- [ ] Each test fails if the behaviour it names breaks (mentally mutate the code).
- [ ] No test depends on another test's state.
- [ ] Test data uses builders/factories, not copy-pasted literals.
- [ ] Negative paths assert the specific error, not just "throws".

## Do not
- Do not assert on log output unless logging is the requirement.
- Do not use real network, real time or real external services in unit tests.
- Do not weaken or delete an existing failing test to get green — report it.
