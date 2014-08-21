[List comprehension](http://en.wikipedia.org/wiki/List_comprehension) is syntactic sugar for operations on sequences. For example, the following function:
```
seq where(list, filter) {
    foreach (var x in list)
        if (filter(x))
            yield x;
}
```
could be rewritten as
```
fun where(list, filter) -> [x : x in list, filter(x)];
```
