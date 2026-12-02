# 📇 SkillVane Skill Registry

> The Navigator reads **only this file** at session start. Keep each description to one or two sentences:
> *what the skill does* + *when to use it*. Full instructions live in each `SKILL.md`.

**Spec:** skillvane/1.0 · **Skills:** 18 · **Flows:** 4 · **Gates:** 4

---

## Core skills — `skills/core/`

| Skill | Description | Triggers | Maturity |
|---|---|---|---|
| [`requirement-clarifier`](skills/core/requirement-clarifier/SKILL.md) | Turns a vague request or ticket into testable acceptance criteria and open questions. Use before designing or coding anything non-trivial. | "story", "ticket", "requirement", "what should", "acceptance criteria" | stable |
| [`solution-designer`](skills/core/solution-designer/SKILL.md) | Produces a lightweight design: components, contracts, data model, trade-offs, ADR. Use for features touching more than one file or any public API. | "design", "architecture", "approach", "how should we", "API contract" | stable |
| [`code-generator`](skills/core/code-generator/SKILL.md) | Writes production-grade code from a clear spec, following the Lens and stack skill. Use for implementing functions, classes, endpoints or modules. | "implement", "write code", "create", "add endpoint", "build" | stable |
| [`test-writer`](skills/core/test-writer/SKILL.md) | Writes unit, integration and contract tests with meaningful cases and edge cases. Use after code generation or to raise coverage. | "test", "unit test", "coverage", "TDD", "mock" | stable |
| [`code-reviewer`](skills/core/code-reviewer/SKILL.md) | Reviews a diff or file for correctness, design, security, performance and readability with severity-ranked findings. Use before merge or on request. | "review", "PR", "check my code", "feedback" | stable |
| [`refactorer`](skills/core/refactorer/SKILL.md) | Improves structure without changing behaviour, in small safe steps guarded by tests. Use for code smells, duplication, long methods, legacy cleanup. | "refactor", "clean up", "simplify", "code smell", "extract" | stable |
| [`debugger`](skills/core/debugger/SKILL.md) | Root-causes bugs from errors, stack traces and symptoms using a hypothesis-driven method, then proposes a minimal fix and a regression test. | "bug", "error", "exception", "stack trace", "not working", "RCA" | stable |
| [`doc-writer`](skills/core/doc-writer/SKILL.md) | Writes API docs, inline docs, runbooks and changelogs aimed at a named reader. | "document", "javadoc", "docstring", "runbook" | stable |
| [`readme-generator`](skills/core/readme-generator/SKILL.md) | Generates and maintains a standard, project-specific README.md from verified facts whenever a project/module is created or a change affects documented behaviour. | "readme", "new project", "scaffold", "getting started", "/vane readme" | stable |
| [`commit-crafter`](skills/core/commit-crafter/SKILL.md) | Writes Conventional Commit messages and PR descriptions from a diff. | "commit message", "PR description", "changelog entry" | stable |
| [`security-auditor`](skills/core/security-auditor/SKILL.md) | Audits code against OWASP Top 10 / ASVS essentials, secrets, dependency and config risks. Use for any auth, input handling, crypto or data exposure work. | "security", "vulnerability", "OWASP", "auth", "injection", "secret" | stable |

## Stack skills — `skills/stacks/`

| Skill | Description | Applies when Lens stack contains | Maturity |
|---|---|---|---|
| [`java-spring-boot`](skills/stacks/java-spring-boot/SKILL.md) | Idiomatic Java 17+/21 and Spring Boot 3.x: layering, validation, transactions, JPA, error handling, observability. | `java`, `spring` | stable |
| [`python-fastapi`](skills/stacks/python-fastapi/SKILL.md) | Typed Python 3.11+ services with FastAPI, Pydantic v2, async I/O, dependency injection and pytest. | `python`, `fastapi` | stable |
| [`react-typescript`](skills/stacks/react-typescript/SKILL.md) | React 18+ with strict TypeScript: components, hooks, state, accessibility, testing with Testing Library. | `react`, `typescript` | beta |

## Domain skills — `skills/domain/`

| Skill | Description | Applies when | Maturity |
|---|---|---|---|
| [`bfsi-compliance-guard`](skills/domain/bfsi-compliance-guard/SKILL.md) | Enforces banking/insurance controls in code: audit trail, PII masking, maker-checker, money precision, idempotency, explainable decisions. | Code touches customer data, money, policies, claims, loans, payments or decisions | stable |
| [`genai-rag-builder`](skills/domain/genai-rag-builder/SKILL.md) | Builds LLM/RAG features: chunking, embeddings, retrieval, prompts, guardrails, evaluation and cost controls. | Code calls an LLM, vector store or agent framework | beta |

## Meta skills — `skills/meta/`

| Skill | Description | Triggers | Maturity |
|---|---|---|---|
| [`skill-forge`](skills/meta/skill-forge/SKILL.md) | Interviews the user and writes a new SkillVane skill that passes the linter. | "/vane forge", "create a skill", "new skill" | stable |
| [`skill-linter`](skills/meta/skill-linter/SKILL.md) | Validates a skill against SPEC.md and reports errors, warnings and fixes. | "/vane lint", "validate skill" | stable |

---

## Flows — `flows/`

| Flow | Pipeline | Use for |
|---|---|---|
| [`feature-delivery`](flows/feature-delivery.flow.md) | clarify → design → implement → test → review → commit | Any new feature or enhancement |
| [`bug-fix`](flows/bug-fix.flow.md) | debug → test (failing) → implement fix → test (green) → review → commit | Defects and production incidents |
| [`legacy-modernization`](flows/legacy-modernization.flow.md) | characterise → test harness → refactor → redesign → migrate → document | Monolith decomposition, framework upgrades |
| [`greenfield-service`](flows/greenfield-service.flow.md) | clarify → design + ADR → scaffold → implement → test → secure → document | New microservice or module from scratch |

## Gates — `gates/`

| Gate | Checks | Mandatory |
|---|---|---|
| [`definition-of-done`](gates/definition-of-done.md) | Compiles, tests, lens conventions, docs, standard README, no TODO left behind | Always for code |
| [`security`](gates/security.md) | Secrets, input validation, authz, injection, logging of sensitive data | Always for code |
| [`hallucination`](gates/hallucination.md) | Every API, library, version and config key is verified or flagged | Always |
| [`bfsi-compliance`](gates/bfsi-compliance.md) | Audit, PII, money, maker-checker, explainability | When `bfsi-compliance-guard` is active |
