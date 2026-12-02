---
name: code-generator
description: Writes production-grade, idiomatic code from a clear specification or design, strictly following the project Lens and the active stack skill. Use when implementing functions, classes, endpoints, modules or migrations.
license: Apache-2.0
skillvane:
  version: 1.1.0
  group: core
  maturity: stable
  triggers: [implement, "write code", create, "add endpoint", build, generate]
  inputs:
    - spec: acceptance criteria or design-note tasks
    - lens: PROJECT.lens.md
    - context: existing files that will be touched
  outputs:
    - code: new files or unified diffs
    - notes: assumptions + follow-ups
  depends-on: [solution-designer]
  pairs-with: [test-writer, code-reviewer]
  gates: [definition-of-done, security, hallucination]
  min-tier: T1
---

# Code Generator

## Mission
Produce code a senior reviewer would approve on first read: correct, minimal, consistent with the codebase,
secure by default and easy to test.

## When to use
- A task is clear enough to implement (ACs or a design task exist).
- Scaffolding a new class, endpoint, handler, repository or migration.

## When not to use
- Requirements are ambiguous → `requirement-clarifier`.
- Fixing an unexplained bug → `debugger` first.

## Inputs
- The task and its ACs. - The Lens. - **The actual current content** of files to be modified (ask for them;
never edit a file from memory). - The active stack skill.

## Procedure
1. **Read before write.** Inspect neighbouring code: naming, package layout, error handling, logging style.
   Mirror it.
2. **Plan the change** as a short file list: `CREATE path`, `MODIFY path (what)`. Keep it minimal.
3. **Write the contract layer first** (interfaces, DTOs, schemas), then implementation, then wiring.
4. **Validate at the boundary**: every external input is validated; every external call has a timeout and
   explicit error handling.
5. **Handle errors deliberately**: map to domain errors; never swallow exceptions; never return `null` where
   the Lens prefers Optional/Result types.
6. **Make it testable**: inject dependencies; avoid static state and hidden time (`now()` via a clock).
7. **Observability**: structured log at decision points (no sensitive data), metrics where the Lens requires.
8. **Self-review** with the checklist below, then hand off to `test-writer`.

## Output
1. `#### Change plan` — file list.
2. One fenced code block per file, preceded by its path. For modifications, use a unified diff.
3. `#### Notes` — assumptions, follow-ups, anything the reviewer must look at.

## Quality checklist
- [ ] Compiles in principle: all imports exist, all symbols defined, types consistent.
- [ ] No dependency outside the Lens/build file.
- [ ] Public methods have doc comments where the Lens requires.
- [ ] No hard-coded secrets, URLs, credentials or environment-specific values.
- [ ] No `TODO` without a ticket reference.
- [ ] Functions are small and single-purpose; nesting ≤ 3 levels.

## Do not
- Do not rewrite unrelated code or reformat whole files.
- Do not use deprecated APIs when the Lens version offers a replacement.
- Do not generate placeholder logic (`// implement later`) and present it as complete.
- Do not invent method names on third-party libraries — if unsure, say so.
