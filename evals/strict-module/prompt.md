---
tags: [benchmark]
max_turns: 15
timeout_seconds: 600
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

Write a Roblox ModuleScript at `src/shared/Inventory.luau`: an Inventory class with a constructor, `add(itemId, count)`, `remove(itemId, count)` that returns whether it succeeded, and `count(itemId)`.
