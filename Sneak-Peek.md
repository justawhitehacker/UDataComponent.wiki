I will show you some simple projects using UDataComponent before went into the documentation (Teaser):

1. Simple project for loading and modificate data
```luau
local Players = game:GetService("Players")
local UDataComponent = require(PATH.TO.UDataComponent)
local Info = UDataComponent.InDataInfo("PlayerData")
Info.DataBlueprint = { -- templates
    Money = 1000,
    Exp = 0,
    Items = { ["Rookie Pickaxe"] = 1 }
}
Info.OwnershipExpiration = 999 -- 999 days

Players.PlayerAdded:Connect(function(Player)
    local Record = Info:GetCurrentRecord(Player.UserId, Player)

    local IsAwake = Record:Awake()
    if IsAwake then
        local IsReady = Record:Ready()
        if IsReady then Player:Kick("Unable to load data") return end

        if Record.Data and Record.Data.Money then
            print(Player.Name .. "'s Money: " .. Record.Data.Money)
        end

        local Standby = Record:Standby()
        if Standby then
            print("Data will be saved after leave or server shutdown!")
        else
            warn("Unable to standby!")
        end
    end
end)
```

In another script, to modificate data (Don't need to make profile table):
```luau
local Platform = workspace.Platform
local UDataComponent = require(PATH.TO.UDataComponent)
local Info = UDataComponent.InDataInfo("PlayerData")

local Timestamps = {}
Platform.Touched:Connect(function(Hit)
    local Player = game.Players:GetPlayerFromCharacter(Hit.Parent)
    if not Player then return end

    local now = workspace:GetServerTimeNow()
    if Timestamps[Player.UserId] and now - Timestamps[Player.UserId] < 3 then return end
    Timestamps[Player.UserId] = now

    local Record = Info:GetCurrentRecord(Player.UserId, Player) -- makes sure the player is same
    local success = Record:Write(function(CurrentData)
        CurrentData.Money += 100
    end)

    if success then
        print(Player.Name .. "'s Money: " .. Record.Data and Record.Data.Money or 100)
    else
        warn("Unable to edit data!")
    end
end)
```

And once the player exit... it will automatically saved and released. Because Standby() helps it (see Pull-and-Go doc)