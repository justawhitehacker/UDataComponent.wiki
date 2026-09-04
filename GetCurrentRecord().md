# GetCurrentRecord(Key: string | number, OwnerOfThisRecord: Player?): UDCRecord

Where:
 `Key: string| number` expects string or number as key to access a record.
 `OwnerOfThisRecord: Player?` to claim the record if it was not accessed before, after claimed, must be filled with same player.

This function access you to a record of player. Where the data of player is contained and can be modified with after prepared. 