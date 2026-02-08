# Developing RGPSTK

A guide to the RGPSTK source (see [Library](https://github.com/Roocatt/rgpstk/wiki/Library) for development using the RGPSTK library).

## General Info

All code should be C written to the C11 standard, and styled according to OpenBSD's `style(9)`. CMake is used as a build tool.

## Code structure

### /lib

This directory contains the source for the library. Library header files for users to include are not separated and also reside in this directory.

### /test

This directory contains tests to run with CTest. Tests should be a single source file with no headers. Adding additional tests is done through editing `test/CMakeLists.txt` and appending according to the following template.

```cmake
add_executable(test_new test_new.c)
target_link_libraries(test_new PRIVATE rgpstk)
add_test(NAME test_new COMMAND test_new)
```

This is to add a `test_new` test. All tests should be snake_cased and prefixed with `test_`. The source file should be the test name with the `.c` extension.

### /tools

This directory contains all the tool programs. Each should have their own directory containing a `CMakeLists.txt`. Adding another tool requires adding an `add_subdirectory()` line to `tools/CMakeLists.txt`. 