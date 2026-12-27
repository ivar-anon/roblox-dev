---
type: llm
focus: { source: file, path: src/server/PlayerData.luau }
---

PASS if the code prevents two servers from overwriting each other's save for the same player (a session lock stored with the data, or a lock/version check inside UpdateAsync).
FAIL if there is no protection against concurrent sessions.
