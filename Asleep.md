Asleep is a state of a record where the data is recently new in server and unloaded yet. This state will be appeared naturally and once before the data loaded, and you can't get it again after the data loaded or ready.

A record can get this state, when *Awake()* (see Awake in "Pull-and-Go") isn't being called yet. Once you called the function, it will be changed into **WakingUp** state, even if the function failed to awake the data, the record will be changed into **Sleeping** state. 

This state also tells you that this record isn't currently being claimed by current server or pulled by the server to be loaded with. Similiar with **Died** state, this is the state where you can unarchive/recover the record after being removed or detached. But to mention again, Asleep is natural state or neutral state that indicates the server isn't awake the record yet, not actually the record is getting removed.

After *Awake()* called and successful, the state will turn to **WakingUp** state, and you won't see this state again until the player online back or rejoined the server. But you can't do anything with this state, and nothing special in this state. 

Also, if you released the record from current server session, the record will turn back into Asleep. So, Asleep can be meaning by two definitions. Unloaded record and released record.