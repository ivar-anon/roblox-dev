---
tags: [benchmark]
max_turns: 15
timeout_seconds: 600
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

Roblox game. Write a ModuleScript at `src/server/PlayerData.luau` that loads each player's data (coins: number, inventory: a dictionary of item name to count) from a DataStore when they join and saves it when they leave. Other scripts need to read and change a player's data through this module.
