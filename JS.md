exposed JS object has

* Reload() - Reloads JS
* Stop() - Stop JS
* Start() - Starts JS
* Global - Global objects, you can set stuff there and it will be available in console and other modules
* Engine - V8ScriptEngine
* REPL - bool, is REPL mod enabled in console
* SetTimeout(Action action, int delay) - there's no built in setTimeout so use this for now, it uses c# tasks under the hood
* OnStop - ClearableEvent, it has Add(action), Remove(action), Clear(), Raise() methods, note that you don't need to clear anything, on JS.Stop all js hooks and objects are disposed