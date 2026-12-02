---
name: <flow-name>
description: <What end-to-end outcome>. Use for <situations>.
skillvane:
  version: 0.1.0
  stages:
    - { id: <stage>, skill: <skill-name>, exit: "<exit criterion>" }
  checkpoints: [<stage ids that pause for approval>]
  gates: [definition-of-done, security, hallucination]
---

# 🔀 Flow: <Title>

```mermaid
flowchart LR
  A[<stage>] --> B[<stage>]
```

## Hand-offs
| From → To | Artifact passed |
|---|---|

## Loop / failure rules
- <…>
