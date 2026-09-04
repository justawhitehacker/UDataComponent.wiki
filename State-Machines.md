# What is State Machines?

<p align="center">
    <img src="https://github.com/justawhitehacker/UDataComponent/blob/UDataComponent-v2.0/img/StateMachine-Example.png" alt="Example" />
</p>

**[This image is from one of my simple project of Directional Walk in UE, using hybird C++ and Blueprints. With using State Machine]**

State Machine is a state that created with enumeration value or string, that showing the behavior of current system. State Machine is being showed as independent value, that resembles the system as if "Hey, currently I'm **Mad!**" or "Oh, I'm **Happy!**", those are state machines for emotions that resemble your current emotions. So, in programming, state machines are used to indicates the current "emotion" or behavior of this machine or system. Like locomotion systems in Roblox, that shown in Enum.HumanoidState. And those enumerations are showing the machine behavior of player's humanoid, like Running, Physics, Platform Stand, etc.

To make you more understand, this is example how did state machines work.
```lua
-- lua
local States = { Ready = 0, Running = 1, Stop = 2 } -- as if it's an enumeration
local Platform = workspace.Platform

local CurrentState = States.Ready -- resemble the current state

Platform.Touched:Connect(function(Hit)
    local Humanoid = Hit.Parent:FindFirstWhichIsA("Humanoid")

    if not Humanoid then return end
    if CurrentState ~= States.Ready then return end

    CurrentState = States.Running
end)

Platform.Destroyed:Connect(function()
    CurrentState = States.Stop
end)
```

From code above, first state of the machine is ***Ready***. Then, once I stepped onto the *Platform* part, the state will shift to ***Running***. And because of current state is already ***Running*** meanwhile to touch the part and change the state must be ***Ready***. The part will reject the request, because the state is not ***Ready***, and must be ***Ready*** to continue. When the part is destroyed, the state will shift to ***Stop***. State machines allow you to make sure that every steps in your code aren't overrided by unnecessary things.