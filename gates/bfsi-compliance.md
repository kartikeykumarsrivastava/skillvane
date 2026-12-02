---
name: bfsi-compliance
description: Domain gate activated with bfsi-compliance-guard.
---

# 🚦 Gate: BFSI Compliance

For each control C1–C10 in `skills/domain/bfsi-compliance-guard/SKILL.md`, report:

| Control | Applies? | Implemented where | Status |
|---|---|---|---|

Rules:
- Any Restricted data sent to an unapproved external service → ❌.
- Any automated adverse decision without reason codes → ❌.
- Any control that needs a policy decision (retention period, approver role) → ⚠️ with a named owner role.
- This gate records engineering controls; it is not a legal compliance sign-off.
