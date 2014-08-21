### Scope
Mond uses block-level lexical scoping for named functions and variables declared with `var`. Undefined variables  currently resolve to globals.

```
var a = 1;

{
    var b = 2;
    print(b); // prints 2
}

print(a); // prints 1
print(b); // b is not accessible here, will read global
```
