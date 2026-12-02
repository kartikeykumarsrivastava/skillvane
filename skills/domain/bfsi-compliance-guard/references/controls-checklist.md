# BFSI Controls Checklist

## Audit (C1)
- [ ] Audit write is in the same transaction as the business change, or via a transactional outbox
- [ ] Audit store is append-only (no update/delete permissions for the app user)
- [ ] Actor = authenticated principal id (not a free-text name); system actions use a service identity
- [ ] Reason codes come from an enumerated list

## PII / PCI (C2)
- [ ] Masking helpers used: `XXXX-XXXX-XXXX-1234`, `j***@mail.com`, `+91-XXXXXX4321`
- [ ] `toString()` of entities/DTOs excludes sensitive fields
- [ ] Exceptions don't embed sensitive values in messages
- [ ] Search by sensitive field uses a hash/tokenised column

## Money (C3)
- [ ] `Money(amount: Decimal, currency: ISO-4217)` value object
- [ ] Rounding mode documented (e.g. HALF_EVEN for banking, per Lens)
- [ ] Sums done in minor units or same scale; no mixed-currency arithmetic

## Maker-checker (C4)
- [ ] Request state machine: `PENDING_APPROVAL → APPROVED | REJECTED`
- [ ] `approver != maker` enforced server-side
- [ ] Approval expiry

## Idempotency (C5)
- [ ] `Idempotency-Key` header persisted with request hash and response
- [ ] Same key + different payload → 422/409

## Decisions & AI (C6, C7)
- [ ] Decision record: inputs snapshot, rule-set/model id + version, score, outcome, reason codes, timestamp
- [ ] LLM prompts/responses stored (masked) with model id for traceability
- [ ] Human override captured with justification

## Data governance (C8–C10)
- [ ] Consent checked before processing for secondary purpose
- [ ] Retention job or TTL per data class
- [ ] Region of storage/processing matches Lens residency
- [ ] RBAC annotations / policies on every endpoint
