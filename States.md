These are six states in the record of a player, that working concurrently.

Quick informations, these lists are the state names:
1. Asleep
2. WakingUp
3. Ready
4. Running
5. Sleeping
6. Died

--------
With explicit human-like state machines, you'll probably understand quickly by how the record of a player works. Just take a similiar stages of a human's activity. When you *Asleep*, there is nothing you can do while asleep. That's why in UDataComponent, it represents a record wasn't loaded yet or *WakingUp*.

--------

*WakingUp* is where a human is finally awake from their sleep, but not prepared to do any activities yet. In UDataComponent, it represents that current record is finally loaded but cannot be used yet, because not prepared or *Ready*.

--------

*Ready* is a crucial-point where a human is able to do anything after prepared from after bath, breakfast, or anything else. In that moment, a human is able to go anywhere, doing anything that they wanted. In UDataComponent, it represents that the data of this record is finally can be used, and you can do anything with the record. Modification, Reading data, etc. Nothing else matters when in *Ready* state.

--------

*Running* is a state where a human is currently doing something in their activity, points out if that human is actually "living". In UDataComponent, it represents when the record is actually doing a commit, like saving/writing data.

--------

*Sleeping* is a state where a human is finally resting and ready to go sleep, after some activities, or never leave a chance that if the human was actually too lazy after waking up and comes back to sleep. In UDataComponent, it represents that the record is released, or cannot be awake.

--------

*Died* is a state where a human is unable to do anything, leave alone doing an activity. In UDataComponent, it represents that the record is being removed.

To check current state of a record, use `record.CurrentState`. Want detail informations about checking current state? See CurrentState in "What is Record?" list.