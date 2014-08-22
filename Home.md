Welcome to the Mond wiki!

```
// Sequences
seq range(start, end) {
    for (var i = start; i <= end; i++)
        yield i;
}

// List Comprehension
fun where(list, filter) -> [x : x in list, filter(x)];
fun select(list, transform) -> [transform(x) : x in list];

fun toArray(list) {
    var array = [];

    foreach (var value in list) {
        array.add(value);
    }

    return array;
}

// Sequence Pipelining
return range(0, 1000)
       |> where(fun (x) -> x % 2 == 0)
       |> select(fun (x) -> x / 2)
       |> toArray();
```