# Sample Assembly Program: Evaluate Even or Odd

Here an assembly program is written to evaluate whether a given number is even or odd. If even then, ”0” is stored at the specified (0x0001 0000) data memory location. If odd ”1” is stored at the specified (0x0001 0000) data memory location. The given number is loaded as
an immediate value ”21”. The data memory location where the corresponding result needs to be stored is (65536)10 = (0x0001 0000)2. In the program, a label is replaced in jal instruction. The immediate is calculated as the address label at store value (0x0000 002C)
minus the program counter of the jal instruction (0x0000 0024).

***

| Address    | Assembly Program           | Explanation                                     |
|------------|----------------------------|-------------------------------------------------|
| 0x0000 0000 | addi sp, zero, 380         | Initialize the stack pointer                    |
| 0x0000 0004 | lui s0, 65536              | Store data memory address into register.        |
| 0x0000 0008 | addi s0, s0, 65536         |                                                 |
| 0x0000 000C | addi s2, zero, 21          | Load number to be evaluated                      |
| 0x0000 0010 | addi s3, zero, 01          |                                                 |
| 0x0000 0014 | xor t0, s2, s3             |                                                 |
| 0x0000 0018 | add s1, zero, t0           |                                                 |
| 0x0000 001C | addi sp, sp, -8            | Decrement stack pointer before storing values   |
| 0x0000 0020 | sw ra, 4(sp)               | Store the return address before new subroutine jump.|
| 0x0000 0024 | jal ra, store_value        | Jump to subroutine at label store_value          |
| 0x0000 0028 | beq zero, zero, 0          | Virtual Halt                                    |
|            |                            |                                                 |
| 0x0000 002C | store_value:               | Subroutine: store_value                         |
| 0x0000 002C | addi sp, sp, -4            | Decrement stack before storing any value        |
| 0x0000 0030 | sw ra, 0(sp)               | Store the return address in the stack.          |
| 0x0000 0034 | sw s1, 0(s0)               | Store the result in data memory.                |
| 0x0000 0038 | lw ra, 0(sp)               | Load the return address back                    |
| 0x0000 003C | addi sp, sp, 4             | Get the stack pointer to the original state     |
| 0x0000 0040 | jal zero, 0(ra)            | Return from this subroutine.                    |
