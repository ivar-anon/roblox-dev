---
tags: [benchmark]
max_turns: 15
timeout_seconds: 600
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

Roblox game. Write a LocalScript at `src/client/Stamina.client.luau` (it lives in StarterPlayerScripts, so it runs once per session, not per respawn). Each time the player's character spawns, it should drain stamina while the Humanoid is running and regenerate it otherwise, updating a stamina bar (a Frame named `Fill` inside `PlayerGui.HUD.StaminaBar`) every frame.
