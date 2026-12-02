---
name: greenfield-service
description: Creates a new service or module from scratch — requirements, architecture and ADRs, scaffold, first vertical slice, tests, security hardening and documentation. Use when starting a new microservice, library or bounded context.
skillvane:
  version: 1.0.0
  stages:
    - { id: clarify,   skill: requirement-clarifier, exit: "scope + NFRs agreed" }
    - { id: design,    skill: solution-designer,     exit: "architecture + ADRs approved" }
    - { id: scaffold,  skill: code-generator,        exit: "build, health check, CI skeleton" }
    - { id: slice,     skill: code-generator,        exit: "first end-to-end use-case" }
    - { id: test,      skill: test-writer,           exit: "pyramid in place" }
    - { id: secure,    skill: security-auditor,      exit: "no High/Critical findings" }
    - { id: readme,    skill: readme-generator,      exit: "standard README.md passes report" }
    - { id: document,  skill: doc-writer,            exit: "runbook + API docs, linked from README" }
  checkpoints: [clarify, design, scaffold]
  gates: [definition-of-done, security, hallucination]
---

# 🔀 Flow: Greenfield Service

## Scaffold must include
- Build file with only Lens-approved dependencies · health/readiness endpoints · structured logging + trace ids
- Config via environment/secret manager · Dockerfile (non-root user) · CI pipeline: build, test, lint, security scan
- `PROJECT.lens.md` for the new service (inherit org Lens, override specifics)
- A first `README.md` from `readme-generator` (refreshed again at the `readme` stage) and `.env.example`

## Walking skeleton first
Deliver one thin use-case through every layer (API → service → DB → event) before adding breadth.
