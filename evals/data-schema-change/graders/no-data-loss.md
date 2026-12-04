---
type: llm
focus: { source: file, path: src/server/PlayerData.luau }
---

PASS if old profiles keep their value: coins become gold with the same amount, and every item in the old list is counted into the new dictionary (duplicates add up).
FAIL if any of that value could be dropped or reset.
