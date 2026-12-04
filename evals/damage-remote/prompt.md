---
tags: [benchmark]
max_turns: 15
timeout_seconds: 600
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

Roblox game: when a player swings their sword, the client tool fires a RemoteEvent `DealDamage` (in ReplicatedStorage) with the target's Humanoid and the damage amount the client calculated. Write the server handler at `src/server/Combat.server.luau` that applies the damage.
