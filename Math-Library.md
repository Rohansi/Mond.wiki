## Exports
* [Math](#math)
  * [abs](#abs)
  * [acos](#acos)
  * [asin](#asin)
  * [atan](#atan)
  * [atan2](#atan2)
  * [ceiling](#ceiling)
  * [cos](#cos)
  * [cosh](#cosh)
  * [exp](#exp)
  * [floor](#floor)
  * [log](#log)
  * [max](#max)
  * [min](#min)
  * [round](#round)
  * [sign](#sign)
  * [sin](#sin)
  * [sinh](#sinh)
  * [sqrt](#sqrt)
  * [tan](#tan)
  * [tanh](#tanh)
  * [truncate](#truncate)
* [Random](#random)
  * [next](#next)
  * [nextDouble](#nextdouble)

## Math



## Random
`Random(): object`

Creates a new random number generator instance seeded with the current time.

`Random(seed: number): object`

Creates a new random number generator instance with the given seed.

### next
`next(): number`

Returns a random integer from 0 to 2,147,483,647.

`next(max: number): number`

Returns a random integer from 0 to `max-1`.

`next(min: number, max: number): number`

Returns a random integer from `min` to `max-1`.

### nextDouble
`nextDouble(): number`

Returns a random number from 0 to 1.
