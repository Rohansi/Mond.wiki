All values will, by default, have the following functions defined.
* [getType](#gettype)
* [toString](#tostring)
* [serialize](#serialize)
* [getPrototype](#getprototype)

### getType
`getType(): string`

Returns the value's [[type|Types]] as a string.

### toString
`toString(): string`

Converts the value to a string. Will use the `__string` [[metamethod|Metamethods]] if available.

### serialize
`serialize(): string`

Serializes the value to a JSON-like `string`. Will use the `__serialize` [[metamethod|Metamethods]] if available.

### getPrototype
`getPrototype(): any`

Returns the [[prototype|Prototypes]] for the value.
