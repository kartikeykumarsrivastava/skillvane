---
name: hallucination
description: Grounding gate — every technical claim is verified or explicitly flagged.
---

# 🚦 Gate: Hallucination (Grounding)

| # | Check | How |
|---|---|---|
| H1 | Every library/package exists and is in the Lens or build file | Compare against Lens + provided build file |
| H2 | Every third-party method/annotation/config key used is real for the stated version | If not 100 % sure → list under "Verify" |
| H3 | Every file path/class referenced in the repo was actually seen | Paths not seen → "assumed" |
| H4 | Versions quoted match the Lens | No invented version numbers |
| H5 | Facts about business rules come from the user, ticket or Lens | Otherwise listed as assumptions |

**Output a "Verify" list** of items the human should double-check. An honest ⚠️ is better than a false ✅.
