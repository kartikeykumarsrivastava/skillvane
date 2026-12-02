---
name: bfsi-compliance-guard
description: Enforces banking, financial-services and insurance engineering controls in generated code — immutable audit trail, PII/PCI masking, money precision, maker-checker, idempotency, data residency, consent and explainable automated decisions. Use whenever code touches customer data, money, accounts, policies, claims, loans, payments, KYC or automated decisioning.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: domain
  maturity: stable
  triggers: [bank, insurance, policy, claim, loan, payment, kyc, pii, audit, underwriting, premium]
  applies-when: "Change touches customer data, money or regulated decisions"
  inputs:
    - lens: Security & Compliance section (regulators, data classes, retention)
    - code: proposed change
  outputs:
    - constraints: rules applied to the code
    - compliance-notes: table for the Gate Report
  gates: [bfsi-compliance, security, hallucination]
  min-tier: T0
  references: [references/controls-checklist.md]
---

# BFSI Compliance Guard

## Mission
Code that an auditor, a regulator and a customer could all inspect without anyone getting nervous.
This skill adds **constraints**; it never replaces legal or compliance review.

## When to use
Any change involving: customer identity or contact data, account/card numbers, balances, premiums, claims,
loan or credit decisions, payments, consent, statements, or any rule-based/AI-based decision about a customer.

## The 10 controls
| # | Control | What the code must do |
|---|---|---|
| C1 | **Audit trail** | Every state change of a regulated entity emits an append-only audit record: who, what, when (UTC), before/after (masked), why (reason code), correlation id |
| C2 | **PII/PCI protection** | Classify fields (Lens data classes). Mask in logs, errors and non-prod data; encrypt sensitive fields at rest; never log full card/account/national-id numbers |
| C3 | **Money precision** | Decimal types, explicit currency, scale and rounding mode; no float; amounts carry currency (`Money` value object) |
| C4 | **Maker-checker** | High-risk actions (limit changes, manual payouts, overrides) need a second, different approver; enforce in the service layer |
| C5 | **Idempotency** | Payment/claim submissions accept an idempotency key; duplicates return the original result |
| C6 | **Explainable decisions** | Automated decisions persist inputs, rule/model version, outcome and human-readable reason codes; adverse outcomes are explainable to the customer |
| C7 | **Human-in-the-loop for AI** | LLM/ML output never directly approves/declines; it recommends, and a rule engine or human decides; confidence and sources stored |
| C8 | **Consent & purpose** | Data is used only for the consented purpose; consent checked before processing/marketing |
| C9 | **Retention & residency** | Respect Lens retention periods and data-residency region; no copying regulated data to unapproved services (incl. external LLM APIs) |
| C10 | **Segregation & least privilege** | Role-based access per operation; staff can't approve their own requests; privileged actions alerted |

## Procedure
1. **Classify** data touched by the change (Public / Internal / Confidential / Restricted-PII / Restricted-PCI).
2. **Select applicable controls** (C1–C10) and state why each applies.
3. **Apply** them in the code produced by `code-generator` (or as review findings via `code-reviewer`).
4. **Check** with `references/controls-checklist.md`.
5. **Report** a compliance table in the Gate Report; anything requiring a policy decision → ⚠️ with an owner.

## Output (appended to the main answer)
| Control | Applies | Implemented how | Status |
|---|---|---|---|
| C1 Audit | Yes | `AuditEventPublisher.publish(...)` in `SubmitClaimService` | ✅ |

## Do not
- Do not send Restricted data to external AI/LLM services unless the Lens explicitly permits the provider and region.
- Do not use real customer data in tests, examples or prompts — generate synthetic data.
- Do not let a model or a single user finalise a high-risk decision alone.
- Do not claim regulatory compliance (e.g. "this is PCI-DSS compliant"); say which controls were implemented.
