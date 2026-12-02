# 📜 SkillVane Skill Specification v1.0

**Status:** Stable · **Identifier:** `skillvane/1.0` · **Compatibility:** Superset of the open Agent Skills format
(a folder containing a `SKILL.md` with `name` and `description` frontmatter).

> Rule of thumb: **every SkillVane skill is a valid Agent Skill**, so it also loads natively in tools that
> understand Agent Skills. SkillVane-specific fields live under a single `skillvane:` key that other tools ignore.

---

## 1. Skill folder layout

```text
<skill-name>/
├── SKILL.md            # REQUIRED — frontmatter + instructions
├── references/         # OPTIONAL — deep-dive docs loaded on demand (*.md)
├── examples/           # OPTIONAL — worked input/output examples (*.md)
├── assets/             # OPTIONAL — templates, snippets, schemas (still text)
└── evals.md            # OPTIONAL — test scenarios (see §7); may also live in /evals
```

SkillVane is Markdown-only: scripts are expressed as **runnable code blocks inside Markdown** rather than
separate executables, so the whole pack is reviewable as documentation.

## 2. Frontmatter

```yaml
---
# ── Agent Skills core (required) ─────────────────────────────
name: code-generator                 # kebab-case, ≤ 64 chars, equals folder name
description: >-                      # ≤ 1024 chars: WHAT it does + WHEN to use it
  Writes production-grade code from a clear spec. Use when implementing
  functions, classes, endpoints or modules.
# ── Agent Skills core (optional) ─────────────────────────────
license: Apache-2.0
compatibility: Any AI coding assistant that reads Markdown
metadata:
  author: platform-team
# ── SkillVane extension (optional but recommended) ───────────────
skillvane:
  version: 1.2.0                     # SemVer of this skill
  group: core                        # core | stacks | domain | meta | <custom>
  maturity: stable                   # experimental | beta | stable | deprecated
  triggers: [implement, "write code", "add endpoint"]
  applies-when: "Lens stack contains java"   # natural-language activation condition
  inputs:                            # contract: what the skill needs
    - spec: acceptance criteria or a clear task statement
    - lens: PROJECT.lens.md
  outputs:                           # contract: what the skill produces
    - code: files or diffs
    - notes: assumptions list
  depends-on: [requirement-clarifier]  # soft prerequisites
  pairs-with: [test-writer]          # suggested next skills
  gates: [definition-of-done, security, hallucination]
  min-tier: T1                       # lowest autonomy tier at which it can act
  references:                        # files the skill may load in stage 3
    - references/checklist.md
---
```

### Field rules

| Field | Rule |
|---|---|
| `name` | `^[a-z0-9]+(-[a-z0-9]+)*$`, ≤ 64 chars, equals the folder name, unique in the registry |
| `description` | 1–1024 chars, third person, must contain a "Use when / for / before / after …" clause |
| `skillvane.version` | SemVer. Bump MAJOR when inputs/outputs contracts change |
| `skillvane.maturity` | `deprecated` skills must name a replacement in the body |
| `skillvane.triggers` | 2–10 short phrases; lowercase |
| `skillvane.gates` | Must reference files that exist in `/gates` |
| `skillvane.references` | Paths relative to the skill folder; each must exist |

## 3. Body structure

A SkillVane `SKILL.md` body uses these sections, in this order. Sections marked * are required.

| # | Section | Purpose |
|---|---|---|
| 1 | `# <Title>` * | Human name of the skill |
| 2 | `## Mission` * | One paragraph: the outcome this skill guarantees |
| 3 | `## When to use` / `## When not to use` * | Sharp activation boundaries |
| 4 | `## Inputs` * | What to collect before starting; what to ask if missing |
| 5 | `## Procedure` * | Numbered steps. Imperative voice. Each step verifiable |
| 6 | `## Output` * | Exact format of the answer (headings, tables, code blocks) |
| 7 | `## Quality checklist` * | Self-check before handing back |
| 8 | `## Do not` * | Hard prohibitions |
| 9 | `## Examples` | Short input → output illustration |
| 10 | `## References` | When to open each file in `references/` |

**Size budget:** keep `SKILL.md` under ~500 lines / ~5,000 words. Move depth into `references/`.

## 4. Writing style

- Imperative mood: "Validate inputs", not "You should validate inputs".
- Concrete over abstract: show the pattern in a code block rather than describing it.
- Every rule should be checkable — if a reviewer cannot tell whether it was followed, rewrite it.
- No tool-specific syntax in skills. Tool specifics belong in `adapters/`.

## 5. Flow (pipeline) format

File: `flows/<name>.flow.md`

```yaml
---
name: feature-delivery
description: End-to-end delivery of a feature from request to reviewed commit.
skillvane:
  version: 1.0.0
  stages:
    - { id: clarify,   skill: requirement-clarifier, exit: "acceptance criteria approved" }
    - { id: design,    skill: solution-designer,     exit: "contract agreed" }
    - { id: implement, skill: code-generator,        exit: "code compiles" }
  checkpoints: [clarify, design]     # stages that pause for human approval at T1/T2
  gates: [definition-of-done, security, hallucination]
---
```

The body explains hand-offs: which output of stage *n* is the input of stage *n+1*.

## 6. Lens format

File: `PROJECT.lens.md` at repo root. Sections: Identity, Stack, Architecture, Conventions, Banned,
Testing, Security & Compliance, Autonomy, Glossary. See `lenses/PROJECT.lens.md`.

## 7. Eval format

```markdown
### EVAL-<skill>-<nnn>: <title>
- **Given:** <context and lens>
- **When:** <user prompt>
- **Then (must):** <observable, checkable expectations>
- **Then (must not):** <forbidden behaviours>
- **Severity if failed:** blocker | major | minor
```

## 8. Versioning & deprecation

- Skills follow SemVer independently of SkillVane.
- To deprecate: set `maturity: deprecated`, add `> Deprecated — use <x>` as the first body line, keep for one
  minor SkillVane release, then remove and record in `CHANGELOG.md`.

## 9. Conformance levels

| Level | Requirements |
|---|---|
| **Agent Skills compatible** | `SKILL.md` with valid `name` + `description` |
| **SkillVane Basic** | + required body sections (§3) |
| **SkillVane Certified** | + full `skillvane:` block, ≥ 3 evals, passes `skill-linter` with zero errors |
