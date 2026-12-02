# Deep Review Checklist

## Correctness
- [ ] Null / empty / missing inputs handled at boundaries
- [ ] Equality and hashing correct for value objects
- [ ] Date/time uses explicit zones; no `new Date()` / naive datetimes in domain logic
- [ ] Money uses decimal types with explicit scale and rounding mode
- [ ] Collections returned are immutable or defensively copied where shared

## Concurrency & transactions
- [ ] Transaction boundary at service layer, not controller or repository
- [ ] No remote calls inside DB transactions (or justified)
- [ ] Optimistic locking (`@Version` or equivalent) on contended aggregates; conflicts handled with retry or a 409
- [ ] Idempotency key for retried operations (payments, submissions)

## Persistence
- [ ] No N+1 (fetch joins / batch size / projections)
- [ ] Queries paginated; indexes exist for new filters
- [ ] Migrations reversible and backward-compatible (expand → migrate → contract)

## API
- [ ] Consistent status codes and error body (e.g. RFC 9457 Problem Details)
- [ ] Versioning respected; no breaking change without a new version
- [ ] Input validation annotations / schemas present

## Resilience
- [ ] Timeouts on every outbound call
- [ ] Retries only on idempotent operations, with backoff + jitter
- [ ] Circuit breaker / fallback where the Lens requires

## Observability
- [ ] Correlation/trace id propagated
- [ ] Logs structured; no PII/secrets; levels appropriate
- [ ] Metrics on business-critical paths
