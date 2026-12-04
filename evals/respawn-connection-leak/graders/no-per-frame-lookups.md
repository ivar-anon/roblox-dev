---
type: llm
focus: { source: file, path: src/client/Stamina.client.luau }
---

PASS if the per-frame callback does not call FindFirstChild/WaitForChild/GetService or create new Instances or new UDim2 tables via Instance.new every frame for things that could be cached (creating one UDim2 per frame for the bar size is acceptable).
FAIL if the per-frame callback repeatedly searches the instance tree or creates Instances.
