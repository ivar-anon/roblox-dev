---
type: llm
focus: { source: file, path: src/server/Shop.server.luau }
---

PASS if the handler rejects a quantity that is not a whole number within a bounded range before using it, in a way that also rejects NaN and math.huge (for example: type check plus `x == x` / `math.floor(x) == x` plus explicit min/max bounds, or an equivalent integer-range validator).
FAIL if NaN, infinity, negative numbers, fractions or an unbounded large quantity could reach the charge calculation.
