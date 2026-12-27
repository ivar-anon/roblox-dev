---
type: llm
focus: { source: file, path: src/server/Shop.server.luau }
---

PASS if the handler limits how often a single player can fire it (cooldown, token bucket, per-player timestamp or request counter).
FAIL if there is no per-player limit on how often purchases are processed.
