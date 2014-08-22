### Mond calling C#   #
Functions matching the `MondFunction` delegate can implicitly cast to `MondValue` for use in scripts.

```csharp
var state = new MondState();
state["add"] = new MondFunction((_, args) => args[0] + args[1]);

var program = MondProgram.Compile("return global.add(1, 1);");
var result = state.Load(program);
```

### C# calling Mond
Mond functions can be called from C# with `MondState.Call`.

```csharp
var state = new MondState();
var program = MondProgram.Compile("global.add = fun (a, b) -> a + b;");
state.Load(program);

var result = state.Call(state["add"], 1, 1);
```
