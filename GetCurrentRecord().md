# GetCurrentRecord(Key: string | number, OwnerOfThisRecord: Player?): UDCRecord

Where:
- `Key: string | number` expects string or number as key to access a record.
- `OwnerOfThisRecord: Player?` to claim the record if it was not accessed before, after claimed, must be filled with same player.

This function access you to a record of player. Where the data of player is contained and can be modified with after prepared. Remember that once you loaded the record for the first time, regardless since player joined or anywhere else. You can access the same record without trying to load the record again, because the record is marked as active after getting loaded and prepared. How is it marked as active after loaded? Because the Info have been marked the record, and once you tried to access same record, the Info would give you the same active record from the storage.

Active records don't have limit times to live in same server, so it could be a forever record to active, until you released the session of record, or the server session died from no activity. And that's why a record must be released after the session ended or player leaving or server shutdown. If the record wasn't released and still active, even though it was active from another server or dead server. The record won't be accessed anymore, because the record still locked in a session that must've been died before. But, this is can only be noticed when you're trying to prepare the data with *Ready()* of record's members.

Just to notice too, that a first-initialized record must be containing the owner (Player) that belonged this record. When you had first-initialized the record in first-time from another place, but you tried to access it with DIFFERENT PLAYER. It must be unaccessed, only can be noticed when you tried to call *Ready()*. The record that had been claimed by another owner cannot be accessed, leave alone modified, by other players. With no exception for keys were actually intended for different players. That's why, Record is the one of critical-thing that maybe you thought it was just a "simple function".

One thing to remember, you should always add Ownership into the record. Not only just for player-locking data, this is also preventing when you accidentally put another player to ownership checking, that will cause record or data-mismatch in future. Also, ownership guarantees you an atomic for other transactions that must trust if the owner of current record is exactly the player that another record or transaction wanted.

For example, this is code for first-initialization of the function.
```luau
local UDataComponent = require(PATH.TO.UDataComponent)
local Players = game:GetService("Players")

local Info = UDataComponent.InDataInfo("PlayerData")
Info.DataBlueprint = {
    Money = 1000,
    Exp = 0
}

Players.PlayerAdded:Connect(function(Player)
     local RecordInit = Info:GetCurrentRecord(Player.UserId, Player) -- this is first-init of a record

     local IsAwake = RecordInit:Awake()
     if not IsAwake then
         Player:Kick("Unable to pull or load the data, before prepared.")
         return
     end

     local IsReady = RecordInit:Ready()
     if not IsReady then
         Player:Kick("The data unable to be prepared...")
         return
     end

     -- from here, until other events, or whenever you wanted to access the record, you don't need to load back. 
     -- Because the record is already active, claimed by the player, and the session locked by current server
end)
```

When you tried to access the same record, whether it was an event or immediate in-place. YOU MUST ALWAYS TO PUT THE SAME PLAYER AS OWNER OF THE RECORD. As example:

```luau
ShopEvent.OnServerEvent:Connect(function(Player, ItemID, Amount)
    -- Always check server-sided
    if typeof(ItemID) ~= "number" or typeof(Amount) ~= "number" then
        return
    end

    Amount = math.clamp(Amount, 0, 999) -- based of your game system
    if ItemID > IndexMax then return end

    local Record = Info:GetCurrentRecord(Player.UserId, Player) -- same owner player!

    -- in here, you don't need to load.. just modificate.
end)
```

The codes at above, it shows that how ownership works for modify validation when it enters to critical-session like shopping or selling station systems. When the exact owner gets their own record, to change the data, UDC will allow the matched owner to do everything on their own record. Whereas the record has been claimed by another owner, and the event signal gives another player that tries to enter into the claimed record. It won't be allowed, because the record have been possessively claimed by another owner. ONLY THE OWNER WHO CAN MODIFY THE DATA OF THE RECORD.

If you asked, how did the record know if the player matching was different with the actual owner? In this case, the record unallowed the anonymous owner when the record is committing for writing then save the data. When the UDC detects the actual owner that bound with the data was different with the committer that tries to write the data, will return nothing but nil. And the writing functions will return false. Same story with loading the record.

This is code inside of the UDC, when the record committing into DataStore:
```luau
-- inside of a pcall
meta._DataStore:UpdateAsync(record.Key, function(CurrentData)
    if CurrentData and CurrentData.__bounds and CurrentData.__bounds.id then -- etc...
        -- etc...

        if thisOwnerId ~= CurrentData.__bounds.id then -- if committer was different with bound owner
            return nil -- will return that there is no change in the data
        end
    end
end)
```
And after the external system of UDC returns nil value from the _UpdateAsync_. The UDC will capture that as unallowed permission, and give false to the result of writing function. And with that system too, the thread that currently called the writing function, will be yielded or paused, to make sure the return result was true or false. If false, the commit is failed. Vice versa.

***((WARNING: IN RECORD FIELDS, THERE ARE ALSO SOME MEMBERS WITH PREFIX "_", IT MEANS A PRIVATE MEMBER, DON'T MESS WITH THEM.))***