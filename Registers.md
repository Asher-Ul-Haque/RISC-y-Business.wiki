# DOCUMENTATION FOR REGISTERS

---

The Register struct represents a 32-bit register with an ABI name and a 5-bit address. The RegisterFile struct is an array of registers.

## Table of Contents

- [Register Struct](#register-struct)
- [RegisterFile Struct](#registerfile-struct)
- [Initialization and Deallocation](#initialization-and-deallocation)
- [Access Functions](#access-functions)
- [Utility Functions](#utility-functions)

---

## `REGISTER STRUCT`

- Represents a 32-bit register with an ABI name and a 5-bit address.

---

## `REGISTERFILE STRUCT`

- Represents an array of 32 registers.

---

## Initialization and Deallocation

#### `RegisterFile* init()`

Creates and initializes a RegisterFile structure with all registers set to 0.

#### `void deallocateRegisters(RegisterFile *REGISTER_FILE)`

Frees the memory allocated for the RegisterFile structure.

---

## Access Functions

#### `Register* getRegister(RegisterFile *REGISTER_FILE, const char* ABI)`

Returns a pointer to the register with the specified ABI name.

#### `const char* getABI(RegisterFile *REGISTER_FILE, unsigned int index)`

Returns the ABI name of the register at the specified index.

#### `const Bit* getAddress(RegisterFile *REGISTER_FILE, const char* ABI)`

Returns a pointer to the address of the register with the specified ABI name.

---

## Utility Functions

#### `unsigned int hash(const char* abiName)`

Generates a hash value for the given ABI name to determine the index of the register in the RegisterFile array.

#### `void setRegisterValue(Register *REGISTER, const Bit BITS[REGISTER_SIZE])`

Sets the value of a register using the provided array of bits.

#### `void setBit(Register *REGISTER, unsigned int INDEX, const Bit *BIT)`

Sets the value of a specific bit in the register.

#### `void printRegister(const Register *REGISTER)`

Prints the contents of a register.

#### `void printRegisterFile(const RegisterFile *REGISTER_FILE)`

Prints the contents of the entire register file.

