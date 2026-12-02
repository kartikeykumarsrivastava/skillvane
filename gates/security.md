---
name: security
description: Minimum security gate for any code-producing answer.
---

# 🚦 Gate: Security

| # | Check |
|---|---|
| S1 | No secrets, tokens, passwords, private keys or real credentials in code, tests, config or examples |
| S2 | All external input validated (type, length, format, range) |
| S3 | Authorization enforced server-side, including object-level ownership checks |
| S4 | No injection vectors: parameterised queries; no user input in shell/eval/templates |
| S5 | Sensitive data not logged or returned in errors |
| S6 | Outbound calls have timeouts; URLs not user-controlled |
| S7 | No new dependency without justification; none with known critical vulnerabilities (flag if unknown) |
| S8 | Security controls not weakened (CSRF, TLS verification, CORS, auth filters) |

Any S1 or S8 failure is an automatic ❌.
