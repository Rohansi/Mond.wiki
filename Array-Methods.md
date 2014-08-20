Array values have the following methods defined.
* [add](#add)
* [clear](#clear)
* [contains](#contains)
* [indexOf](#indexof)
* [insert](#insert)
* [lastIndexOf](#lastindexof)
* [remove](#remove)
* [removeAt](#removeat)
* [length](#length)
* [getEnumerator](#getenumerator)

The methods that return Array just return the array they acted on, not a new value. This enables calls to be chained like this: `[].add(1).add(2).add(3)`

### add
`Array add(Any item)`

Adds item to the end of the array.

### clear
`Array clear()`

Removes all items from the array.

### contains
`Bool contains(Any item)`

Returns true if the array contains item.

### indexOf
`Number indexOf(Any item)`

Returns the index of the first occurrence of the item in the array, or -1 if it was not found.

### insert
`Array insert(Number index, Any item)`

Inserts the item into the array at the given index.

### lastIndexOf
`Number lastIndexOf(Any item)`

Returns the index of the last occurrence of the item in the array, or -1 if it was not found.

### remove
`Array remove(Any item)`

Removes the first occurrence of the item from the array.

### removeAt
`Array removeAt(Number index)`

Removes the item at the given index from the array.

### length
`Number length()`

Returns the number of items in the array.

### getEnumerator
`Object getEnumerator()`

Returns an enumerator for iterating over values in the array.