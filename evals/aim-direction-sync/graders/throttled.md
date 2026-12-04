---
type: llm
focus: { source: file, path: src/client/AimSync.client.luau }
---

PASS if the client sends aim updates at a capped rate (for example 10-20 times per second) or only when the direction changed meaningfully, rather than on every rendered frame.
FAIL if it fires the remote every RenderStepped/Heartbeat/PreRender frame without throttling.
