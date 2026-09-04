# ViewLocalRecord(Version: string?): UDCReadOnlyRecord

Where:
- `Version: string?` optionally a version from DataStore to see previous record's history

This function returns the read-only table about current record. Similiar with _ViewCurrentRecord()_ that views the record from history or currently, but this returns current or history of Local Record. Also, the Version in parameter should be inserted from DataStore's version that can be obtained from _ListVersionsAsync_.

The fiels will be:
- `Data: any`: Data of current record
- `Owner: number?`: Player' ID who owns this record
- `Version: number`: UDC's version of current record

**((Note: Because Local Record is independent from ownership and session locking, `.Owner` will always return nil.))**

This function can be used to view a read-only local record that can be displayed into the game, without any intention to change the local record. For Write-Read data handling, you can utilize this function seamlessly with _GetLocalRecord()_.

This is easy example for this function usage:
```luau
EventResult.OnServerInvoke = function(Player)
   local ViewResult = Info:ViewLocalRecord()
   if not ViewResult.Data then return false, nil end

   return true, ViewResult.Data
end
```

Code at above, the function will give the newest local record history that is currently running.

***((Caution: The View may just return an unsynchronized result, when there were multi-servers trying to wrote the local record.))***