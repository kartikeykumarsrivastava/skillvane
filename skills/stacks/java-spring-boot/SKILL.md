---
name: java-spring-boot
description: Defines how to write idiomatic, production-ready Java 17+/21 and Spring Boot 3.x code — layering, DTOs and validation, transactions and JPA, error handling with Problem Details, configuration, resilience, observability and testing. Use whenever the Lens stack contains Java or Spring and code is being written, reviewed or refactored.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: stacks
  maturity: stable
  triggers: [java, spring, "spring boot", jpa, hibernate, eclipselink, maven, gradle]
  applies-when: "Lens stack contains java or spring"
  inputs:
    - lens: Java version, Spring Boot version, build tool, persistence provider
  outputs:
    - guidance: applied to code produced by core skills
  pairs-with: [code-generator, test-writer, code-reviewer]
  gates: [definition-of-done, security, hallucination]
  min-tier: T1
  references: [references/conventions.md]
---

# Java · Spring Boot

## Mission
Make every line of Java look like it was written by the team's best Spring engineer.

## Layering (default — Lens may override)
```
api/         @RestController, request/response DTOs, mappers   → no business logic
application/ @Service use-cases, @Transactional boundaries       → orchestrates domain
domain/      entities, value objects, domain services, events   → no Spring annotations ideally
infrastructure/ repositories, clients, messaging, config         → adapters
```

## Rules
1. **Constructor injection only** (final fields). No field `@Autowired`.
2. **DTOs at the edge.** Never expose JPA entities from controllers. Use Java `record`s for DTOs.
3. **Validate at the edge** with Jakarta Validation (`@Valid`, `@NotNull`, `@Size`…); validate invariants again
   in the domain.
4. **Transactions** on application-service methods; `readOnly = true` for queries. No remote calls inside a
   transaction unless justified.
5. **Errors:** domain exceptions → `@RestControllerAdvice` → RFC 9457 `ProblemDetail`. Never return stack traces.
6. **Persistence:** avoid N+1 (fetch joins/entity graphs/projections); paginate with `Pageable`; use
   `@Version` for optimistic locking on contended aggregates and translate conflicts to HTTP 409.
7. **Money:** `BigDecimal` with explicit scale and `RoundingMode`; never `double`.
8. **Time:** inject `java.time.Clock`; store instants in UTC.
9. **Config:** `@ConfigurationProperties` records with validation; no `@Value` sprawl; no secrets in `application.yml`.
10. **Resilience:** timeouts on every HTTP client; retries only for idempotent calls.
11. **Observability:** SLF4J with structured key-values; propagate trace ids; Micrometer metrics for business events.
12. **Null-safety:** return `Optional` from finders, never `null` collections.
13. **Modern Java:** records, sealed interfaces for closed hierarchies, pattern matching `switch`, text blocks —
    only if the Lens Java version supports them.

## Canonical snippets
```java
@RestController
@RequestMapping("/api/v1/policies")
@RequiredArgsConstructor // only if Lombok is allowed by the Lens; otherwise write the constructor
class PolicyController {
    private final PolicyQueryService service;

    @GetMapping
    Page<PolicySummary> list(@AuthenticationPrincipal CustomerPrincipal me, Pageable page) {
        return service.activePoliciesFor(me.customerId(), page);
    }
}
```
```java
@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(PolicyNotFoundException.class)
    ProblemDetail notFound(PolicyNotFoundException ex) {
        var pd = ProblemDetail.forStatus(HttpStatus.NOT_FOUND);
        pd.setTitle("Policy not found");
        pd.setDetail(ex.getMessage());
        return pd;
    }
}
```

## Testing
- Unit: JUnit 5 + AssertJ + Mockito. - Web slice: `@WebMvcTest`. - Persistence: `@DataJpaTest` with
  Testcontainers for the real DB engine (avoid H2 when SQL dialect matters). - Full: `@SpringBootTest` sparingly.

## Do not
- Do not use `@Transactional` on controllers or private methods (proxy will not apply).
- Do not catch `Exception` broadly; do not `printStackTrace()`.
- Do not enable `spring.jpa.open-in-view` to "fix" lazy loading.
- Do not use `javax.*` imports on Spring Boot 3 (use `jakarta.*`).

## References
Open `references/conventions.md` for naming, package and logging conventions.
