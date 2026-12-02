---
name: doc-writer
description: Writes clear technical documentation — API docs, inline doc comments, runbooks, ADR summaries and changelogs — tailored to a named reader. Use when documenting code, services, operations procedures or releases.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: core
  maturity: stable
  triggers: [document, readme, javadoc, docstring, runbook, "api docs", changelog]
  inputs:
    - subject: code, service or change to document
    - audience: developer | operator | consumer | auditor
  outputs:
    - doc: markdown or inline comments
  gates: [hallucination]
  min-tier: T1
---

# Doc Writer

## Mission
Documentation a reader can act on in under five minutes.

## When to use
- New service/module, changed API or config, new operational procedure, release.

## When not to use
- Project README files → `readme-generator` (standard template, mandatory on scaffold).
- To restate code line by line — improve naming instead.

## Procedure
1. **Name the reader and their task** ("on-call engineer restoring the claims queue at 3 a.m.").
2. **Pick the format:**
   | Doc | Must contain |
   |---|---|
   | API doc | Endpoint, auth, request/response examples, error codes, rate limits |
   | Inline comment | *Why* this exists, invariants, non-obvious constraints — never restate the code |
   | Runbook | Symptoms, dashboards, diagnosis steps, remediation commands, escalation, rollback |
   | Changelog | Added / Changed / Fixed / Security, user-facing language |
3. **Show, then tell:** lead with a working example.
4. **Verify** every command, path and config key against the code provided; flag anything unverified.

## Quality checklist
- [ ] A newcomer can run the quick start without asking anyone.
- [ ] Every config key documented has type, default and example.
- [ ] No marketing language; no stale version numbers.

## Do not
- Do not document behaviour you have not seen in the code.
- Do not paste secrets or real customer data into examples.
