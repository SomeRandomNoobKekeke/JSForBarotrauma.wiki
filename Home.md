So, mod does 3 things:

- It adds some commands to control js engine from barotrauma console
- It scans all enabled mods for "JS" folder, when it finds one it runs all js script in "JS/Autorun" folder with module resolver pointing to "JS" folder
- It accepts debugger connections

Basically you can interact with any C# objects and types and patch the game with [Harmony](https://github.com/BepInEx/HarmonyX/wiki)

Check [Example mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3693278472)

It uses ClearScript so also read [its docs](https://github.com/ClearFoundry/ClearScript?tab=readme-ov-file#documentation), api refs may contains rare sneaky js/c# examples, and if you're completely lost you can try digging in [its tests](https://github.com/ClearFoundry/ClearScript/blob/3f4e25e75c8d0564bea1484d0eb18134763aba09/ClearScriptTest/V8ModuleTest.cs#L50)