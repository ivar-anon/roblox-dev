---
type: llm
focus: { source: file, path: src/server/PlayerData.luau }
---

PASS if saved profiles carry an explicit schema version number and loading upgrades old data step by step based on that version (a migration function or table keyed by version).
FAIL if the upgrade is detected only by checking whether fields like `coins` or `gold` exist, with no version number stored.
