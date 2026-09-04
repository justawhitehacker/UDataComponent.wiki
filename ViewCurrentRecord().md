# ViewCurrentRecord(Key: string | number, Version: string?): UDCReadOnlyRecord

Where:
- `Key: string | number` expects string or number as key to access a record.
- `Version: string?` optionally a DataStore's version key for a record.

This function will return a read-only fields/tables that you can use to view the current record, because have been deep-frozen. You can see the data, version (UDC Version), and the owner who owns this record. Meanwhile you don't need to load and prepare the data to view, because acts as read-only members that you can't interfere inside.

When you put the Version into the parameter, it will give the history record of exact Version that had been committed before. And this Version is not a same version that came from UDC. But actual DataStore's version. Without using Version, this function will give the newest record's history or current record history.

**((Note 1: Use _ListVersionAsync_ from DataStore to get the version for this function.))**

What will return of this function (UDCReadOnlyRecord) is:
- `Data: any`: Returning the data that currently contained in the record
- `Version: number`: Returning the number of version in UDC version
- `Owner: number?`: Player's ID who owns this record

Whenever you tried to change the table of this function's result, it will lead you to error. Because of you attempting to change the value that actually as read-only fields.

Also, if you wan't to make the display data that you can use to make plugins or something else. For better view and read-only, I would recommend you to use this function. But if you also want to make a Write-Read data handling with UDC, worth to utilize this function as Read member.

For example, this is how you can use to view the record. Still in server-sided:
```luau
Viewer.OnServerInvoke = function(Player, IDToSearch)
    if typeof(IDToSearch) ~= "number" then return false, nil end
 
    local ViewRecord = Info:ViewCurrentRecord(IDToSearch) -- as if you want to see just newest record
    return true, ViewRecord.Data
end
```

Code at above, shows you how to utilize this function when tries to see a record without any intention to change it. But with _OnServerInvoke_ that existed on RemoteFunction, worth to think if you ever put a heavy-yielding in the function, it potentially gives a long-yield or worse Infinity-yield that possibly happened.

**((Note 2: When the record wasn't even used, it just give _nil_ on .Data, 0 on .Version, and _nil_ for .Owner .))**