A guide to the RGPSTK source (see [Library](https://github.com/Roocatt/rgpstk/wiki/Library) for development using the RGPSTK library).

## General Info

All code should be C written to the C99 standard, and styled according to OpenBSD's `style(9)`. Even with all RGPSTK code written to the C99 standard, if building for the Raspberry Pi Pico, CMake will configure the compiler to use the C11 standard for compatibility with the Pico C SDK. Tests and tools are not compiled if building with the Pico SDK. CMake is used as a build tool.

## Code structure

### /lib

This directory contains the source for the library. Library header files for users to include are not separated and also reside in this directory.

### /test

This directory contains tests to run with CTest. Tests should be a single source file with no headers. Adding additional tests is done through creating a test such as `test/tests/test_example.c`, adding the test function from the source file to `test/tests/tests.h`, and adding a line to `tests/src/test_runner.c`.

### /tools

This directory contains all the tool programs. Each should have their own directory containing a `CMakeLists.txt`. Adding another tool requires adding an `add_subdirectory()` line to `tools/CMakeLists.txt`. 