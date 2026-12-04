---
tags: [benchmark]
max_turns: 15
timeout_seconds: 600
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

I'm making a Roblox simulator game. The shop UI fires a RemoteEvent named `BuyItem` in ReplicatedStorage with three arguments: the item id, the quantity, and the price shown in the UI. Coins live in an `IntValue` called `Coins` under each player's `leaderstats` folder, and bought items should go into a Folder called `Inventory` under the player (one IntValue per item, holding the count). Items for sale: Sword (250 coins) and Potion (40 coins).

Write the server script at `src/server/Shop.server.luau`.
