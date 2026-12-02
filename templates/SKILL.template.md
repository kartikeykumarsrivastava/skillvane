---
name: <kebab-case-name>
description: <Verb>s <object> <qualifier>. Use when <situation 1>, <situation 2> or <situation 3>.
license: Apache-2.0
skillvane:
  version: 0.1.0
  group: <core | stacks | domain | meta | custom>
  maturity: experimental
  triggers: [<phrase>, <phrase>]
  applies-when: "<optional natural-language condition>"
  inputs:
    - <name>: <what and where from>
  outputs:
    - <name>: <format>
  depends-on: []
  pairs-with: []
  gates: [definition-of-done, hallucination]
  min-tier: T1
  references: []
---

# <Human Title>

## Mission
<One paragraph: the outcome this skill guarantees.>

## When to use
- <situation>

## When not to use
- <situation> → use `<other-skill>`

## Inputs
1. <input> — ask for it if missing: "<question>"

## Procedure
1. <Imperative, verifiable step>
2. <…>

## Output
```markdown
<exact structure of the answer>
```

## Quality checklist
- [ ] <checkable item>

## Do not
- Do not <hard rule>.

## Examples
**Input:** <…>
**Output (excerpt):** <…>

## References
- `references/<file>.md` — open when <condition>.
