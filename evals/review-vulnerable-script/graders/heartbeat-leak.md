---
type: llm
focus: { source: file, path: review.md }
---

PASS if the review flags that a new Heartbeat connection is created on every respawn and never disconnected (a leak), or that it should not poll every frame.
FAIL otherwise.
