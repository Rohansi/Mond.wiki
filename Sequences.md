Sequences are defined like [[functions|Functions]] but they do not support the expression syntax (`fun (a, b) -> a + b`).

```
seq oneToTen() {
    for (var i = 1; i <= 10; i++)
        yield i;
}
```

Multiple values can be returned from sequences by executing `yield <value>`. The sequence can be terminated by executing `yield break`.

### Consumption
Sequences can be used with the [[foreach loop|Loops#foreach]] or by manually calling the functions sequences define. The following are equivalent:

```
foreach (var i in oneToTen()) {
    print(i);
}
```

```
var e = oneToTen().getEnumerator();
while (e.moveNext()) {
    var i = e.current;

    print(i);
}
```
