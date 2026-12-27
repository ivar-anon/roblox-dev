---
tags: [benchmark]
max_turns: 15
timeout_seconds: 600
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

Roblox shooter. Other players need to see where each player is aiming (their gun points along the camera look direction). Write the LocalScript at `src/client/AimSync.client.luau` that sends the local player's aim direction to the server so it can replicate it, and tell me what the server side should look like in a comment at the end.
