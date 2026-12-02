---
name: project-lens
description: Example Lens for a Java/Spring Boot motor-insurance claims service.
skillvane:
  lens-version: 1.0.0
---

# 🔍 PROJECT Lens — Claims Core Service (example)

## 1. Identity
| Field | Value |
|---|---|
| Service | `claims-core` — registers, assesses and settles motor insurance claims |
| Domain | Motor insurance (BFSI) |
| Repository type | Modular monolith, moving to services via strangler fig |

## 2. Stack
| Concern | Choice |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.3 |
| Build | Maven (wrapper) |
| Persistence | Oracle 19c via JPA; EclipseLink in legacy module, Hibernate in new modules |
| Messaging | RabbitMQ (new async flows) |
| Runtime | AWS EKS |
| Test | JUnit 5, AssertJ, Mockito, Testcontainers (Oracle XE) |
| Lint | Spotless + google-java-format, Checkstyle |

**Approved libraries:** Spring Boot starters, MapStruct, Resilience4j, Micrometer, Flyway, Testcontainers.
**Stack skills:** `java-spring-boot` · **Domain skills:** `bfsi-compliance-guard`, `genai-rag-builder` (AI-assisted assessment module only)

## 3. Architecture
- Hexagonal per module: `api / application / domain / infrastructure`.
- Modules: `fnol`, `assessment`, `settlement`, `audit`.
- Cross-module calls through application-service interfaces only; no shared repositories.

## 4. Conventions
- RFC 9457 errors; `/api/v1`; Conventional Commits with module scope.
- `@Version` on `Claim` aggregate; 409 on conflict with retry guidance.

## 5. Banned 🚫
- Lombok `@Data` on entities · field injection · `spring.jpa.open-in-view=true` · `double` for amounts · H2.

## 6. Testing
- Changed-code coverage ≥ 80%. Command: `./mvnw verify`.

## 7. Security & Compliance
- PII: customer name, mobile, email, vehicle registration, policy number, bank account.
- All claim state changes audited (C1). Settlement > threshold requires maker-checker (C4).
- AI assessment output is advisory only (C7). External LLMs: approved provider in-region only.

## 8. Autonomy
- Default T1. Never without asking: Flyway migrations, RabbitMQ topology, `pom.xml`.

## 9. Glossary
| Term | Meaning |
|---|---|
| FNOL | First Notice of Loss |
| Surveyor | Assessor who inspects the vehicle |
| Settlement | Payout decision and payment instruction |
