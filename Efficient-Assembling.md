# Efficient Assembling or How the Assembler Works

## Overview

This page provides comprehensive information about the assembler, its functionality, usage, and key features.

## Input and Output

The assembler reads the assembly program from a text file and produces the binary version of the program as another text file. If there are errors in the assembly code, the assembler reports these errors and the line numbers where they occurred. Empty lines in the input are ignored.

## Assembly Program Structure

The assembly program is a text file. Each line can be either an empty line, an instruction, or a label.

## Instruction Details

An instruction can be an opcode from given mnemonics, a register (like zero, ra, sp, gp), an immediate value (within certain limits), or a label for jump and branch instructions.

## Labeling Instructions

If an instruction is labeled, the label must be at the beginning, followed by a colon. Labels help in jump and branch instructions. Labels are converted to immediate values during binary conversion.

## Virtual Halt Instruction

All programs should end with the Virtual Halt instruction (`beq zero, zero, 0x00000000`). The immediate value is signed, representing zero in decimal. This instruction is used to halt the processor.

## Assembler Capabilities

The assembler must handle all supported instructions. Syntax errors should be generated for any illegal instruction or usage, including typos, illegal immediate values exceeding 12 bits, missing Virtual Halt instruction, or Virtual Halt not being used as the last instruction.

## Binary Output

If the assembly code is error-free, the assembler generates the corresponding binary. The binary file is a text file where each line represents a 32-bit binary number written using 0s and 1s in ASCII.

## Error Handling

The assembler provides detailed error handling, reporting syntax errors, illegal immediates, missing Virtual Halt, or incorrect Virtual Halt usage. Error notifications include line numbers where errors occurred.

## Note on ABI

ABI stands for Application Binary Interface.

***

# Memory size and addressing

## Program Memory
- The size of program memory is 256 bytes, and each location can store 32 bits.
- Eventually, there are 64 locations to store instructions.
- The instruction memory ranges from `{0x0000 0000, 0x0000 00FF}`.

## Stack Memory
- The size of stack memory is 128 bytes, and each location can store 32 bits.
- Eventually, there are 32 locations to stack register values.
- The stack grows downwards, meaning we need to decrement the stack address before storing any register content.
- The stack memory ranges from `{0x0000 0100, 0x0000 017F}`.

## Data Memory
- The size of data memory is 128 bytes, and each location can store 32 bits.
- Eventually, there are 32 locations in data memory.
- The data memory ranges from `{0x001 0000, 0x0001 007F}`.

