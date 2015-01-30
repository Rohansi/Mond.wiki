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
  * [PI](#pi)
  * [E](#e)
* [Random](#random)
  * [next](#next)
  * [nextDouble](#nextdouble)

## Math
The Math object contains the following functions.

### abs
`abs(value: number): number`

### acos
`acos(d: number): number`

### asin
`asin(d: number): number`

### atan
`atan(d: number): number`

### atan2
`atan2(x: number, y: number): number`

### ceiling
`ceiling(d: number): number`

### cos
`cos(d: number): number`

### cosh
`cosh(d: number): number`

### exp
`exp(d: number): number`

### floor
`floor(d: number): number`

### log
`log(d: number): number`

### max
`max(x: number, y: number): number`

### min
`min(x: number, y: number): number`

### round
`round(d: number): number`

### sign
`sign(d: number): number`

### sin
`sin(d: number): number`

### sinh
`sinh(d: number): number`

### sqrt
`sqrt(d: number): number`

### tan
`tan(d: number): number`

### tanh
`tanh(d: number): number`

### truncate
`truncate(d: number): number`

### PI
The mathematical constant PI.

### E
The mathematical constant E.

## Random
`Random(): object`

Creates a new random number generator instance seeded with the current time.

`Random(seed: number): object`

Creates a new random number generator instance with the given seed.

### next
`next(): number`

Returns a random integer from 0 to 2,147,483,647.

`next(max: number): number`

Returns a random integer from 0 to `max`-1.

`next(min: number, max: number): number`

Returns a random integer from `min` to `max`-1.

### nextDouble
`nextDouble(): number`

Returns a random number from 0 to 1.
