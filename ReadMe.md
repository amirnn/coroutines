#

## Working with clang

On Linux, the compiler and the C++ standard library are separate. Clang defaults to using GCC's libstdc++ unless you explicitly ask for libc++.
So, even with clang++ as your compiler, the headers will come from GCC’s libstdc++ by default.
Defaulting to GCC's headers is expected by default. Clang detects a GCC toolchain on your system and uses its standard library (headers under /usr/include/c++/<version>). Clang’s own standard library is libc++ (headers typically under /usr/include/c++/v1), but Clang won’t switch to it unless told to.

### How to use libc++ with Clang

Install libc++ and libc++abi dev packages for your distro.
In CMake, add both compile and link flags to your targets:

```cmake
target_compile_options(coroutines PRIVATE -stdlib=libc++)
target_link_options(coroutines PRIVATE -stdlib=libc++)
# If the linker doesn’t pick up c++abi automatically, add:
target_link_libraries(coroutines PRIVATE c++ c++abi)
```

Re-configure to regenerate compile_commands.json so your IDE/clangd picks up the new flags.
How to verify:

Look for libc++ headers in the include search paths: they live under /usr/include/c++/v1. With libstdc++, paths look like /usr/include/c++/<gcc-version>. You can also run clang++ -std=c++23 -v -x c++ - -fsyntax-only and check the “include search starts here” section.

Notes:
Using libstdc++ with Clang is perfectly fine and very common on Linux.
Some C++23 facilities (like <print>) may require sufficiently recent libstdc++/libc++ versions; if you switch to libc++, ensure you have a new enough libc++ for your needs.
