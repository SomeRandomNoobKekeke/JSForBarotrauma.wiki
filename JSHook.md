it exposes 3 delegates (lol):

```c#
    public delegate void JSPostfix(object __instance, LilParamTable __args, FakeRefObject __result);
    public delegate bool JSPrefix(object __instance, LilParamTable __args, FakeRefObject __result);
    public delegate Exception JSFinalizer(object __instance, LilParamTable __args, FakeRefObject __result, Exception __exception);
```

And 3 PatchTrackers:
```c#
    public static PatchTracker<JSPrefix> Prefixes { get; } = new()
    public static PatchTracker<JSPostfix> Postfixes { get; } = new()
    public static PatchTracker<JSFinalizer> Finalizers { get; } = new()
```

You can add and remove patches with their
```c#
    public int Add(MethodBase original, DelegateT patch)
    public void Remove(MethodBase original, int ID)
```

Example:
```JS
JSHook.Postfixes.Add(
  xHost.typeOf(lib.Barotrauma.SettingsMenu).GetConstructors(lib.HarmonyLib.AccessTools.all)[0],
  new JSHook.JSPostfix(function (instance, args, result) {
    Console.Log("nope")
    instance.Close()
  })
)
```
Add method returns int HookID, you need to pass the same id to unpatch it

At JS.Stop all hooks are cleared, also you can clear individual PatchTrackers and the whole JSHook with Clear method

`LilParamTable __args` is IPropertyBag, you can use it as normal js objects, it contains args by name and index, if you change them they will be changed in the real method

`FakeRefObject __result` is the method result, you need to access it by "Value", like this `__result.Value = "bruh"`

`Exception __exception` in finalizers is not "ByRef", you need to always return either Exception or null