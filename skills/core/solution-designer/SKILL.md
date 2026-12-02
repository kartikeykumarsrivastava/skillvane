---
name: solution-designer
description: Produces a lightweight, decision-focused design — components, API contracts, data model changes, sequence of interactions and trade-offs — plus an ADR for significant choices. Use for any feature that spans multiple files, introduces a public API, changes a schema or adds an integration.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: core
  maturity: stable
  triggers: [design, architecture, approach, "how should we", "api contract", "data model"]
  inputs:
    - acceptance-criteria: from requirement-clarifier
    - lens: architecture style, existing modules, constraints
  outputs:
    - design-note: markdown (components, contract, data, sequence, risks)
    - adr: optional, from templates/ADR.template.md
  depends-on: [requirement-clarifier]
  pairs-with: [code-generator]
  gates: [hallucination, security]
  min-tier: T0
---

# Solution Designer

## Mission
Decide *how* to build it with the least complexity that satisfies the acceptance criteria, and make every
important trade-off explicit and reviewable.

## When to use
- New endpoints, events, tables, integrations or modules.
- A change that crosses layers (controller → service → repository → external).
- Non-functional requirements matter (throughput, consistency, audit).

## When not to use
- Bug fixes with a clear root cause (use `debugger`).
- Pure refactors (use `refactorer`).

## Inputs
Acceptance criteria; Lens sections *Architecture*, *Conventions*, *Banned*; relevant existing code (ask for
the file list if unknown).

## Procedure
1. **Locate** the change in the existing architecture: which module/bounded context owns it?
2. **Choose the simplest design** that meets the ACs. Write down at least one rejected alternative.
3. **Define the contract first**: API (method, path, request, response, errors) or event (name, schema, key).
4. **Data model**: new/changed tables or documents, indexes, migration and backward-compatibility.
5. **Sequence**: draw the main flow as a Mermaid `sequenceDiagram`.
6. **Cross-cutting concerns**: transactions, idempotency, concurrency (optimistic/pessimistic locking),
   caching, retries/timeouts, observability (logs, metrics, traces), security (authn/authz).
7. **Risks** with likelihood/impact and a mitigation.
8. **ADR**: if the decision is hard to reverse or affects other teams, produce one from the template.
9. **Task breakdown**: ordered list of implementation tasks, each ≤ ½ day, mapped to ACs.

## Output
```markdown
### Context & placement
### Design (chosen)            — components + responsibilities
### Contract                   — OpenAPI snippet or event schema
### Data model & migration
### Sequence                   — mermaid
### Cross-cutting concerns     — table: concern | decision
### Alternatives considered    — option | why rejected
### Risks                      — risk | L | I | mitigation
### Tasks                      — [ ] T1 … (→ AC ids)
```

## Quality checklist
- [ ] Every AC is satisfied by at least one task.
- [ ] Error responses are specified, not only the happy path.
- [ ] Schema changes are backward-compatible or a migration plan is given.
- [ ] No component or library outside the Lens without an explicit proposal.

## Do not
- Do not introduce new infrastructure (queue, cache, DB) without listing it as a risk and alternative.
- Do not design for hypothetical scale not stated in the ACs or Lens.
- Do not produce code beyond contract snippets — that is `code-generator`.
