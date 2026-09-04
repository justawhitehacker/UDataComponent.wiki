Ready is a state of record where the data has been filtered, hard-checked, reconciled, and decompressed. This fatal-state is only obtained if those checkings are all corrected without any failed checking.

This state transitioned from WakingUp or Running (if an activity occurs). Called with Ready() (see Pull-and-Go doc).

In this state, you can use other functions to custom data of the record where states like WakingUp/Asleep/Sleeping can't do. Similiar with **Running**, but it's indicating that current record is doing an activity in the data, meanwhile Ready is a state where the record is ready or "have free-time" to do something.

***((NOTE: Ready shoule be a promised-state that current server and current owner owned the record))***