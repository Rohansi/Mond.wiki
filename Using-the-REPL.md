The Mond REPL ([read-eval-print-loop](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop)) allows you to quickly test scripts by writing them line-by-line into a console.

There are a few important things to know when using the REPL:
* Semicolons are still required (might change in the future)
* You can display values by returning them
* You can prefix lines with `=` to return a value
* All declarations that aren't in a `fun` or `seq` will be put into the global object (including `const`)
* Undefined variables will resolve to values in the global object
