A guide to using the RGPSTK library.

# Building

```sh
# Generate build files with CMake
# Optional: Add -DUSE_PICO_LIB=1 to target the Raspberry Pi Pico. See the
# `Raspberry Pi Pico` section for details.
cmake .

# Build
make

# Optional: run tests
make test

# Install library
make install
```

# Raspberry Pi Pico

Compiling RGPSTK for Raspberry Pi Pico can be done easily if `-DUSE_PICO_LIB=1` is passed to CMake when going to build the project. If CMake was run with that argument, then `make` will create `librgpstk_pico.a` in the `build` directory. You can then add the `lib` directory to the include path and static link against `librgpstk_pico.a` in your Pico project. As the project is under a BSD-style licence and not under a copyleft licence like GPL, there are no licensing implications to static linking.

An example `CMakeLists.txt` snippet for your Pico project:

```cmake
# Assuming `${PROJECT_NAME}` is your target name, and an environment variable `$RGPSTK_PATH` is
# set to a copy of the RGPSTK repo, and that `librgpstk_pico.a` has been built.
target_include_directories(${PROJECT_NAME} PRIVATE $ENV{RGPSTK_PATH}/lib)
target_link_directories(${PROJECT_NAME} PRIVATE $ENV{RGPSTK_PATH}/build)
target_link_libraries(${PROJECT_NAME} pico_stdlib rgpstk_pico)
```