Custom libraries can be defined to declare your own built-ins such as `printLn`. These never need to be `require()`'d and do not need to be accessed through the `global` object.

You will need to define a class which implements the `IMondLibrary` interface. This should generate whatever bindings are needed for a `MondState` and provide which names to expose the built-ins as.

```csharp
 public class MyAwesomeLibrary : IMondLibrary 
 {
     public IEnumerable<KeyValuePair<string, MondValue>> GetDefinitions(MondState state)
     {
         var boundPerson = MondClassBinder.Bind<Person>(state);
         yield return new KeyValuePair<string, MondValue>("Person", boundPerson);
     }
 }
```

The above implementation binds a `Person` class using the [[Binding-API]] and then instructs Mond to make it accessible using the `Person` built-in.

The `MyAwesomeLibrary` library must be added to a `MondState` in order for it to be used.

```csharp
var state = new MondState
{
    Libraries =
    {
        new MyAwesomeLibrary(),
    }
};
```

This newly constructed `MondState` instance will have the `Person` built-in defined so we can write scripts like this:

```csharp
var brian = Person("Brian"); // note: no global!
brian.speak("hi my name is " + brian.getName());
```

Mond libraries can also support configurations to support different scenarios if needed. Some of the standard Mond libraries support a few configurations, such as where `printLn` should print, how to load modules with `require`, etc.

```csharp
state.Libraries.Configure(libraries =>
{
    var myLibrary = libraries.Get<MyAwesomeLibrary>();
    // todo: set properties on it
});
```