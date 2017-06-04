Decorators are special functions that wrap other functions to add or change behavior.

```
fun deprecated(function, message) {
    var firstCall = true;

    return fun(...args) {
        if (firstCall) {
            printLn("deprecated: " + message);
            firstCall = false;
        }

        return function(...args);
    }
}

@deprecated("example() will be removed in a future version")
fun example() {
    printLn("hello");
}
```

### Usage
Decorators can be applied to any named function or sequence. Multiple decorators can be used on the same function and are called in order.

```
@x
@x.y
@x.y(z)
fun add(a, b) -> a + b;
```