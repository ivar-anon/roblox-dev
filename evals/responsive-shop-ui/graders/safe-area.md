---
type: llm
focus: { source: file, path: src/client/ShopUI.client.luau }
---

PASS if the code accounts for device safe areas or the top bar/notch (ScreenInsets, SafeAreaCompatibility, IgnoreGuiInset decision with a stated reason, or GuiService inset).
FAIL if none of these is considered.
