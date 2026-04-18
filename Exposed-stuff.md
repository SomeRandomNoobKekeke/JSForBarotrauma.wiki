There's a bunch of objects exposed to you, [these actually](https://github.com/SomeRandomNoobKekeke/JSForBarotrauma/blob/LuatraumaVersion/CSharp/Shared/Exposed/EngineWrapper.Exposed.cs#L31-L68)

- host, xHost - magic, utils objects for interacting with C# types and objects, they are key, xHost is just better version of host, read about them [here](https://clearscript.clearfoundry.net/Reference/html/Methods_T_Microsoft_ClearScript_HostFunctions.htm)
- JS - exposes Methods for interacting with the engine
- JSHook - wannabe LuaCs.Hook, it allows you to patch methods with harmony 
- Game - Currently only exposes IsClient, IsServer, IsSingleplayer, IsMultiplayer props
- Console - exposes Log, Warning, Error methods that writes in both consoles at once
- lib - mega object, contains all host assemblies and types
- modlib - contains all c# mod assemblies, including JSForBarotrauma

also there's 
- GetMethod(path) - global func that gets MethodBase by string path, so `GetMethod("Barotrauma.GameMain.Update")` == `xHost.typeOf(lib.Barotrauma.GameMain).GetMethod("Update", lib.HarmonyLib.AccessTools.all)`, it can accept BindingFlags as second arg, but you can't combine them naturally in js, combinable flags is still wip