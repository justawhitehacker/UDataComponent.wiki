<p align="center">
   <img src="https://github.com/justawhitehacker/UDataComponent/blob/UDataComponent-v2.0/img/UDC-Info-Unremoved.jpg" alt="UDataComponent Info" style="height: 300px; width: 100px;" />
</p>

**[This image is my creation with *Canva* to visual Info in UDC]**

Info or _Info-Level_ in UDataComponent is a level where a datastore contains all records in one place, and being the builder of systems before any records doing their actions. In Info, there are so many configurations and internal set-ups. Those configurations are leading you to a good system if you didn't make any mess in builder configurations inside of Info.

Info also contains Queues, System dictionaries, listener tables, boolean flags for absolute machine jobs, and the profile tables that will help you to access same info in another script without minding any changes, in order to only access. This is also can be imagine as "Home for All Records", where all records working depends of their current Info. 

Better configurations in Info, will lead to a better system for your games. That's why Info is the first one that you can access before go to record.

***((NOTE: Info is same as GetDataStore, but in UDC Context, it means Records Container.))***

One thing that you should to know is, that you can't load or modify the data of a record explicitly in Info-Level. Like what I said, this is just Records Container, meanwhile you should access a current record of a player, so you can modify or load.

Simple Code for How to Access Info-Level:
```luau
local UDataComponent = require(PATH.TO.UDataComponent) -- UDC Level

local Info = UDataComponent.InDataInfo("PlayerData") -- this is Info-Level
```

From the code above, firstly we will access UDC Level or the module before went to Info-Level. After that, we will access Info-Level with name "PlayerData". This Info contains all records within PlayerData Info. And in that level, there are configurations in-place that you can set before accessing player's record.

To know better, there are data types that I've setted inside. For Info-Level, the data type is named as "UDCInfo", or UDataComponent-Info.

***((WARNING: DON'T EVER MESS WITH INTERNAL MEMBERS, TAGGED WITH PREFIX "_" OF ALL MEMBERS!))***