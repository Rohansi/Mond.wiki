In order to run Mond scripts you need two things, the virtual machine state and a compiled script.
```csharp
var state = new MondState();
var program = MondProgram.Compile("return 1 + 1;");
```

The program can then be loaded into the state.
```csharp
var result = state.Load(program);
```

All values can be converted to a string using its `Serialize` function.
```csharp
Console.WriteLine(result.Serialize());
```

Globals can be accessed with the state's indexer.
```csharp
state["a"] = 10;

program = MondProgram.Compile("global.b = global.a * global.a;");
state.Load(program);

Console.WriteLine(state["b"].Serialize());
```
