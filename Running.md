Running is a temporary state where a record is currently writing or modifying its data, after writing and commit function called. This is a transition state from **Ready**, to prevent other writing function to do a modification on the data that will cause race conditions.

After writing function finish its job, the state will return back to **Ready**, as if the record is now having free time after an activity finished.

***((NOTE: When two or more threads trying to writing data in same record, Running state will locked other threads, so current thread can modify the data, before their turns))***