Libraries can be loaded into states by using the `MondLibraryManager` class. For example, if we only want the math and print functions we would create a library manager like this:

```csharp
var libraryManager = new MondLibraryManager
{
    new MathLibraries(),
    new ConsoleOutputLibraries()
};

var state = new MondState();
```

To load the libraries into a state, use `libraryManager.Load(state)`.

Some libraries have properties that can be changed. The ConsoleOutput library has an option to change where output is sent. To access this we need to use a configuration function, which can either be set for all `Load` calls (with `libraryManager.Configure`) or just one.

```csharp
var state = new MondState();

libraryManager.Load(state, libraries =>
{
    var consoleOutput = libraries.Get<ConsoleOutputLibrary>();

    consoleOutput.Out = new StreamWriter("output.txt")
    {
        AutoFlush = true
    };
});
```

The library manager also provides a definition string for the libraries' exports so they can be accessed without using the `global` object.

```csharp
var program = MondProgram.Compile(libraryManager.Definitions + @"
    printLn('hello world');
");

state.Load(program);
```
