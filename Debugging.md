Debugging can be enabled by switching your state to generate full debug information and setting the `Debugger` property.

```csharp
state.Options.DebugInfo = MondDebugInfoLevel.Full;
state.Debugger = new MondRemoteDebugger(1597);
```

Scripts that do not have full debug information will not support debugging with `MondRemoteDebugger`.

After setting the state's debugger you can run your scripts normally and attach to it from Visual Studio Code using [the Mond VSCode extension](https://marketplace.visualstudio.com/items?itemName=Rohansi.mond-vscode).

After attaching you should see something like this:
![VSCode Debugger](https://i.imgur.com/zRKKSGv.png)