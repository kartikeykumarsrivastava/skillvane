---
name: python-fastapi
description: Defines how to write typed, production-ready Python 3.11+ services with FastAPI and Pydantic v2 — project layout, dependency injection, async I/O, settings, error handling, logging and pytest. Use whenever the Lens stack contains Python or FastAPI and code is being written, reviewed or refactored.
license: Apache-2.0
skillvane:
  version: 1.0.0
  group: stacks
  maturity: stable
  triggers: [python, fastapi, pydantic, uvicorn, pytest, sqlalchemy]
  applies-when: "Lens stack contains python or fastapi"
  pairs-with: [code-generator, test-writer]
  gates: [definition-of-done, security, hallucination]
  min-tier: T1
---

# Python · FastAPI

## Mission
Python services that are typed, testable and boring to operate.

## Layout
```
app/
  api/            routers (thin), request/response models
  services/       business logic (pure, testable)
  repositories/   DB access
  clients/        external HTTP/LLM clients
  core/           settings, logging, security, dependencies
tests/            mirrors app/
```

## Rules
1. **Type everything**; code must pass `mypy --strict` (or the Lens level). Use `from __future__ import annotations` only if the Lens says so.
2. **Pydantic v2** models for I/O (`model_config = ConfigDict(extra="forbid")` on requests).
3. **Settings** via `pydantic-settings` `BaseSettings`; never read `os.environ` in business code.
4. **Dependency injection** with `Depends`; services receive collaborators via constructor.
5. **Async all the way** for I/O routes; never call blocking I/O inside `async def` (use a thread pool or a sync route).
6. **HTTP clients** (`httpx.AsyncClient`) are shared, with explicit timeouts.
7. **Errors:** raise domain exceptions; map with exception handlers to consistent JSON (`type`, `title`, `status`, `detail`).
8. **Logging:** structured (JSON) with request id; no PII.
9. **Money:** `Decimal`, never `float`.
10. **Tooling:** `ruff` for lint + format, `pytest` + `pytest-asyncio`, `httpx` `ASGITransport` for API tests.

## Canonical snippet
```python
router = APIRouter(prefix="/api/v1/policies", tags=["policies"])

@router.get("", response_model=Page[PolicySummary])
async def list_policies(
    me: Annotated[Customer, Depends(current_customer)],
    svc: Annotated[PolicyService, Depends(get_policy_service)],
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=100)] = 20,
) -> Page[PolicySummary]:
    return await svc.active_policies(me.id, page=page, size=size)
```

## Do not
- Do not use mutable default arguments or module-level DB sessions.
- Do not return ORM objects directly from routes.
- Do not use bare `except:`; do not `print()` for logging.
