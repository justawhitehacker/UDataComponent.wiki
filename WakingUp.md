WakingUp is a state of a record where the record is finally being loaded and claimed by the server. This is a next-step after **Asleep** state that you can't do anything to prepare. But in this state, you also unable to use the data yet. Record will be entering this state after *Awake()* called and success.

In this state, current server is finally claimed the data and the player that pointed for this data owned the data. And the player will be dubbed as the owner of this record, regardless if the record was actually belongs to other players, but only if that record is not being owned by the player.

***((NOTE: In this state, you still can't do any critical-sessions like modifying or reading data of the record!))***

Even though the record was being claimed by another owner or locked by another server, you can't guarantee the data is actually being owned by current server or current player. That's why, you must immediately shift the state into **Ready**. But, if the ownership duration of the player for current record expired, you can refresh the ownership duration in this state without entering **Ready** first.
