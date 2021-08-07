C# classes can easily be used from Mond with the Binding API. The Binding API generates functions which check the types of parameters before entering your code. If the wrong types are given, an exception will be thrown.

By default the bindings are generated with expression trees. If this causes problems, an alternate function binder can be enabled by compiling Mond with `NO_EXPRESSIONS` defined.

### Example

To bind the following class we must use the `MondModule`, `MondClass`, `MondConstructor` and `MondFunction` attributes to mark things that need to be bound. `MondModule`, `MondClass`, and `MondFunction` accept an optional name parameter if the function should be exposed with a different name.

You should use `MondModule` for static classes like `System.Math`.

```csharp
[MondClass]
class Person
{
    [MondFunction] // will bind as getName()
    public string Name { get; private set; }

    [MondConstructor]
    public Person(string name)
    {
        Name = name;
    }

    [MondFunction]
    public void Speak(string words)
    {
        Console.WriteLine("{0} says: {1}", Name, words);
    }
}
```

The `MondClassBinder.Bind` function generates the bindings for classes. It returns the constructor function but can also return the prototype object for the class as well.
```csharp
state["Person"] = MondClassBinder.Bind<Person>(state);
```

That's all you need to do to bind a simple class. It can now be used from Mond like this:
```
var brian = global.Person("Brian");
brian.speak("hi my name is " + brian.getName());
```

If `Person.Speak` is called with the wrong arguments an exception will be thrown:
```csharp
brian.speak(123);
/* or */ brian.speak("hi!", 123);

// Person.speak: argument types do not match any available functions
// - speak(string)
```

### Supported Types
| C# Type Name                                                         | Mond Type Name          |
|----------------------------------------------------------------------|-------------------------|
| `bool`                                                               | `bool`                  |
| `double`, `float`, `int`, `uint`, `short`, `ushort`, `sbyte`, `byte` | `number`                |
| `string`                                                             | `string`                |
| `MondValue`                                                          | anything                |
| classes marked with `MondClass`                                      | `object`                |
| `params MondValue[]`                                                 | the remaining arguments |
| `MondState`                                                          | the state the function was called from |
| `[MondInstance] MondValue`                                           | `object` that contained the function |
