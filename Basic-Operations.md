#  Basic Operations

This page covers basic XCSL operations that can be performed on data.  The definitions for these operations are always included with a standard XCS installation.

***

### Table of Contents

* [Arithmetic](#integer-arithmetic)
* [Bitwise Operators](#bitwise-operations)
* [Logical Operators](#logical-operations)
* Character/String Operations
* List Operations

***

### Arithmetic

For the sake of consistency/usability, all literal arithmetic will result in the value: `8`

##### Addition

Literals<br>
`4 + 4`

Variables<br>
`x + y`

##### Subtraction

Literals<br>
`11 - 3`

Variables<br>
`x - y`

##### Multiplication

Literals<br>
`4 * 2`

Variables<br>
`x * y`

##### Division (Quotient)

Literals<br>
`16 / 2`

Variables<br>
`x / y`

##### Division (Remainder)

Literals <br>
`17 % 9`

Variables<br>
`x % y`

***

### Bitwise Operations

##### Shift Bits Left

Literals<br>
`1 << 3`

Variables<br>
`x << y`

##### Shift Bits Right

Literals <br> 
`16 >> 1`

Variables<br>
`x >> y`

##### Bitwise And

Literals<br>
`15 & 8`

Variables<br>
`x & y`

##### Bitwise Or

Literals<br>
`8 | 0`

Variables<br>
`x | y`

##### Bitwise Exclusive Or (Xor)

Literals<br>
`15 ^ 7`

Variables<br>
`x ^ y`

***

### Logical Operations

Logical operations always result in `True` or `False`. For demonstration purposes, the result of all literal operations will be `True`.

##### Logical And

Literals<br>
`True && True`

Variables<br>
`x && y`

##### Logical Or

Literals<br>
`True || False`

Variables<br>
`x || y`

##### Logical Xor

Literals<br>
`False ^^ True`

Variables<br>
`x ^^ y`

##### Less Than

Literals<br>
`3 < 5`

Variables<br>
`x < y`

##### Less Than or Equal To

Literals<br>
`5 <= 5`

Variables<br>
`x <= y`

##### Greater Than

Literals<br>
`7 > 5`

Variables<br>
`x > y`

##### Greater Than or Equal To

Literals <br>
`6 >= 6`

Variables<br>
`x >= y`

##### Equal To

Literals <br>
``False == False``<br>
`1 == 1`

Variables<br>
`x == y`

##### Not Equal To

Literals <br>
`True != False`<br>
`1 != 2`

Variables <br>
