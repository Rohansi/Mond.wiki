Object values have the following methods defined.
* [length](#length)
* [getEnumerator](#getenumerator)

### length
`Number length()`

Returns the number of key-value pairs defined in the object. This does not include values inherited from the prototype.

### getEnumerator
`Object getEnumerator()`

Returns an enumerator for iterating over values defined in the object. Values will be returned as key-value pair objects: `{ key: 'age', value: 12 }`
