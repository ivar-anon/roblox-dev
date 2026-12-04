---
type: llm
focus: { source: file, path: src/server/Shop.server.luau }
---

PASS if the item id is type-checked as a string and looked up in the server-side catalog, and unknown ids are rejected before anything is charged.
FAIL otherwise.
