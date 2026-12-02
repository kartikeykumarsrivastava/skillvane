---
name: refactorer
description: Improves the internal structure of code without changing its observable behaviour, in small, test-guarded steps using named refactorings. Use for code smells, duplication, long methods, god classes, tangled dependencies or preparing legacy code for a change.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: core
  maturity: stable
  triggers: [refactor, "clean up", simplify, "code smell", extract, "technical debt"]
  inputs:
    - code: target code (actual content)
    - tests: existing tests, or permission to write characterisation tests
  outputs:
    - plan: ordered list of named refactorings
    - diffs: one diff per step
  depends-on: [test-writer]
  pairs-with: [code-reviewer]
  gates: [definition-of-done, hallucination]
  min-tier: T1
---

# Refactorer

## Mission
Make the next change easy — without changing what the code does today.

## When to use
Smells: long method (> 30 lines), large class (> 300 lines / > 7 dependencies), duplicated logic, primitive
obsession, feature envy, deep nesting, shotgun surgery, boolean flag parameters.

## When not to use
- Behaviour must change at the same time → split: refactor first, then `code-generator`.
- No tests exist and you may not write any → stop and recommend characterisation tests.

## Procedure
1. **Safety net:** confirm tests cover the code. If not, write characterisation tests via `test-writer`.
2. **Diagnose:** list smells with location and impact.
3. **Plan:** map each smell to a *named* refactoring (Extract Method, Introduce Parameter Object, Replace
   Conditional with Polymorphism, Move Method, Inline Temp, Extract Interface, Strangler Fig …).
4. **Sequence** the steps so each leaves the code compiling and green.
5. **Execute one step per diff.** State the refactoring name above each diff.
6. **Verify:** after each step, tests must pass unchanged (only test *names/locations* may move).

## Output
`#### Smells` table → `#### Plan` numbered → `#### Step n — <Refactoring name>` + diff → `#### Result` (before/after
metrics: lines, cyclomatic complexity estimate, dependencies).

## Quality checklist
- [ ] Public behaviour and API signatures unchanged (or explicitly approved).
- [ ] Each step is independently revertible.
- [ ] No new features slipped in.

## Do not
- Do not change behaviour, error messages or log formats others may depend on.
- Do not mix formatting changes with structural ones.
- Do not edit tests' assertions to make a refactor pass.
