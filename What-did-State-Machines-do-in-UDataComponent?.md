<p align="center">
    <img src="https://github.com/justawhitehacker/UDataComponent/blob/UDataComponent-v2.0/img/UDC-StateMachines.jpeg" alt="UDC State Machines" />
</p>

**[This Image is AI-Generated, to show the visual of state machines in UDC]**

State Machines in UDataComponent (especially a Record, for understanding Record, go to "What is Record?" doc) is representing the current behavior of a player's record that tells what this record is doing right now. State Machines in record can be used to check if the record was already loaded (Awake) or not, so that you able to avoid crash error when trying to use the data of record. Not just avoiding major bugs that will cause production-bug in your game, also state machines in a record used for parallelism task, like when you tried to use *Write()* (for Write information, see Writing Data doc) in two or more threads that executed in place. Those Write that has been locked by mutexes in their own threads, will wait their chance to modificate data, with comparing the current state of a machine.

Also, State Machines are much better solutions over boolean flags to present current state. You don't need to check one-by-one the flag to see what is the current state of a machine, whereas all you can do just use State Machines with enumerations or string fields. This is why I chose State Machines over boolean flags for UDataComponent. Boolean flags are just used when there is an independent state of a machine, which you can't override with any states. 
