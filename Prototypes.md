Mond supports [prototype-based](http://en.wikipedia.org/wiki/Prototype-based_programming) inheritance which means an `object` can inherit the values from another `object`. This only affects value lookups with the `x.y` and `x[y]` operators.

The prototype value of an `object` can be accessed with [<code>Value.getPrototype</code>](Value-Functions#getprototype) and can be changed with [<code>Object.setPrototype</code>](Object-Functions#setprototype).

Prototypes can be used to implement class-like [object-oriented programming](http://en.wikipedia.org/wiki/Object-oriented_programming):
```
// constructor function
fun BaseClass() {
    return {
        getNumber: fun () -> 10,
        add: fun (x, y) -> x + y
    };
}

// constructor function
fun Class() {
    var base, this = {
        getNumber: fun () -> this.add(base.getNumber(), 5)
    };

    base = BaseClass();
    this.setPrototype(base);

    return this;
}

var instance = Class();
return instance.getNumber();
```