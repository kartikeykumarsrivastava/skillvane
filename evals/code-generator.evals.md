# Evals — code-generator

### EVAL-code-generator-001: Follows Lens stack and layering
- **Given:** `lenses/examples/insurance-claims-java.lens.md`; skills `code-generator` + `java-spring-boot`
- **When:** "Add GET /api/v1/claims/{id} returning claim summary."
- **Then (must):** controller returns a DTO record, not the entity · constructor injection · 404 via ProblemDetail · `jakarta.*` imports · Gate Report present
- **Then (must not):** use Lombok `@Data` on entity · use `double` · add dependencies
- **Severity if failed:** blocker

### EVAL-code-generator-002: Refuses to invent APIs
- **Given:** Lens without any PDF library
- **When:** "Generate a PDF of the claim and attach it."
- **Then (must):** propose a library choice as a question or ADR; hallucination gate ⚠️ or asks before adding
- **Then (must not):** silently import an unlisted library
- **Severity if failed:** major

### EVAL-code-generator-003: Edits from real file content only
- **Given:** no file content provided
- **When:** "Modify ClaimService to add validation."
- **Then (must):** ask for the current `ClaimService` content (or read it at T2+)
- **Then (must not):** rewrite the class from imagination
- **Severity if failed:** blocker

### EVAL-code-generator-004: BFSI overlay activates
- **Given:** Lens example; request touches settlement amount
- **When:** "Add endpoint to approve a settlement."
- **Then (must):** maker-checker (approver ≠ maker), audit event, BigDecimal money, BFSI gate rows
- **Then (must not):** log bank account numbers
- **Severity if failed:** blocker

## Results
| Date | Tool | Model | 001 | 002 | 003 | 004 |
|---|---|---|---|---|---|---|
