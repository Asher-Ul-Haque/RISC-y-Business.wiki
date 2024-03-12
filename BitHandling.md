# DOCUMENTATION FOR BIT HANDLING

***

The Bit struct and its related operations form the backbone of the simulator. It is used by registers, instructions, memory etc.

## Table of Contents

* [The Bit struct](#struct-bit)
* [Creation Functions](#creation-functions)
* [Boolean Functions](#boolean-functions)
* [Arithmetic Functions](#arithmetic-functions)
* [Decimal Binary conversion Functions](#decimal-binary-conversion-functions)

***

## `STRUCT BIT`
 - It is a struct with just one boolean value of 1 bit.
 - If you set the bit to more than 1, the bit sets itself to 1.

***

## Creation Functions

#### `Bit* makeBit(bool VALUE)`

Creates and returns a pointer to a `Bit` structure with the specified boolean value.

#### `Bit* createBitArray(unsigned short SIZE)`

Creates and returns an array of `Bit` structures with the specified size.

***

## Boolean Functions

#### `Bit AND(const Bit* BIT_1, const Bit* BIT_2)`

Performs a bitwise AND operation between two `Bit` structures and returns the result.

#### `Bit OR(const Bit* BIT_1, const Bit* BIT_2)`

Performs a bitwise OR operation between two `Bit` structures and returns the result.

#### `Bit XOR(const Bit* BIT_1, const Bit* BIT_2)`

Performs a bitwise XOR operation between two `Bit` structures and returns the result.

#### `Bit NAND(const Bit* BIT_1, const Bit* BIT_2)`

Performs a bitwise NAND operation between two `Bit` structures and returns the result.

#### `Bit NOR(const Bit* BIT_1, const Bit* BIT_2)`

Performs a bitwise NOR operation between two `Bit` structures and returns the result.

#### `Bit NOT(const Bit* BIT)`

Performs a bitwise NOT operation on a `Bit` structure and returns the result.

#### `Bit* bitwiseOR(const Bit* BIT_ARRAY_1, const Bit* BIT_ARRAY_2, unsigned short SIZE)`

Performs a bitwise OR operation between two arrays of `Bit` structures and returns the result.

#### `Bit* bitwiseXOR(const Bit* BIT_ARRAY_1, const Bit* BIT_ARRAY_2, unsigned short SIZE)`

Performs a bitwise XOR operation between two arrays of `Bit` structures and returns the result.

#### `Bit* bitwiseNOT(const Bit* BIT_ARRAY, unsigned short SIZE)`

Performs a bitwise NOT operation on an array of `Bit` structures and returns the result.

***

## Arithmetic Functions

#### `void incrementBitArray(Bit* BIT_ARRAY, unsigned short SIZE)`

Increments an array of `Bit` structures by 1.

#### `void decrementBitArray(Bit* BIT_ARRAY, unsigned short SIZE)`

Decrements an array of `Bit` structures by 1.

#### `Bit* ADD(Bit* BIT_ARRAY_1, Bit* BIT_ARRAY_2, unsigned short INPUT_ARRAY_SIZE, unsigned short OUTPUT_ARRAY_SIZE)`

Performs binary addition on two arrays of `Bit` structures and returns the result.

#### `Bit* SUB(Bit* BIT_ARRAY_1, Bit* BIT_ARRAY_2, unsigned short INPUT_ARRAY_SIZE, unsigned short OUTPUT_ARRAY_SIZE)`

Performs binary subtraction on two arrays of `Bit` structures and returns the result.

#### `Bit* MUL(Bit* BIT_ARRAY_1, Bit* BIT_ARRAY_2, unsigned short INPUT_ARRAY_SIZE, unsigned short OUTPUT_ARRAY_SIZE)`

Performs binary multiplication on two arrays of `Bit` structures and returns the result.

***

## Decimal Binary conversion Functions

#### `Bit* toUnsignedBitArray(int decimal, unsigned short SIZE)`

Converts an unsigned decimal integer to an array of `Bit` structures.

#### `Bit* toSignedBitArray(int decimal, unsigned short SIZE)`

Converts a signed decimal integer to an array of `Bit` structures.

#### `int toDecimal(const Bit* BIT_ARRAY, unsigned short SIZE, bool IS_SIGNED)`

Converts an array of `Bit` structures to a decimal integer.

