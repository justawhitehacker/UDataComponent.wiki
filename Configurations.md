Configurations in Info is a container that contains members that will be used for record to do their tasks internally, some configurations are really helping your game's performance if you were using it properly. Configurations also acts as mentor of record, while the record internal tasks are relying on the configurations.

These are two types of configurations in Info:
1. Public Configurations
2. Private Configurations

Public Configurations are config members that can you edited or override through the Info, for controlling the record's internal task, that you can optionally turn them On/Off (True/False) to pass some tasks or validations that may cause your game's down or maximize the performance of UDC's internal tasks. Meanwhile, Private Configurations are config members THAT SHOULD NOT TOUCH, or edited through the Info. Because private members are acting as flags or helpers for internal tasks in record or UDC that crucial for their own systems, even though you're having purpose to make your game really really seamless to performs, you shouldn't to touch or even edited the private configs. It'd lead to UDC's internal corruption.

**((Note: Private Configuration members are having prefix as '_'.))**

These are Public Configurations that you should know (not all), that will pair greatly with your game with good managements.

## Main

- `Enabled: bool` (`true`): Enables or disables this Info
- `ValidationEnabled` (`true`): Enables or disables data validation before commit operations happened
- `CallbackEnabled` (`true`): Enables or disables event callbacks that happened after an operation
- `DataBlueprint` (`{}`): Data template for new records
- `ErrorReasonNamespace` (`"UDataComponent"`): Namespace prefix when OnError called for the warnings or errors
- `MaxKeyLength` (`50`): Length maximal size for key of a record

## Operations

- `DataWritingCooldown` (`3`): Cooldown duration between write/save operations
- `MaxDataSavingPerTick` (`4`): Maximal saving entry count requests processed per tick
- `MaxDataObtainingPerTick` (`4`): Maximal loading entry count requests processed per tick
- `MaxConcurrentLoadWorkers` (`5`): Maximal concurrent workers when obtaining/loading record in a session
- `MaxConcurrentSaveWorkers` (`5`): Maximal concurrent workers when saving record in a session
- `MaxConcurrentAutosaveWorkers` (`5`): Maximal concurrent workers when auto-saving dirty record in a session
- `MaxStandbyWorkers` (`10`): Maximal concurrent workers of immediate releasing and saving data in a session during shutdown/leaving flows

## Backup and WAL

- `WALEnabled` (`true`): Enables or disables Write-Ahead Logging during shutdown/leaving session to avoid missing data
- `WALDataSuffix` (`"_wal"`): Suffix of DataStore name for WAL storages.
- `BackupEnabled` (`true`): Enables or disables obtaining/loading backup data from last version when main record lost

## AutoSave

- `AutoSaveEnabled` (`true`): Enables or disables autosaving record when it's dirty
- `AutoSaveInterval` (`300`): Interval of each autosave operated for dirty record in seconds

## Ownership and Session

- `CanOwnershipExpired` (`true`): Allow to ownership duration of a record to be expired
- `OwnershipExpiration` (`1`): Ownership duration in a day
- `StaleServerClaimingTime` (`90`): Durations to suggest the claimer server is died when there is no activity that changes the heartbeat
- `ShutdownSecondsToken` (`25`): Duration buffer of server while committing the data and release to reduce data loss risk
- `StrictlyUnallowDetaching` (`true`): Unallow for a record to detaching or archive freely

## Transaction

- `TransactionEnabled` (`true`): Allow to a record to do trading or transaction with another record
- `TransactionCooldown` (`5`): Cooldown duration for doing another transaction after one

## Local Record

- `LocalDataNamespace` (`"LUDataComponent"`): Namespace suffix for local/global record

## Compression

- `CompressionLevel` (`10`): Compression level on encryption before compressed and committed
- `CompressionThreshold` (`5`): Threshold size to mark if the data is still overhead before commit
- `CompressionQueueCooldown` (`30`): Cooldown for each compression queue that the flag marked as dirty
- `MaxDecompressedSize` (`4194304`): Max size for a data that have been decompressed

## Broadcasting

- `BroadcastingEnabled` (`false`): Enables cross-servers communication
- `BroadcastingNamespace` (`"UDCBroadcast"`): Namespace prefix for all broadcast's communication channels
- `BroadcastingExpiration` (`10`): Duration before a packet of broadcast expires
- `BroadcastingMaxPacketSize` (`900`): Maximal size of a broadcast packet 
- `BroadcastingSendingCooldown` (`5`): Cooldown duration for continue broadcasting after did one
- `BroadcastingReceivingCooldown` (`5`): Cooldown duration for receiving the broadcast information after received one
- `BroadcastingLocalListeningCooldown` (`5`): Cooldown duration for listening channel-powered broadcast after listened one

## Archivation

- `ArchivationEnabled` (`true`): Enables to copy the record before actually removed or detached, so a record can be unarchived soon
- `ArchivationSuffix` (`"_archived"`): Suffix for archivation storage name

----------

For override or edit the configurations, you can get change it through the Info members or table matching in arguments.

**((Note: If you ever got typo while overriding configurations with table from function's arguments, you would make another one instead filtered. Always see the chars when using the table.))**
