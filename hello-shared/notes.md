# Homework 1 - Notes
Galarza Victoria

## 2. Makefile

**Which compiler option produces position-independent code,
and why is it used for shared-library objects?**

The `-fPIC` option generates position-independent code.
It is used because shared libraries can be loaded at
different memory addresses.

## 3. Cross-compile and verify the architecture

**Why does successfully compiling on your Linux PC not imply
that the resulting program can run on that PC?**

Because I'm cross-compiling. My PC uses the x86_64 architecture,
but the compiler generates machine instructions for AArch64.
Even though both architectures are 64-bit, they have different
instruction sets and registers. That's why I can compile the
program on my PC but cannot run it natively.

## 4. Inspect the dynamic linkage

**Which NEEDED entry in hello records its dependency on your library?**

The `NEEDED` entry for `libmessage.so` shows that my executable
depends on this shared library. I verified this using `readelf`.

**Where is print_message undefined, and where is it defined?**

Using `nm`, I obtained:

- `U print_message` in `hello`.
- `00000000000005b4 T print_message` in `libmessage.so`.

The function is undefined in `hello` because I'm only calling
it from main.c. Its implementation is in `libmessage.so`.

**Which library supplies the C output routine used by message.c?**

The output function is provided by `libc.so.6`.
Something interesting is that I used `printf()` in my code,
but when I inspected the symbols with `nm`, I noticed that
the compiler replaced it with `puts()`.

**How will the runtime dynamic loader find libmessage.so
after the two files are copied to another machine?**

I chose to use `LD_LIBRARY_PATH` to tell the dynamic loader
to look for the library in the current directory.
This way, I don't need to modify my Makefile or use an
absolute path from my PC.

To run the program on a compatible ARM64 machine, from the
directory containing both files:

    LD_LIBRARY_PATH=. ./hello

The `-L.` option is used at build time, while
`LD_LIBRARY_PATH` is used at runtime.
## Build environment

Host: Ubuntu Linux (x86_64)
Target: AArch64 Linux
Toolchain: Bootlin aarch64--glibc--stable-2024.05-1
Compiler: GCC 13.3.0

## Build commands

    export CROSS_COMPILE=aarch64-linux-
    make clean
    make

## Problems encountered

The cross-toolchain was not found when I opened a new
terminal. I solved this by exporting its bin directory
to PATH again.
