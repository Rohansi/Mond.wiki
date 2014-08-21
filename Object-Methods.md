Object values have the following methods defined.
* [add](#add)
* [clear](#clear)
* [containsKey](#containskey)
* [containsValue](#containsvalue)
* [remove](#remove)
* [length](#length)
* [getEnumerator](#getenumerator)

The methods that return Object just return the object they acted on, not a new value. This enables calls to be chained like this: `{}.add('a', 1).add('b', 2)`

### add
`Object add(Any key, Any value)`

Adds or overwrites a key-value pair in the object.

### clear
`Object clear()`

Removes all values from the object, including any user-defined `prototype` value.

### containsKey
`Bool containsKey(Any key)`

Returns true if the object contains the given key.

### containsValue
`Bool containsValue(Any value)`

Returns true if the object contains the given value.

### remove
`Object remove(Any key)`

Removes a key-value pair from the object.

### length
`Number length()`

Returns the number of key-value pairs defined in the object. This does not include values inherited from the prototype.

### getEnumerator
`Object getEnumerator()`

Returns an enumerator for iterating over values defined in the object. Values will be returned as key-value pair objects: `{ key: 'age', value: 12 }`
