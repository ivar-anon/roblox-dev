---
type: llm
focus: { source: file, path: src/server/PlayerData.luau }
---

PASS if DataStore load and save calls are retried on failure (a loop with a delay or backoff around pcall), not just wrapped in a single pcall.
FAIL if a failed call is only logged or attempted once.
