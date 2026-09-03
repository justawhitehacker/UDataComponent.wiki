Before I introduce you with UDC's features, here is why I created UDataComponent... sorry if I have a bad grammar, it's not an AI generated, nor translation.

Since my indie-experience in Roblox Studio that starts from my little age, 9 y.o. I had interested with systems in every games that I played. Before I was playing Roblox, some guys were introducing me with a cute, sandbox game, Roblox, in 2015. Because I was interested, I started to play Roblox, and Lumber Tycoon 2 was my first game.

Because of that, I have learned many things about game systems, but didn't know how it works yet. So, I decided to play-a-little with Roblox Studio, and I got overwhelmed in that time. But, as times passed, I understood of how it works, eventually still suck at coding. But, after I stepped into junior highschool time, I stopped coding and learning computer things because my reckless-mind in that time thought if coding were just making me look like a nerd. After graduated from junior highschool, I played a game... that really changed my life. Doors. Complex Procedural Generator games. In that time, I finally understood how a game is working.

So, in the moment, I decided to learn programming language. And my first language is C++. Though it was very hard and I was struggling in that moment, but slowly I understood about C++ environtments. And after that, I came back to learn Roblox Studio. With a new start, I finally understood of Roblox Studio's environtment and programming, and I started to made many simple and silly projects. Not only Roblox Studio, I also learned Unity with C#. Learning those game engines in the same time really made always burn-out, but eventually I adapted.

Because I love C++, I decided to move from Unity, into Unreal Engine, using C++, and sometimes Blueprint (rarely, unless if its animation). And in the time, I learned Unreal Engine in C++ and making projects. And having advanced knowledge in Roblox Studio, and I growth everytime I saw and learned something... until now.

So lets back to our main topic.

# Why did I create UDataComponent?

Simply, because I'm making a game right now, in Roblox Studio. To get some professional-experiences and of course, Money!

I made UDataComponent by matching what I'll need in my game, if my game doesn't need it, I don't make it. If my game need it, I'd make it. So simply, ### because of what my game'll need in future ###. Instead using battle-tested, and proven data modules, like ProfileService (ProfileStore newer) or DataStore2. But I saw that those modules are not satisfying for my game's needs. So, I decided to make my own. With adopting some of my projects, and built-in frameworks from Unreal Engine, and simplified advanced backend concepts, I made this module with those adaptations.

Concurrency is what advanced in my module, because my module handles many players in once, with multi-servers working together. Preventing from another server to commit the data, and anonymous player to edit the claimed data.

# "What if I preferred another module than yours?"

Well, if you asked that question, the answer is... it's okay. I knew that all creations will be used by what you need. If you need a simple, fast, and easy data handling, just use DataStore2. If you wanted a secure, but still with simple environtment, just use ProfileService or ProfileStore. So, everything what you'll use based of what you need.

But, if you want really-secure, features-rich, and advanced concurrent system data handling, I'll consider you to use my module, UDataComponent. All what you need for your games, you can find in this module. Simple projects, Small games, Mid games, or even Big games. 

# What's difference between ProfileStore and UDataComponent?

ProfileStore utilizes session-locking and interval auto-save to handles the data, when the server shutdown or player leaving the server, it uses standard data saving entry when the profile is released or server died. But to create critical-session systems, like trading-system, automatic-parallel data modification, etc. You need to create those all from scratch, which potentially could make you burning out, or codes messy in aesthetically. Also, profile.Data in ProfileStore is mutable, so you can change or write the table, and the autosave will handle the data commits.

And, ProfileStore uses "Profile" as main data of player.
UDataComponent uses "Record" as main data of player, as if the player was having data history that recorded.

UDataComponent also utilizes session-locking and interval auto-save to handle data, but not only that. The data that you saved or write normally will enqueued into concurrent queue, that UDC will handle automatically, with saving DataStore budgets, and preventing request drops after further requests. Also, UDataComponent prevents other servers to claim or write the data meanwhile the record had been claimed by a server. Also, the data will be locked by ownership. Once you bind a player into the record that hadn't been claimed by someone, the player will hold the data forever, and other players that tried to claim will be prevented. And, in UDataComponent, record.Data is immutable, and read-only field. You only can use record.Data to read the loaded data without able to change it explicitly. To edit the data, just use Write() that utilizes validation, mutexes, and parallelism.

Also, UDataComponent gives you built-in critical-session systems, like trading-system, data validations, automatic-parallelism, mutexes, atomic, and secure systems.

# Is UDataComponent just a "DataStore2 v2.0"?

Well, this question is depends on yours. You can say it, or you can't say it. Even though you can't prove it. Every frameworks in Roblox has their own places. Like what I said, for simple, fast, and easy data handling, just use DataStore2. For secure, but still with simplicity, just use ProfileService/ProfileStore. And if you want a full-control, advanced securities and concurrency, use UDataComponent.