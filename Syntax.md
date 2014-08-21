* [Scope](#scope)
* [Object Initializer](#object-initializer)
* [Array Initializer](#array-initializer)
* [Constants](#constants)

### Scope
Mond uses block-level lexical scoping for named functions and variables declared with `var`. Undefined variables can optionally implicitly resolve to a global.

```
var a = 1;

{
    // curly braces create blocks

    var b = 2;
    print(b); // prints 2

    //var a = 5; // can't have an overlap, will error
}

print(a); // prints 1
//print(b); // undefined, will error
```

### Object Initializer
Objects can be created in expressions like this:
```
var obj = { a: 1, b: 2 };
print(obj.a); // prints 1
```

### Array Initializer
Arrays can be created in expressions like this:
```
var array = [1, 2, 3];
print(array[1]); // prints 2
```

### Constants
The following constants can be referenced from scripts:
* `global`
* `undefined`
* `null`
* `true`
* `false`
* `NaN`
* `Infinity`
