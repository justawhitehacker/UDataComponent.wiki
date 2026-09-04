# GetLocalRecord(): UDCRecord

This function similiars to _GetCurrentRecord()_ function that returns the current record of a player. But, this will return local record that independent from any ownership possession. This record only owned by the current Info, and independent from server's session locking. This record also free from ownership expiration and owner mismatch. Because this record can be used by all players.

***((WARNING: BECAUSE OF LOCAL RECORD INDEPENDENTLY RUNNING WITHOUT SERVER SESSION LOCKING AND OWNERSHIP, IT'LL EASILY LEAD TO RACE CONDITION!))***

To use this function, you can use it when you're trying to make a system that still integrating with all records, but wanted a real-time update when a commit happened. If you're planning to make that such system, I would recommend you to use this function. 

For easy example, this is where you can use this function:
```luau
-- must be an unreliable event
EditName.OnServerEvent:Connect(function(Player, RequestName)
    local NamesStorage = Info:GetLocalRecord()
    
    local ThisThread = coroutine.running()
    task.spawn(function()
        local result = true
        for name in pairs(NamesStorage.Data) do
            if name == RequestName then
                result = false
                break
            end
        end
         
        task.spawn(ThisThread, result)
    end)
    
    local result = coroutine.yield()

    -- etc...
end)
```

From code above, I gave you a simple example to use this function. But reminder to yourself, this is only simple example. To make a more better system than this, I allowed you and courage you to do that instead of using my example.

Not only that example, also you can create a real-time update of same Info. When there is a global update for all records in Info. Such as record that claimed the prizes. Like this:

```luau
ClaimEvent.OnServerEvent:Connect(function(Player)
    -- validations...

    local UpdateInfo = Info:GetLocalRecord()
    if not UpdateInfo:IsRecorded() then return end -- to make sure if this record is currently active
    
    -- other validations... bla bla

    if UpdateInfo.Data and UpdateInfo.Data.ClaimerEvent > 500 then
        print("Oops! The event is now over, sorry!")
        return
    end

    local successToClaim = UpdateInfo:Write(function(CurrentData)
        CurrentData.ClaimerEvent += 1 -- another player claims
        CurrentData.History = CurrentData.History or {}

        CurrentData.History[Player.UserId] = workspace:GetServerTimeNow()
    end)

    if successToClaim then
        print(Player.Name .. " claims the event!")
    else
        warn("Unable to claiming data for " .. Player.Name)
    end
end)
```

***((WARNING: DON'T EVER USE THIS FUNCTION TO CONTAIN HEAVY DATA, SO YOU STILL CAN USE IT))***