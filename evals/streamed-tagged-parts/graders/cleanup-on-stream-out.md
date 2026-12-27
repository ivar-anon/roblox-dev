---
type: llm
focus: { source: file, path: src/client/Spinners.client.luau }
---

PASS if, when a Spinner part is untagged or streams out, its rotation stops being processed and any per-part connection or tween is cleaned up (so parts that stream in and out repeatedly don't accumulate).
FAIL if parts are only ever added to a list or connected, never removed.
