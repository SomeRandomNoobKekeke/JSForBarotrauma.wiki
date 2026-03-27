There's a bunch of objects exposed to you, [these actually](https://github.com/SomeRandomNoobKekeke/JSForBarotrauma--DLC-testing-/blob/main/SharedProject/SharedSource/Exposed/EngineWrapper.Exposed.cs#L31-L54)

- host, xHost - magic, utils objects for interacting with C# types and objects, they are key, xHost is just better version of host, read about them [here](https://clearscript.clearfoundry.net/Reference/html/Methods_T_Microsoft_ClearScript_HostFunctions.htm)
- JS - exposes Stop, Start, Restart methods for interacting with the engine, Engine itself and its Global object, and OnStop event that's raised before JS.Stop
- Services - [this object](https://github.com/SomeRandomNoobKekeke/JSForBarotrauma--DLC-testing-/blob/main/SharedProject/SharedSource/Exposed/PluginServices.cs), it exposes those services from [Evil's example project ](https://github.com/FakeFishGames/ExamplesBaroPlugin/blob/master/SharedProject/SharedSource/Plugin.cs) 
- JSHook - wannabe LuaCs.Hook, it allows you to patch methods with harmony 
- Console - exposes Log, Warning, Error methods that writes in both consoles at once
- lib - mega object, contains all assemblies and types

## JSHook 

it exposes [prefix and postfix delegates](https://github.com/SomeRandomNoobKekeke/JSForBarotrauma--DLC-testing-/blob/main/SharedProject/SharedSource/JSHook.cs#L22-L23)

[AddPrefix](https://github.com/SomeRandomNoobKekeke/JSForBarotrauma--DLC-testing-/blob/main/SharedProject/SharedSource/JSHook.cs#L66)
and [AddPostfix](https://github.com/SomeRandomNoobKekeke/JSForBarotrauma--DLC-testing-/blob/main/SharedProject/SharedSource/JSHook.cs#L43) methods

Get MethodBase of with reflection from lib and convert your funcs to delagates with host.del method

At JS.Stop all hooks are cleared but you can do `RemovePrefix`, `RemovePostfix` and `RemoveAll` manually if you want



