[List comprehension](http://en.wikipedia.org/wiki/List_comprehension) is syntactic sugar for operations on [[sequences]]. For example, the following function:
<pre>
seq where(list, filter) {
    foreach (var <b>value in list</b>)
        if (<b>filter(value)</b>)
            yield <i><b>value</b></i>;
}
</pre>
could be rewritten as
<pre>
fun where(list, filter) -> [<i><b>value</b></i> : <b>value in list</b>, <b>filter(value)</b>];
</pre>

Any expression can be used as the output (before the colon). At least one input or condition is required.
