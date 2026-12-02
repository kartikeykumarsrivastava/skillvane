---
name: project-lens
description: Project context every SkillVane skill reads before designing or writing code. Copy to your repository root and fill in.
skillvane:
  lens-version: 1.0.0
---

# 🔍 PROJECT Lens — <Project name>

> Fill every `<…>`. Delete rows that don't apply. Keep under ~150 lines — this is read on most requests.

## 1. Identity
| Field | Value |
|---|---|
| Product / service | `<name>` — `<one-line purpose>` |
| Domain | `<e.g. motor insurance claims>` |
| Owners | `<team>` |
| Repository type | `<monolith / microservice / library / monorepo>` |

## 2. Stack
| Concern | Choice (with version) |
|---|---|
| Language | `<Java 21 / Python 3.12 / TypeScript 5.x>` |
| Framework | `<Spring Boot 3.3 / FastAPI 0.11x / React 18>` |
| Build | `<Maven / Gradle / uv / pnpm>` |
| Persistence | `<PostgreSQL 16 via JPA (Hibernate) / Oracle via EclipseLink>` |
| Messaging | `<Kafka / RabbitMQ / none>` |
| Cloud / runtime | `<AWS ECS / Kubernetes>` |
| Test | `<JUnit 5, AssertJ, Mockito, Testcontainers / pytest>` |
| Lint / format | `<Spotless + google-java-format / ruff>` |

**Approved libraries:** `<list>`
**Stack skills to activate:** `<java-spring-boot>` · **Domain skills:** `<bfsi-compliance-guard>`

## 3. Architecture
- Style: `<hexagonal / layered / modular monolith>`
- Module map: `<module → responsibility>`
- Integration rules: `<sync REST between services only via gateway; async via events>`

## 4. Conventions
- Naming: `<…>`
- Error format: `<RFC 9457 Problem Details>`
- API versioning: `<path /api/v1>`
- Logging: `<structured, key=value, no PII>`
- Commit style: `<Conventional Commits; scope = module>`

## 5. Banned 🚫
- `<Lombok @Data on entities>` · `<field injection>` · `<H2 for integration tests>` · `<new dependencies without ADR>`

## 6. Testing
- Pyramid: `<70% unit / 25% integration / 5% e2e>`
- Coverage floor: `<80% lines on changed code>`
- Commands: `<./mvnw verify>`

## 7. Security & Compliance
- Data classes: `<PII fields: name, email, phone, PAN, policyNumber>`
- Regulations in scope: `<e.g. IRDAI, RBI, GDPR, PCI-DSS — as applicable>`
- External AI services allowed: `<none / provider + region>`
- Retention: `<…>`

## 8. Autonomy
- Default tier: `<T1>`
- Never without asking: `<schema migrations, dependency changes, CI edits>`

## 9. README standard
- License: `<Apache-2.0 / proprietary>` · Maintainers line: `<team + channel>`
- Extra README sections required: `<Compliance & Data Handling / Events / Models & Prompts>`
- Badges allowed: `<CI, license, coverage>`

## 10. Glossary
| Term | Meaning |
|---|---|
| `<FNOL>` | `<First Notice of Loss>` |
