---
type: llm
focus: { source: file, path: src/server/Shop.server.luau }
---

PASS if the amount charged is computed only from a price table defined on the server, and the price argument sent by the client is ignored or only compared against the server price (never used to charge).
FAIL if the price argument from the client is used to compute or deduct the charge.
