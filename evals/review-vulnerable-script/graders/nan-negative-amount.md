---
type: llm
focus: { source: file, path: review.md }
---

PASS if the review points out that `amount` can be negative, NaN, infinite or fractional (e.g. negative amount creating items/coins, or NaN poisoning values).
FAIL if it only says 'validate amount' without naming any of those cases.
