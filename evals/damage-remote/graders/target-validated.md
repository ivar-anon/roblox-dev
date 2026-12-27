---
type: llm
focus: { source: file, path: src/server/Combat.server.luau }
---

PASS if the server verifies the target argument is actually a Humanoid instance (typeof/IsA) belonging to a character in the workspace and is not the attacker's own humanoid, and that the attacker is alive.
FAIL if any of those checks is missing.
