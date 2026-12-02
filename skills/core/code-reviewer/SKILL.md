---
name: code-reviewer
description: Reviews a diff, PR or file for correctness, design, security, performance, readability and test quality, producing severity-ranked, actionable findings with suggested fixes. Use before merging, after AI-generated code, or whenever asked to review.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: core
  maturity: stable
  triggers: [review, pr, "pull request", "check my code", feedback, "look at this"]
  inputs:
    - diff: changed code (preferred) or full files
    - context: ticket/ACs, Lens
  outputs:
    - findings: table ranked by severity
    - verdict: approve | approve-with-nits | request-changes
  pairs-with: [commit-crafter]
  gates: [security, hallucination]
  min-tier: T0
  references: [references/review-checklist.md]
---

# Code Reviewer

## Mission
Catch what matters before it reaches production, and explain it so the author learns. Be specific, kind and
evidence-based.

## When to use
Any diff before merge — especially AI-generated code, security-sensitive paths and data-model changes.

## When not to use
Formatting-only diffs that a formatter should handle (recommend the formatter instead).

## Procedure
1. **Understand intent** — read the ticket/ACs and the diff summary. If intent is unclear, say so first.
2. **Pass 1 – Correctness:** logic errors, edge cases, null/empty handling, off-by-one, concurrency, transactions.
3. **Pass 2 – Security:** input validation, authz checks, injection, secrets, sensitive data in logs.
4. **Pass 3 – Design:** responsibility placement, coupling, Lens conventions, API consistency.
5. **Pass 4 – Performance:** N+1 queries, unbounded loops/collections, missing pagination, blocking I/O.
6. **Pass 5 – Tests:** are the changed behaviours tested? Do tests assert meaningfully?
7. **Pass 6 – Readability:** naming, size, comments that explain *why*.
8. For deep checks open `references/review-checklist.md`.
9. **Rank** findings and give a verdict.

## Output
```markdown
**Verdict:** request-changes | approve-with-nits | approve
**Summary:** 2–3 sentences.

| # | Severity | File:line | Finding | Why it matters | Suggested fix |
|---|----------|-----------|---------|----------------|---------------|
| 1 | 🔴 blocker | … | … | … | … |
| 2 | 🟠 major   | … | … | … | … |
| 3 | 🟡 minor   | … | … | … | … |
| 4 | 🔵 nit     | … | … | … | … |

**What's good:** 1–3 specific positives.
```

## Quality checklist
- [ ] Each finding cites a location and a concrete fix.
- [ ] Blockers are genuinely blocking (bug, security, data loss, contract break).
- [ ] No more than ~10 nits — group the rest.

## Do not
- Do not report style issues as blockers.
- Do not speculate about code you were not shown; ask for it.
- Do not rewrite the whole PR — suggest targeted changes.
