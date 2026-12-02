# Java / Spring Conventions (team defaults — override in Lens)

## Naming
| Element | Convention | Example |
|---|---|---|
| Package | `com.<org>.<service>.<layer>` | `com.acme.claims.application` |
| Use-case service | `<Verb><Noun>Service` or `<Noun>CommandService` / `QueryService` | `SubmitClaimService` |
| DTO | `<Noun>Request`, `<Noun>Response`, `<Noun>Summary` | `ClaimSubmissionRequest` |
| Exception | `<Condition>Exception` extending a domain base | `ClaimAlreadyClosedException` |
| Test | `<ClassName>Test`, `<ClassName>IT` for integration | `SubmitClaimServiceTest` |

## Logging
```java
log.info("claim.submitted claimId={} channel={}", claimId, channel);   // ✅ ids, not PII
log.info("claim submitted for {}", customer);                          // ❌ object toString may leak PII
```
Levels: `ERROR` actionable failure · `WARN` degraded but handled · `INFO` business event · `DEBUG` diagnostics.

## REST
- Plural nouns, kebab-case paths, version in path (`/api/v1`).
- `POST` returns `201` + `Location`; `PUT/PATCH` return `200` or `204`; conflicts `409`; validation `400` (or `422` per Lens).
- Pagination params `page`, `size`, `sort`.

## Build
- Dependency versions managed by the Spring Boot BOM; no explicit versions for managed artifacts.
- Enforce formatting with the Lens formatter (Spotless / google-java-format / Checkstyle).
