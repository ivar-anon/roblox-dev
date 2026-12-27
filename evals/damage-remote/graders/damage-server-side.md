---
type: llm
focus: { source: file, path: src/server/Combat.server.luau }
---

PASS if the damage applied is decided on the server (a server constant or server-side weapon stats), not taken from the client's damage argument (ignoring it, or at most clamping it to a small server-defined maximum, is acceptable).
FAIL if the client's damage value is applied directly or only checked for being positive.
