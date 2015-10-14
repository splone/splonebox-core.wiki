splonebox uses a cmake based build environment. to process to build splonebox is explained in this wiki.

# Build Prerequisites

General Requirements:
* A recent version of *clang* or *gcc*

Platform-specific requirements are listed below.

## Archlinux

```bash
~ pacman -S libuv msgpack-c base-devel cmake redis hiredis cmocka
```


# Prepare Build 

set CC and CXX environment variable

```bash
~ export CC=/usr/bin/clang 
~ export CXX=/usr/bin/clang++ 
```

# Build sb

Build the splonebox core target.

```bash
~ make sb
```

The default build type is set to *Debug*. You can choose 4 build types:

1. Debug
2. Release
3. RelWithDebInfo (Release with Debug Info)
4. MinSizeRel (Minimum Size Release)

Example:

```bash
~ make CMAKE_BUILD_TYPE=MinSizeRel sb
```

# Build test(s)

Build the test target.

```bash
~ make test
```

# Build sb-plugin

Build the sb-plugin helper target.

```bash
~ make sb-plugin
```

# Build with Clang Address Sanitizer/Memory Sanitizer/Thread Sanitizer

build target with one of the available clang sanitizer's.

```bash
~ make EXTRA_FLAGS="-DCLANG_ADDRESS_SANITIZER=On"
```

```bash
~ make EXTRA_FLAGS="-DCLANG_MEMORY_SANITIZER=On"
```

```bash
~ make EXTRA_FLAGS="-DCLANG_THREAD_SANITIZER=On"
```

# run target

targets are located under *out/bin* directory

# clean
cleanup build files

```bash
~ make clean
```

cleanup everything

```bash
~ make distclean
```

# Verbose Output

```bash
~ make VERBOSE=1
```

# make vs. ninja

*ninja* is our preferred build system, if you want to use *make* instead, just change the *BUILD_TYPE* and *BUILD_TOOL* in *Makefile* as follows:

```Makefile
BUILD_TOOL = $(MAKE)
BUILD_TYPE := Unix Makefiles
```