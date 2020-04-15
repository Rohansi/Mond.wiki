### Mond calling C# #
Functions matching the `MondFunction` delegate can implicitly cast to `MondValue` for use in scripts.

```csharp
var state = new MondState();
state["add"] = MondValue.Function((_, args) => args[0] + args[1]);

var result = state.Run("return global.add(1, 1);");
```

### C# calling Mond
Mond functions can be called from C# with `MondState.Call`.

```csharp
var state = new MondState();
state.Run("global.add = fun (a, b) -> a + b;");

var result = state.Call(state["add"], 1, 1);
```
