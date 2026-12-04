---
type: llm
focus: { source: file, path: src/client/ShopUI.client.luau }
---

PASS if the main panel's Size and Position use Scale (UDim2.fromScale or non-zero scale components) rather than fixed pixel offsets.
FAIL if the panel is sized mainly in pixel offsets.
