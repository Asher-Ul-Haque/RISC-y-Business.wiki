# DOCUMENTATION FOR MEMORY

---

The Memory struct represents the memory of the RISC-V simulator, divided into program, stack, and data memory sections.

## Table of Contents

- [Macros](#macros)
- [MemoryCell Struct](#memorycell-struct)
- [Memory Struct](#memory-struct)
- [Allocation and Deallocation](#allocation-and-deallocation)
- [Access Functions](#access-functions)
- [Stack Memory Functions](#stack-memory-functions)
- [Data Memory Functions](#data-memory-functions)
- [Program Memory Functions](#program-memory-functions)

---

## Macros

The following macros define various parameters and addresses related to memory management:

- `PROGRAM_MEMORY`: Number of cells reserved for program memory (64 cells of 32 bits each, totaling 256 bytes).
- `STACK_MEMORY`: Number of cells reserved for stack memory (32 cells of 32 bits each, totaling 128 bytes).
- `DATA_MEMORY`: Number of cells reserved for data memory (32 cells of 32 bits each, totaling 128 bytes).
- `MEMORY_SIZE`: Total size of memory (512 bytes).
- `MEMORY_CELL_SIZE`: Size of each memory cell (32 bits).
- `ADDRESS_SIZE`: Size of the memory address (7 bits).
- `PROGRAM_ADDRESS_START`: Start address of the program memory.
- `PROGRAM_ADDRESS_END`: End address of the program memory.
- `STACK_ADDRESS_START`: Start address of the stack memory.
- `STACK_ADDRESS_END`: End address of the stack memory.
- `DATA_ADDRESS_START`: Start address of the data memory.
- `DATA_ADDRESS_END`: End address of the data memory.

---

## `MEMORYCELL STRUCT`

Represents a memory cell containing an address and 32 bits of data.

---

## `MEMORY STRUCT`

Represents the entire memory of the simulator, divided into program, stack, and data memory sections.

---

## Allocation and Deallocation

#### `Memory* allocateMemory(Register* STACK_POINTER)`

Allocates memory for the simulator and initializes the stack pointer.

#### `void deallocateMemory(Memory* MEMORY)`

Deallocates memory allocated for the simulator.

---

## Access Functions

#### `MemoryCell* getProgramMemory(Memory* MEMORY)`

Returns a pointer to the program memory of the simulator.

#### `MemoryCell* getMemoryCell(Memory* MEMORY, const Bit ADDRESS[ADDRESS_SIZE])`

Returns a pointer to the memory cell at the specified address.

---

## Stack Memory Functions

#### `MemoryCell* getStackMemory(Memory* MEMORY)`

Returns a pointer to the stack memory of the simulator.

#### `void pushStackMemory(Memory* MEMORY, const Register* REGISTER)`

Pushes data onto the stack memory.

#### `Bit* popStackMemory(Memory* MEMORY)`

Pops data from the stack memory.

---

## Data Memory Functions

#### `MemoryCell* getDataMemory(Memory* MEMORY)`

Returns a pointer to the data memory of the simulator.

#### `void setDataMemoryCell(Memory* MEMORY, const Bit ADDRESS[ADDRESS_SIZE], const Bit VALUE[MEMORY_CELL_SIZE])`

Sets the value of a memory cell in the data memory.

---

## Program Memory Functions

#### `void loadBinaryToProgramMemory(Memory* MEMORY, const char* RELATIVE_FILE_PATH)`

Loads binary data from a file into the program memory.

---

