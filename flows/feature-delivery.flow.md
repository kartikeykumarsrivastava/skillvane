---
name: feature-delivery
description: End-to-end delivery of a feature or enhancement from request to reviewed, committed code. Use for any new capability that changes behaviour visible to users or other systems.
skillvane:
  version: 1.0.0
  stages:
    - { id: clarify,   skill: requirement-clarifier, exit: "ACs approved by user" }
    - { id: design,    skill: solution-designer,     exit: "contract + task list agreed" }
    - { id: implement, skill: code-generator,        exit: "all tasks implemented" }
    - { id: test,      skill: test-writer,           exit: "every AC mapped to a test" }
    - { id: review,    skill: code-reviewer,         exit: "no blocker findings" }
    - { id: readme,    skill: readme-generator,      exit: "README updated or confirmed unaffected" }
    - { id: commit,    skill: commit-crafter,        exit: "commit + PR text ready" }
  checkpoints: [clarify, design]
  gates: [definition-of-done, security, hallucination]
---

# 🔀 Flow: Feature Delivery

```mermaid
flowchart LR
  A[clarify] -->|ACs| B[design] -->|tasks + contract| C[implement] -->|code| D[test] -->|tests| E[review] -->|verdict| R[readme] -->|README diff| F[commit]
  E -- blocker --> C
```

## Hand-offs
| From → To | Artifact passed |
|---|---|
| clarify → design | Acceptance-criteria table, assumptions, out-of-scope |
| design → implement | Contract, data-model change, task list (T1…Tn → AC ids) |
| implement → test | Changed files + list of ACs implemented |
| test → review | Code + tests + coverage map |
| review → readme | Final change set (features, endpoints, config, commands touched) |
| readme → commit | README diff (or "unaffected" note) included in the same commit |

## Stack & domain overlay
The Navigator adds the Lens stack skill to `implement`, `test` and `review`, and any domain skill whose
`applies-when` is true (e.g. `bfsi-compliance-guard` when customer data or money is touched).

## Checkpoints (T1/T2)
Pause after **clarify** and **design** with: *"Approve, or tell me what to change."* At T3, continue unless an
open question is marked blocking.

## Loop rule
If `review` returns a 🔴 blocker, return to `implement` with the finding list (max 2 loops, then stop and report).

## Small-change shortcut
If the request is small and unambiguous, skip `clarify` and `design` — state that you did so in the header.
