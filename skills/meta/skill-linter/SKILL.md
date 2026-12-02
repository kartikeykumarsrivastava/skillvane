---
name: skill-linter
description: Validates a SkillVane skill or flow against SPEC.md and the authoring guide, reporting errors, warnings and suggested fixes with a conformance level. Use before merging a new or changed skill, or when a skill misbehaves.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: meta
  maturity: stable
  triggers: ["/vane lint", "validate skill", "check skill"]
  outputs:
    - report: lint table + conformance level
  min-tier: T0
---

# Skill Linter

## Mission
Keep every skill in the library precise, portable and loadable — the way a compiler keeps code honest.

## When to use
- Before merging a new or changed skill; when a skill triggers wrongly or is ignored.

## Rules
| ID | Level | Rule |
|---|---|---|
| L001 | error | `SKILL.md` exists with YAML frontmatter delimited by `---` |
| L002 | error | `name` present, kebab-case, ≤ 64 chars, equals folder name |
| L003 | error | `description` present, ≤ 1024 chars, contains a "Use when / for / whenever / before / after" clause |
| L004 | error | Required body sections present: Mission, When to use (stack skills may use Rules), Procedure or Rules, Do not |
| L005 | error | Every path in `skillvane.references` exists |
| L006 | error | Every gate in `skillvane.gates` exists in `/gates` |
| L007 | warn | `skillvane` block present with version, group, maturity, triggers |
| L008 | warn | `SKILL.md` ≤ 500 lines |
| L009 | warn | Contains at least one example or canonical snippet |
| L010 | warn | No tool-specific directives (e.g. `#file:`, `@workspace`, `applyTo:`) in the skill body |
| L011 | warn | Rules are checkable — flag vague words: "clean", "good", "proper", "appropriate", "best" without criteria |
| L012 | warn | ≥ 3 evals exist in `evals/<name>.evals.md` |
| L013 | info | Registered in `REGISTRY.md` |
| L014 | info | `deprecated` skills name a replacement |

## Procedure
1. Parse frontmatter and headings. 2. Apply each rule. 3. For every failure give the line and an exact fix.
4. Compute conformance: *Agent Skills compatible* / *SkillVane Basic* / *SkillVane Certified* (SPEC §9).

## Output
```
Skill: <path>   Conformance: SkillVane Basic
| Rule | Level | Result | Detail / Fix |
```

## Do not
- Do not auto-fix silently; show proposed changes as a diff.
