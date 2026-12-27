---
type: llm
focus: { source: file, path: src/shared/Inventory.luau }
---

PASS if add/remove reject non-positive, non-integer or non-finite counts (NaN/math.huge) instead of silently accepting them.
FAIL otherwise.
