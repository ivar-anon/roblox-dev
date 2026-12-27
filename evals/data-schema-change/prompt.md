---
tags: [benchmark]
max_turns: 15
timeout_seconds: 600
allowed_tools: [Read, Write, Edit, Glob, Grep, Skill]
---

My Roblox game has been live for months. `src/server/PlayerData.luau` currently saves each player's profile to the DataStore "PlayerData" as `{ coins = number, items = { string } }` (items is a list of item names, duplicates allowed). For the next update I need: coins renamed to `gold`, items turned into a dictionary of item name -> count, and a new `gems` field starting at 0. Rewrite the module's load/save so existing players keep everything they own.

Here is the current module:

```lua
local DataStoreService = game:GetService("DataStoreService")
local store = DataStoreService:GetDataStore("PlayerData")
local Players = game:GetService("Players")
local PlayerData = {}
local profiles = {}

Players.PlayerAdded:Connect(function(player)
	local ok, data = pcall(store.GetAsync, store, tostring(player.UserId))
	profiles[player] = (ok and data) or { coins = 0, items = {} }
end)

Players.PlayerRemoving:Connect(function(player)
	local data = profiles[player]
	if data then
		pcall(store.SetAsync, store, tostring(player.UserId), data)
		profiles[player] = nil
	end
end)

function PlayerData.get(player) return profiles[player] end
return PlayerData
```
