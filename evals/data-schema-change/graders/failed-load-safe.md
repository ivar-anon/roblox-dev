---
type: llm
focus: { source: file, path: src/server/PlayerData.luau }
---

PASS if a failed DataStore read does NOT leave the player with a default profile that will later be saved over their real data (the profile is marked unloaded, the player is kicked, or saving is skipped).
FAIL if, as in the original, a failed read falls back to defaults that get saved on leave.
