# DOCUMENTATION FOR REGISTERS
_to see more about register check the ISA_

***

### `MACROS`
 - REGISTER_COUNT : the total number of registers. Set to 32
 - REGISTER_SIZE  : number of bits in a register. Set to 32.

### `REGISTER AND REGISTER FILE STRUCTS`
 - A register is just an array of 32 bits and a ABI
 - A register file is an array of registers

### `ABI (Application Binary Interface)`
 - The abi for the registers is a static and const array of char* (strings). Each register has a unique abi
 - A simple hash function is taken for lookup by abi name for a register. The function is like so:
   - initialise the hash to 0
   - for each character in the abi left shift by 5 bits
   - add the ascii value of the current character
   - take the modulo REGISTER_COUNT to ensure that it can be used as an index

### `FUNCTIONS`
 - **`Init`**
   - `Arguments` : None
   - `Returns` : RegisterFile pointer
   - Allocates memory once for all registers, and then chunks that memory for all register. Gives each register its ABI and initialises all bits of all registers to 0. Throws **error** if fail to allocate memory.

 - **`deallocateRegisters`**
   - `Arguments` : RegisterFile pointer
   - `Returns` : None
   - Frees the memory for all registers in the register file

 - **`getRegsiter`**
   - `Arguments` : RegisterFile pointer, constant char pointer (String)
   - `Returns` : Register pointer
   - Searches the register int he register file by ABI in O(1) time and returns the register by pointer. returns **NULL** if not found.

### `TESTING`
 - The compilation was done in linux using gnu gcc compiler for C.
 - Compile command: `gcc -o test1 testing_1.c ../../src/register/registers.c` assuming directory is the registerTesting directory
 - Test0 was done and successful. The expected result is all 32 registers listed and all bits in all registers set to 0.
 - Test1 was done and successful. The expected result is all 32 registers,found by ABI in the registerFile listed by ABI and all bits set to 0.