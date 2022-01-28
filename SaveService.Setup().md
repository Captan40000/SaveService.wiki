## Primary Function
### Use this at all times needed.

Setup() Is used to make the SaveService, if you have the modules to. If SaveService already exists, it will not work. You should make a script that uses this function independently. A example:

`local Module = require(game:GetService("ServerScriptService"):WaitForChild("SaveService"))`

`local TestSetup = Module.Setup()`

You can use this script in ServerScriptService. You can have it delete the script once done, because it should be useless after calling Setup(). If you have values needed that aren't made on setup, such as leaderstats, you cannot currently fix this, other then using another script to track it.