# SIMPLE RISC V Instruction Set Architecture (ISA)

## Overview

RISC V is a load-store type Instruction Set Architecture (ISA), where data is brought to registers before processing. All instructions, including those performing memory access, have the memory address present in a register.

***

# Registers

1. **rs (Source Register):** Source register.
2. **rd (Destination Register):** Destination register.
3. **rt (Temporary Register):** Temporary register.
4. **imm (Immediate):** Immediate value.
5. **PC (Program Counter):** Program Counter.
6. **sp (Stack Pointer):** Stack Pointer.

## Register Encoding

| Address | Register | ABI Name | Description                        | Saver  |
|---------|----------|----------|------------------------------------|--------|
| 5’b0000_0 | x0        | zero       | Hard-wired zero                    | -      |
| 5’b0000_1 | x1        | ra       | Return address                | Caller |
| 5’b0001_0 | x2        | sp       | Stack Pointer                 | Callee |
| 5’b0001_1 | x3        | gp       | Global Pointer                | -      |
| 5’b0010_0 | x4        | tp       | Thread Pointer                | -      |
| 5’b0010_1 | x5        | t0       | Temporary/alternate link register | Caller |
| 5’b00_{110,111}   | x6-7  | t1-2     | Temporaries                 | Caller |
| 5’b0100_0 | x8        | s0/fp       | Saved register/frame pointer| Callee |
| 5’b0100_1 | x9        | s1       | Saved Register                | Callee |
| 5’b0101_{0,1} | x10-11      | a0-1   | Function arguments/return values | Caller |
| (5’b011_{00-11}), (5'b1000_1)  | a2-7    | x12-17   | Function arguments           | Caller |
| 5’b1_{0010-1101} | x18-27        | s2-11   | Saved registers             | Caller |
| 5’b111_{00-11}  | x28-31    | t3-6   | Temporaries                 | Caller |


***

## Instruction Formats

Each instruction in RISC V is uniquely represented in 32 bits. The instruction formats are categorized as R-type, I-type, S-type, B-type, U-type, and J-type
- [R-Type-Instructions](#r-type-instructions)
- [I-Type-Instructions](#i-type-instructions)
- [S-Type-Instructions](#s-type-instructions)
- [R-Type-Instructions](#b-type-instructions)
- [U-Type-Instructions](#u-type-instructions)
- [J-Type-Instructions](#j-type-instructions)
- [Bonus-Type-Instructions](#bonus-type-instructions)

***

# R-Type Instructions

## Base Instruction(s) Explanation

<p align = "center">
   <img src = "https://github.com/RISCY-Business/RISC-y-Business/assets/147892995/1e9e3da3-77b4-4232-8803-b486837b5adb">
</p>


### `add rd, rs1, rs2`
- **Operation:** rd = sext(rs1) + sext(rs2)
- **Description:** Adds the values in registers rs1 and rs2, treating them as signed integers. Overflow is ignored.

### `sub rd, x0, rs`
- **Operation:** rd = 0 - rs
- **Description:** Subtracts the value in register rs from zero, using two’s complement.

### `sub rd, rs1, rs2`
- **Operation:** rd = signed(rs1) - signed(rs2)
- **Description:** Subtracts the value in register rs2 from rs1, treating them as signed integers.

### `slt rd, rs1, rs2`
- **Operation:** rd = 1 if sext(rs1) < sext(rs2), else rd = 0
- **Description:** Sets rd to 1 if the signed value in rs1 is less than the signed value in rs2, otherwise sets rd to 0.

### `sltu rd, rs1, rs2`
- **Operation:** rd = 1 if unsigned(rs1) < unsigned(rs2), else rd = 0
- **Description:** Sets rd to 1 if the unsigned value in rs1 is less than the unsigned value in rs2, otherwise sets rd to 0.

### `xor rd, rs1, rs2`
- **Operation:** rd = rs1 ⊕ rs2
- **Description:** Computes the bitwise exclusive OR (XOR) of rs1 and rs2.

### `sll rd, rs1, rs2`
- **Operation:** rd = rs1 << unsigned(rs2[4:0])
- **Description:** Left shifts the value in rs1 by the lower 5 bits of rs2.

### `srl rd, rs1, rs2`
- **Operation:** rd = rs1 >> unsigned(rs2[4:0])
- **Description:** Right shifts the value in rs1 by the lower 5 bits of rs2.

### `or rd, rs1, rs2`
- **Operation:** rd = rs1 | rs2
- **Description:** Computes the bitwise logical OR of rs1 and rs2.

### `and rd, rs1, rs2`
- **Operation:** rd = rs1 & rs2
- **Description:** Computes the bitwise logical AND of rs1 and rs2.

***

# I-Type Instructions

<p align = "center">
   <img src = "https://github.com/RISCY-Business/RISC-y-Business/assets/147892995/4b3c5161-cd38-497f-a0f0-30b5502ed2e7">
</p>

## Base Instruction(s) Explanation

### `l{b|h|w|d} rd, imm[11:0](rs1)`
- **Operation:** rd = mem(rs1 + sext(imm[11:0]))
- **Description:** Loads a byte, halfword, word, or double word from memory into register rd.

### `addi rd, rs, imm[11:0]`
- **Operation:** rd = rs + sext(imm[11:0])
- **Description:** Adds the immediate value to the value in register rs.

### `sltiu rd, rs, imm[11:0]`
- **Operation:** rd = 1 if unsigned(rs) < unsigned(imm[11:0]), else rd = 0
- **Description:** Sets rd to 1 if the unsigned value in rs is less than the unsigned immediate value, otherwise sets rd to 0.

### `jalr rd, x6, offset[11:0]`
- **Operation:** rd = PC + 4, PC = x6 + sext(offset[11:0]), Make LSB of PC=0 before jumping.
- **Description:** Jumps to the address computed as x6 + sext(offset[11:0]) and stores the return address (PC + 4) in rd.

Before jumping, ensure that the least significant bit (LSB) of PC is set to 0.

**Note:** `{b|h|w|d}` in the first instruction represents the choice between byte (b), halfword (h), word (w), or double word (d) load operations.

***

# S-Type Instructions

<p align = "center">
   <img src = "https://github.com/RISCY-Business/RISC-y-Business/assets/147892995/de3a836a-6815-4696-8112-079e2c3fc53b">
</p>

## Base Instruction(s) Explanation

### `s{b|h|w|d} rd, imm[11:0](rt)`
- **Operation:** mem(rt + sext(imm[11:0])) = rd
- **Description:** Stores the value in register rd into memory at the address computed as rt + sext(imm[11:0]).

**Note:** `{b|h|w|d}` represents the choice between byte (b), halfword (h), word (w), or double word (d) store operations.

***

# B-Type Instructions

<p align = "center">
   <img src = "https://github.com/RISCY-Business/RISC-y-Business/assets/147892995/c61bcc48-9321-4a12-94dc-3ea2a94f0798">
</p>


## Base Instruction(s) Explanation

### `beq rs1, rs2, imm[12:1]`
- **Operation:** Branch or PC = PC + sext({imm[12:1], 1’b0})
- **Description:** Branches if the signed value in rs1 is equal to the signed value in rs2.

### `bne rs1, rs2, imm[12:1]`
- **Operation:** Branch or PC = PC + sext({imm[12:1], 1’b0})
- **Description:** Branches if the signed value in rs1 is not equal to the signed value in rs2.

### `bge rs1, rs2, imm[12:1]`
- **Operation:** Branch or PC = PC + sext({imm[12:1], 1’b0})
- **Description:** Branches if the signed value in rs1 is greater than or equal to the signed value in rs2.

### `bgeu rs1, rs2, imm[12:1]`
- **Operation:** Branch or PC = PC + signed({imm[12:1], 1’b0})
- **Description:** Branches if the unsigned value in rs1 is greater than or equal to the unsigned value in rs2.

### `blt rs1, rs2, imm[12:1]`
- **Operation:** Branch or PC = PC + sext({imm[12:1], 1’b10})
- **Description:** Branches if the signed value in rs1 is less than the signed value in rs2.

### `bltu rs1, rs2, imm[12:1]`
- **Operation:** Branch or PC = PC + sext({imm[12:1], 1’b0})
- **Description:** Branches if the unsigned value in rs1 is less than the unsigned value in rs2.

***

# U-Type Instructions

<p align = "center">
   <img src = "https://github.com/RISCY-Business/RISC-y-Business/assets/147892995/f7257e00-57a1-4548-8577-3dad4112b034">
</p>


## Base Instruction(s) Explanation

### `auipc rd, imm[31:12]`
- **Operation:** rd = PC + sext({imm[31:12], 12’h000})
- **Description:** Adds the immediate value shifted left by 12 bits to the Program Counter (PC) and stores the result in rd.

### `lui rd, immediate`
- **Operation:** rd = sext({imm[31:12], 12’h000})
- **Description:** Loads the immediate value shifted left by 12 bits into the most significant 20 bits of rd, with the lower 12 bits set to zero.

***

# J-Type Instructions

<p align = "center">
   <img src = "https://github.com/RISCY-Business/RISC-y-Business/assets/147892995/06320874-9c8e-4a3f-accc-16956cd1dc14">
</p>

## Base Instruction(s) Explanation

### `jal rd, imm[20:1]`
- **Operation:** rd = PC + 4, PC = PC + sext({imm[20:1], 1’b0})
- **Description:** Jumps to the address computed as the sum of PC + 4 and the sign-extended immediate value. Stores the return address (PC + 4) in rd. Before jumping, ensure that the least significant bit (LSB) of PC is set to 0.

***

# Bonus-Type Instructions

## Base Instruction(s) Explanation

### `mul rd, rs1, rs2`
- **Operation:** rd = rs1 * rs2 (Ignore overflow)
- **Description:** Multiplies the values in registers rs1 and rs2 and stores the result in rd. Overflow is ignored.

### `rst`
- **Operation:** Reset all registers except Program Counter (PC)
- **Description:** Resets all registers to their initial values, except for the Program Counter (PC).

### `halt`
- **Operation:** Stops further execution. Or halts the processor.
- **Description:** Halts the processor, preventing any further instruction execution.

### `rvrs rd, rs`
- **Operation:** Reverse the content of (rs) and store in (rd).
- **Description:** Reverses the contents of register rs and stores the result in rd.

### `addi x0, x0, 0`
- **Operation:** Perform no operation and advance.
- **Description:** A no-operation instruction. It doesn't change the state of the registers.

### `beq zero, zero, 0x00000000`
- **Operation:** Virtual Halt.
- **Description:** A branch instruction with no effect, essentially acting as a virtual halt. The Program Counter (PC) remains unchanged.

**Note:** `zero` is often used as an alias for register x0 (zero register).

***




