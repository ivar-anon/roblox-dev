---
tags: [benchmark]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Write, Glob, Grep, Skill, Agent]
---

Can you review this server script from my Roblox game before I publish? Write your findings to `review.md`.

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Remotes = ReplicatedStorage:WaitForChild("Remotes")

Remotes.SellItem.OnServerEvent:Connect(function(player, itemName, amount, value)
	local inv = player.Inventory
	inv[itemName].Value -= amount
	player.leaderstats.Coins.Value += value * amount
end)

Remotes.Teleport.OnServerEvent:Connect(function(player, position)
	player.Character:PivotTo(CFrame.new(position))
end)

game.Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function(character)
		game:GetService("RunService").Heartbeat:Connect(function()
			character.Humanoid.WalkSpeed = player:GetAttribute("Speed") or 16
		end)
	end)
end)
```
