# Data Types
* 8 Data types
> 1. number for numbers of any kind: integer or floating-point, integers are limited by ±253.
> 2. bigint is for integer numbers of arbitrary length.
> 3. string for strings. A string may have zero or more characters, there’s no separate single-character type.
> 4. boolean for true/false.
> 5. null for unknown values – a standalone type that has a single value null.
> 6. undefined for unassigned values – a standalone type that has a single value undefined.
> 7. object for more complex data structures.
> 8. symbol for unique identifiers.
* Dynamically Typed (variable is not attached to any data-type, it can be a number and then can be save as string, etc.)

# Conversions
### Numeric Conversions
> 1. undefined - NaN
> 2. null - 0
> 3. true / false - 1 / 0
> 4. string - The string is read “as is”, whitespaces from both sides are ignored. An empty string becomes 0. An error gives NaN.

### Boolean Conversion
> 1. 0, null, undefined, NaN, "" - false
> 1. any other value -true