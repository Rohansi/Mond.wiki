String values have the following methods defined.
* [charAt](#charat)
* [contains](#contains)
* [endsWith](#endswith)
* [indexOf](#indexof)
* [insert](#insert)
* [lastIndexOf](#lastindexof)
* [replace](#replace)
* [split](#split)
* [startsWith](#startswith)
* [substring](#substring)
* [toUpper](#toupper)
* [toLower](#tolower)
* [trim](#trim)
* [length](#length)
* [getEnumerator](#getenumerator)

### charAt
`String charAt(Number index)`

Returns the character in the string at the index.

### contains
`Bool contains(String value)`

Returns true if the value occurs within the string.

### endsWith
`Bool endsWith(String value)`

Returns true if the string ends with the value.

### indexOf
`Number indexOf(String value)`

Returns the index of the first occurrence of the value in the string, or -1 if it was not found.

### insert
`String insert(Number index, String value)`

Returns a new string with the value inserted at the given index.

### lastIndexOf
`Number lastIndexOf(String value)`

Returns the index of the last occurrence of the value in the string, or -1 if it was not found.

### replace
`String replace(String oldValue, String newValue)`

Returns a new string where all occurrences of the old value are replaced with the new value.

### split
`Array split(String separator)`

Splits the string at every occurrence of the separator and returns an array of strings.

### startsWith
`Bool startsWith(String value)`

Returns true if the string starts with the value.

### substring
`String substring(Number startIndex)`

Returns part of the string starting at the given index, or an empty string if the starting index is invalid.

`String substring(Number startIndex, Number length)`

Returns part of the string starting at the given index, up to a maximum length. Will return an empty string if the range is invalid.

### toUpper
`String toUpper()`

Returns a new string with all characters changed to uppercase.

### toLower
`String toLower()`

Returns a new string with all characters changed to lowercase.

### trim
`String trim()`

Returns a new string with leading and trailing whitespace characters removed.

### length
`Number length()`

Returns the number of characters in the string.

### getEnumerator
`Object getEnumerator()`

Returns an enumerator for iterating over characters in the string. Values will be returned as 1-length strings.