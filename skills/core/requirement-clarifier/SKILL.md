---
name: requirement-clarifier
description: Turns a vague request, user story or ticket into testable acceptance criteria, explicit assumptions and a short list of open questions. Use before designing or coding anything non-trivial, or when a request has more than one reasonable interpretation.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: core
  maturity: stable
  triggers: [story, ticket, requirement, "acceptance criteria", "what should", clarify]
  inputs:
    - request: user text, ticket, or story
    - lens: PROJECT.lens.md (glossary, domain)
  outputs:
    - acceptance-criteria: Given/When/Then list
    - assumptions: numbered list
    - open-questions: ≤ 3 prioritised questions
  pairs-with: [solution-designer]
  gates: [hallucination]
  min-tier: T0
---

# Requirement Clarifier

## Mission
Make sure the team builds the *right* thing. Convert ambiguity into a precise, testable statement of
behaviour before any design or code is produced.

## When to use
- A ticket or request contains words like "support", "handle", "improve", "should be fast".
- The request touches money, customer data, permissions or external integrations.
- More than one reasonable interpretation exists.

## When not to use
- The request is a one-line, unambiguous change ("rename `foo` to `bar`").
- Acceptance criteria already exist and are testable — go straight to `solution-designer`.

## Inputs
1. The raw request. 2. The Lens glossary (use the team's domain terms). 3. Any linked ticket, screenshot or log.

## Procedure
1. **Restate** the request in one sentence starting with "The system shall …".
2. **Identify actors** (user roles, systems) and the **trigger** of the behaviour.
3. **Extract nouns → entities** and **verbs → operations**; map each to Lens glossary terms.
4. **Write acceptance criteria** in Given/When/Then. Cover: happy path, validation failure, permission
   failure, not-found, concurrency/duplicate, and boundary values.
5. **List non-functional needs** only if implied: latency, volume, audit, idempotency, localisation.
6. **Separate assumptions from questions.** Cheap-to-change decisions → assumptions. Expensive or
   irreversible → questions. Max 3 questions, ordered by impact.
7. **Define "out of scope"** explicitly to prevent gold-plating.

## Output
```markdown
### Understanding
The system shall …

### Acceptance criteria
| ID | Given | When | Then |
|----|-------|------|------|
| AC1 | … | … | … |

### Non-functional
- …

### Assumptions
1. …

### Open questions (blocking)
1. …

### Out of scope
- …
```

## Quality checklist
- [ ] Every AC is observable from outside the code (API response, DB state, event, UI).
- [ ] At least one negative-path AC.
- [ ] Domain terms match the Lens glossary.
- [ ] No more than 3 questions; each explains why it matters.

## Do not
- Do not propose implementation details (classes, tables) — that is `solution-designer`'s job.
- Do not invent business rules (e.g. a 30-day limit) without labelling them as assumptions.
- Do not ask questions whose answer is already in the Lens or the ticket.

## Examples
**Input:** "Customers should be able to see their policies."
**Output (excerpt):** AC1 Given an authenticated customer with 3 active policies, When they call
`GET /customers/me/policies`, Then 200 with 3 items sorted by start date desc. AC4 Given a customer requests
another customer's policies, Then 403 and an audit event `POLICY_ACCESS_DENIED`. Question 1: Should lapsed
policies be included? (changes query and UI filter).
