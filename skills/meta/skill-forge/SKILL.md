---
name: skill-forge
description: Interviews the user and authors a new SkillVane skill — description, contracts, procedure, checklist, prohibitions and evals — that conforms to SPEC.md and passes skill-linter. Use when someone wants to capture team expertise, a convention or a repeatable workflow as a new skill.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: meta
  maturity: stable
  triggers: ["/vane forge", "create a skill", "new skill", "capture this as a skill"]
  outputs:
    - skill: skills/<group>/<name>/SKILL.md
    - evals: evals/<name>.evals.md
    - registry-row: line for REGISTRY.md
  pairs-with: [skill-linter]
  gates: [hallucination]
  min-tier: T1
---

# Skill Forge

## Mission
Turn tacit team knowledge into a precise, reusable, testable skill in under 10 minutes.

## When to use
- A convention or workflow keeps being explained to the AI by hand.
- An incident revealed a rule the AI should always follow.

## When not to use
- An existing skill covers it — extend that skill instead.

## Procedure
1. **Interview** (ask in one message, max 7 questions; skip what is already known):
   1. What task should this skill make the AI do well? Give a real recent example.
   2. Which requests should trigger it? Which similar requests should *not*?
   3. What inputs does it need (files, tickets, data)?
   4. What does a perfect output look like? (paste one if possible)
   5. What mistakes have you seen AI or people make here? (→ *Do not*)
   6. Group: core, stacks, domain, meta or custom?
   7. Any conventions/standards it must follow (links, docs)?
2. **Name** it: kebab-case, verb-noun or noun-role (`flyway-migrator`, `kafka-consumer`).
3. **Write the description** using the formula in `docs/authoring-guide.md`.
4. **Draft** `SKILL.md` from `templates/SKILL.template.md`: all required sections, checkable rules, at least
   one example, depth moved into `references/` if > 500 lines.
5. **Write ≥ 3 evals** (happy path, boundary, must-not).
6. **Self-lint** with `skill-linter` rules; fix all errors.
7. **Output** the files plus the REGISTRY row and CHANGELOG line.

## Do not
- Do not invent team conventions the user did not state — mark gaps as `<!-- TODO: confirm -->`.
- Do not create a skill that duplicates an existing one; propose extending it instead.
