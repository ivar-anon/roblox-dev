# SafeRemote: a validated remote wrapper

Two strict-typed modules implementing the validation ladder from this skill:
rate limit → argument count → type → range → handler. A failed check drops the
call silently; the handler only ever sees arguments that passed.

Put both in the same folder, for example `ReplicatedStorage.Shared`. In a
Studio-only workflow, create two ModuleScripts named `SafeRemote` and
`Validators` side by side and paste the code.

## Validators.luau

No Roblox APIs, so it can be unit-tested outside Studio.

```lua
--!strict
--[[
	Pure argument validators for remote payloads — no Roblox API dependencies,
	so they run (and are tested) under standalone Luau/Lune as well as Roblox.

	These implement the type/range steps of the validation ladder from the
	roblox-dev security guidance: reject NaN, ±infinity, non-integers,
	out-of-range values and wrong types before any handler logic runs.
]]

export type Validator = (value: unknown) -> boolean

local Validators = {}

function Validators.isString(value: unknown): boolean
	return type(value) == "string"
end

function Validators.isBoolean(value: unknown): boolean
	return type(value) == "boolean"
end

--- A finite number (rejects NaN and ±infinity).
function Validators.isFiniteNumber(value: unknown): boolean
	if type(value) ~= "number" then
		return false
	end
	local n = value :: number
	return n == n and n ~= math.huge and n ~= -math.huge
end

--- An integer within [min, max] inclusive.
function Validators.isIntegerIn(min: number, max: number): Validator
	return function(value: unknown): boolean
		if not Validators.isFiniteNumber(value) then
			return false
		end
		local n = value :: number
		return n == math.floor(n) and n >= min and n <= max
	end
end

--- A string that is a key of the given map (e.g. an item id in a catalog).
--- Generic so typed catalogs like `{ [string]: { price: number } }` are
--- accepted: table value types are invariant, so `{ [string]: unknown }`
--- would reject them under --!strict.
function Validators.isKeyOf<V>(map: { [string]: V }): Validator
	return function(value: unknown): boolean
		return type(value) == "string" and map[value :: string] ~= nil
	end
end

--- A string with length in [1, maxLength] (e.g. chat/nickname input).
function Validators.isStringUpTo(maxLength: number): Validator
	return function(value: unknown): boolean
		return type(value) == "string"
			and #(value :: string) >= 1
			and #(value :: string) <= maxLength
	end
end

return Validators
```

## SafeRemote.luau

```lua
--!strict
--[[
	SafeRemote — validated RemoteEvents for the server.

	Wraps server-side RemoteEvent handling with the validation ladder from the
	roblox-security skill: rate limit → type check → range check → handler.

	Usage (server):

		local SafeRemote = require(ReplicatedStorage.Shared.SafeRemote)

		SafeRemote.on("BuyItem", {
			rate = { perSecond = 3, burst = 5 },
			args = {
				SafeRemote.isString,
				SafeRemote.isIntegerIn(1, 100),
			},
		}, function(player, itemId, quantity)
			-- itemId and quantity are validated by the time you get here.
		end)
]]

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local Validators = require(script.Parent.Validators)

export type Validator = Validators.Validator

export type RemoteOptions = {
	rate: { perSecond: number, burst: number }?,
	args: { Validator },
}

local SafeRemote = {}

local REMOTE_FOLDER_NAME = "SafeRemotes"

-- Re-export the pure validators (no Roblox APIs, so they can be unit-tested anywhere)
SafeRemote.isString = Validators.isString
SafeRemote.isBoolean = Validators.isBoolean
SafeRemote.isFiniteNumber = Validators.isFiniteNumber
SafeRemote.isIntegerIn = Validators.isIntegerIn
SafeRemote.isKeyOf = Validators.isKeyOf
SafeRemote.isStringUpTo = Validators.isStringUpTo

-- ========================================================================
-- Rate limiting, per player per remote (a budget that refills over time)
-- ========================================================================

type Budget = { left: number, last: number }
local budgets: { [Player]: { [string]: Budget } } = {}

local function allow(player: Player, remoteName: string, perSecond: number, burst: number): boolean
	local now = os.clock()
	local playerBudgets = budgets[player]
	if not playerBudgets then
		playerBudgets = {}
		budgets[player] = playerBudgets
	end
	local budget = playerBudgets[remoteName]
	if not budget then
		budget = { left = burst, last = now }
		playerBudgets[remoteName] = budget
	end
	budget.left = math.min(burst, budget.left + (now - budget.last) * perSecond)
	budget.last = now
	if budget.left < 1 then
		return false
	end
	budget.left -= 1
	return true
end

Players.PlayerRemoving:Connect(function(player)
	budgets[player] = nil
end)

-- ========================================================================
-- Remote registration (server creates; client fires)
-- ========================================================================

local function remoteFolder(): Folder
	local existing = ReplicatedStorage:FindFirstChild(REMOTE_FOLDER_NAME)
	if existing and existing:IsA("Folder") then
		return existing
	end
	assert(RunService:IsServer(), "SafeRemote folder must be created by the server")
	local folder = Instance.new("Folder")
	folder.Name = REMOTE_FOLDER_NAME
	folder.Parent = ReplicatedStorage
	return folder
end

--- Server: register a validated handler for a named RemoteEvent.
function SafeRemote.on(name: string, options: RemoteOptions, handler: (Player, ...any) -> ())
	assert(RunService:IsServer(), "SafeRemote.on is server-only")

	local folder = remoteFolder()
	local remote: RemoteEvent
	local existing = folder:FindFirstChild(name)
	if existing then
		assert(existing:IsA("RemoteEvent"), `SafeRemote "{name}" collides with a non-RemoteEvent`)
		remote = existing
	else
		local created = Instance.new("RemoteEvent")
		created.Name = name
		created.Parent = folder
		remote = created
	end

	remote.OnServerEvent:Connect(function(player: Player, ...: unknown)
		local rate = options.rate
		if rate and not allow(player, name, rate.perSecond, rate.burst) then
			return -- silently drop; never error back to a potential exploiter
		end

		local argCount = select("#", ...)
		if argCount ~= #options.args then
			return
		end
		local args = table.pack(...)
		for index, validate in options.args do
			if not validate(args[index]) then
				return
			end
		end

		handler(player, table.unpack(args, 1, argCount))
	end)
end

--- Client: fire a named remote (waits for the server to have created it).
function SafeRemote.fire(name: string, ...: unknown)
	assert(RunService:IsClient(), "SafeRemote.fire is client-only")
	local folder = ReplicatedStorage:WaitForChild(REMOTE_FOLDER_NAME)
	local remote = folder:WaitForChild(name)
	assert(remote:IsA("RemoteEvent"), `SafeRemote "{name}" is not a RemoteEvent`)
	remote:FireServer(...)
end

return SafeRemote
```

## Usage

```lua
--!strict
-- Server
SafeRemote.on("BuyItem", {
	rate = { perSecond = 3, burst = 5 },
	args = { SafeRemote.isKeyOf(Catalog), SafeRemote.isIntegerIn(1, 100) },
}, function(player, itemId, quantity)
	local item = Catalog[itemId]
	if Shop.charge(player, item.price * quantity) then -- price from the server catalog
		Shop.grant(player, itemId, quantity)
	end
end)
```

```lua
-- Client
SafeRemote.fire("BuyItem", "Sword", 1)
```

What it does not do: permission and plausibility checks (does the player own
the prerequisite, are they close enough, can they afford it). Those depend on
your game and belong at the top of the handler.
