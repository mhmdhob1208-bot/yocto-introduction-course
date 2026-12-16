# Cross-Compiled C Application and Shared Library

## 1. Toolchain
- Target architecture: AArch64 (64-bit ARM Linux)
- Compiler: Bootlin AArch64 GCC 13.3.0
- Toolchain prefix: aarch64-linux-

## 2. Build
The project was built using:

    make clean
    make

The CROSS_COMPILE variable was set to:

    aarch64-linux-

The build generated:
- hello
- libmessage.so

## 3. Shared Library
- message.c was compiled using -fPIC.
- libmessage.so was created using -shared.
- The executable was linked using -L. -lmessage.
- The source file message.c was not compiled directly into hello.

## 4. Runtime Library Lookup
The executable uses $ORIGIN as its runtime search path.

This allows the dynamic loader to find libmessage.so in the same directory as hello.

Both files must be copied to the target machine in the same directory.

## 5. ELF Verification
The file command confirmed that both outputs are ARM AArch64 ELF files.

readelf confirmed:
- hello depends on libmessage.so and libc.so.6.
- print_message is undefined in hello.
- print_message is defined in libmessage.so.
- The runtime search path is $ORIGIN.
- The shared library uses puts(), provided by libc.so.6, after compiler optimization.

## 6. Problems and Solutions
- The cross-compiler was initially not found because its bin directory was not in PATH.
- The PATH and CROSS_COMPILE variables were configured correctly.
- An error in message.c was corrected.
- The final clean build completed successfully with exit status 0.
