### Scope
Mond uses block-level lexical scoping for named functions and variables declared with `var`. Undefined variables can optionally implicitly resolve to a global.

```
var a = 1;

{
    var b = 2;
    print(b); // prints 2

    //var a = 5; // can't have an overlap, will error
}

{
    var b = 3;
    print(b); // prints 3
}

print(a); // prints 1
//print(b); // undefined, will error
```
