Functions can be defined in many ways, here are four ways to create the same function:

```
fun add(a, b) {
    return a + b;
}
```

```
var add = fun (a, b) {
    return a + b;
};
```

```
var add = fun (a, b) -> a + b;
```

```
fun add(a, b) -> a + b;
```

### Argument Lists
Sometimes you may want to create functions which accept a variable length of arguments. This can be done by prefixing the last argument with `...`. When the function is called, that argument will be an `array` of the values after the normal arguments.
```
fun add(a, b, ...nums) {
    var sum = a + b;
    foreach (var n in nums) {
        sum += n;
    }
    return sum;
}
```