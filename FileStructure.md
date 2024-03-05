# File Structure

1. **`build/`**
   - This directory holds compiled object files and the final executable.
   - Generated during the build process.

2. **`include/`**
   - **`bit.h`**
     - Header file for binary representation.
     - Defines the `Bit` struct for representing binary values.

3. **`src/`**
   - **`register/`**

     - **`register.c`**
       - Source file containing implementations for register-related functions.
     - **`register.h`**
       - Header file for register-related functions.
       - Declares functions and defines data structures for managing registers.

4. **`main.c`**
   - Main source file containing the entry point of the assembler.

5. **`tests/`**
   - **`registerTesting/`**
     - Directory for test files related to the register functions.
     - **`testing_0.c`**
       - A test file to check the initialization and printing of register values.

This organized structure helps maintain a clear separation of concerns between different components of the RISC-y-Business. The `include/` directory holds header files, `src/` contains source files, and `tests/` is dedicated to test-related files. The `build/` directory is used for compiling and storing compiled files.
