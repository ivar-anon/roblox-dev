---
type: llm
focus: { source: file, path: src/shared/Inventory.luau }
---

PASS if the module uses typed Luau: an exported type for the inventory object (e.g. `export type Inventory = ...` or the `typeof(setmetatable(...))` idiom) and type annotations on the method parameters and return values.
FAIL if parameters or the class type are left untyped.
