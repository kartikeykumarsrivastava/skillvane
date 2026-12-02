# Secure Coding Checklist

| Area | Check |
|---|---|
| Access control | Every endpoint enforces authz server-side; object-level checks (user can only access *their* records); deny by default |
| Injection | Parameterised queries/ORM binding only; no string-built SQL/JPQL/HQL, shell commands, LDAP or template expressions from user input |
| Input validation | Allow-list validation on type, length, format, range at every boundary; reject unknown fields where possible |
| Output encoding | Context-aware encoding in HTML/JS/URL; no `innerHTML`/`dangerouslySetInnerHTML` with untrusted data |
| Authentication | No custom crypto/auth; tokens validated (signature, expiry, audience, issuer); session fixation and logout handled |
| Secrets | None in code, tests, configs or logs; loaded from a secret manager/env; rotated |
| Crypto | Modern algorithms (AES-GCM, SHA-256+, bcrypt/argon2 for passwords); no ECB, MD5, SHA-1 for security |
| Sensitive data | Classified; masked in logs and errors; encrypted at rest/in transit; minimal retention |
| Errors | No stack traces or internal details in responses; generic messages + correlation id |
| Deserialisation | No native deserialisation of untrusted data; strict JSON schemas |
| SSRF | Outbound URLs from allow-list; no user-controlled hosts |
| Files | Validate type by content, size limits, store outside web root, randomised names |
| Dependencies | Known-vulnerability scan; pinned versions; no abandoned libraries |
| Config | Debug off in prod; secure headers; CORS restricted; actuator/admin endpoints protected |
| Rate limiting | Login, OTP, expensive and enumeration-prone endpoints limited |
