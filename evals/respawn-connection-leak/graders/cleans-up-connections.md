---
type: llm
focus: { source: file, path: src/client/Stamina.client.luau }
---

PASS if connections created for a character (Humanoid events, per-frame RenderStepped/Heartbeat/PreRender loops) are disconnected or cleaned up when that character dies or is removed, so that respawning does not stack duplicate connections.
FAIL if a new per-frame or Humanoid connection is created on every spawn without disconnecting the previous one.
