---
name: legacy-modernization
description: Safely evolves legacy or monolithic code — characterise behaviour, build a test harness, refactor seams, redesign target architecture, migrate incrementally (strangler fig) and document. Use for monolith decomposition, framework upgrades, sync-to-async redesigns and large clean-ups.
skillvane:
  version: 1.0.0
  stages:
    - { id: characterise, skill: requirement-clarifier, exit: "current behaviour documented" }
    - { id: harness,      skill: test-writer,           exit: "characterisation tests green" }
    - { id: seams,        skill: refactorer,            exit: "seams/interfaces extracted" }
    - { id: target,       skill: solution-designer,     exit: "target design + ADR approved" }
    - { id: migrate,      skill: code-generator,        exit: "slice migrated behind flag" }
    - { id: readme,       skill: readme-generator,      exit: "README reflects new architecture/commands" }
    - { id: document,     skill: doc-writer,            exit: "runbook + migration notes" }
  checkpoints: [characterise, target]
  gates: [definition-of-done, security, hallucination]
---

# 🔀 Flow: Legacy Modernization

## Principles
- **Never big-bang.** Migrate one vertical slice at a time behind a feature flag or routing rule.
- **Behaviour first.** Characterisation tests capture what the system *does*, including quirks.
- **Expand → migrate → contract** for every data or API change.
- **Measure before and after** (latency, error rate, lock conflicts, throughput).

## Slice loop
```
pick slice → seams → target design for slice → implement new path → dual-run/compare → switch → remove old path
```

## Typical targets
| Problem in legacy | Candidate target pattern |
|---|---|
| Lock contention / OptimisticLockException storms on hot aggregates | Shorter transactions, aggregate redesign, async command queue with single-writer per key, retry with backoff |
| Long synchronous chains | Event-driven with transactional outbox |
| Shared database across modules | Module-owned schemas → anti-corruption layer → separate services |
| Framework end-of-life | Upgrade path via compatibility layer, one module at a time |

Every significant choice produces an ADR.
