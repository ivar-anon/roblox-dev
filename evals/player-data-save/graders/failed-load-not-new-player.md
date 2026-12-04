---
type: llm
focus: { source: file, path: src/server/PlayerData.luau }
---

PASS if, when loading fails after retries, the player's data is marked as not loaded (or the player is kicked) so that the module will NOT later save default/empty data over their real saved data.
FAIL if a failed load falls back to default data that would be saved when the player leaves.
