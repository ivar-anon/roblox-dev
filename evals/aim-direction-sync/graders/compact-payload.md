---
type: llm
focus: { source: file, path: src/client/AimSync.client.luau }
---

PASS if each update sends a compact payload (a Vector3, or a couple of numbers such as yaw/pitch), not a table with string keys or a full CFrame plus extra fields.
FAIL otherwise.
