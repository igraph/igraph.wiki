## Sanitizing the C core

### Basic usage

[Sanitizers](https://github.com/google/sanitizers/) are useful for finding bugs in igraph. They are most conveniently enabled through the `USE_SANITIZER` CMake option, typically set to `Address;Undefined`. Other useful values are `Address`, `Undefined`, `Leak`, `Memory` and `MemoryWithOrigins`. Note that the memory sanitizer [requires all dependencies (including the C++ standard library) to be instrumented as well](https://github.com/google/sanitizers/wiki/MemorySanitizerLibcxxHowTo), otherwise it produces false positives.

This setting typically causes the following compiler/linker options to be set:

 - `-fsanitize=address` (or another values), enabling the sanitizer
 - `-fno-omit-frame-pointer`, necessary for usable stack traces
 - When `CMAKE_BUILD_TYPE` is `Debug`, `-Og` is set for reasonable performance.

The `-g` option is necessary to get line number references in stack traces. This is automatically set when `CMAKE_BUILD_TYPE` is `Debug`.

Programs linking to a sanitizer-instrumented igraph must also be compiled with the same sanitizers enabled, using the above-mentioned options. When this is not possible (e.g. because you are using pre-compiled binaries) then the appropriate sanitizer libraries must be preloaded. This is accomplished with the `DYLD_INSERT_LIBRARIES` and `LD_PRELOAD` environment variables on macOS and Linux, respectively.  For example, start the program as `DYLD_INSERT_LIBRARIES=/path/to/libclang_rt.asan_osx_dynamic.dylib myprog`

### Useful options

Some sanitizer behaviour can be controlled [through options set in environment variables](https://github.com/google/sanitizers/wiki/SanitizerCommonFlags). For AddressSanitizers, these options are set in the `ASAN_OPTIONS` variable.

Some useful options:

 - `detect_leaks=1` to enable leak finding when using AddressSanitizer (and not LeakSanitizer). This is enabled by default on some, but not all platforms.
 - `detect_stack_use_after_return=1` detects accesses to local variables in a function after that function has already returned. In igraph, such an invalid access would typically happen when unwinding the "finally" stack.
 - `color=always` uses colour output even when not writing to the terminal. Useful for enabling colours when running tests using `ctest`.

### Stack traces on error

When igraph is compiled with AddressSanitizer, the default error and fatal error handlers will print a stack trace before aborting the program. This implies that `IGRAPH_ASSERT()` will also print a stack trace.

### Testing setup

igraph is continuously tested with sanitizers through its CI setup (the `linux_static_vendored` run, Address, Undefined and Leak) as well as OSS-fuzz (Address, Undefined, Leak, Memory).

### Troubleshooting

 - The "_ASan runtime does not come first in initial library list; you should either link runtime to your application or manually preload it with LD_PRELOAD._" error message on Linux may be caused by entries being present in `/etc/ld.so.preload`. This is the case on Raspbian. The simplest workaround is to link to ASan statically with `-static-libasan`. See https://raspberrypi.stackexchange.com/q/98654/15099 for more details.

----

## Sanitizing high-level interfaces

Running the test suite of high-level interfaces with sanitizers is useful for catching bugs in igraph's C core as well.

#### IGraph/M

 - Build the C core with Address and Undefined sanitizers enabled.
 - In `BuildSettings.m`, set `$useAddressSanitizer = True`.
 - AddressSanitizer must be pre-loaded using `DYLD_INSERT_LIBRARIES` or `LD_PRELOAD` when starting the Mathematica kernel. Otherwise, loading an instrumented IGraph/M will abort the kernel.
 - When using the notebook interface, [consider setting up a kernel that shows a terminal](http://szhorvat.net/pelican/displaying-debug-messages-coming-from-librarylink.html).

#### python-igraph

It is not necessary to build Python itself with sanitizers.

The following assumes that the C and C++ compilers are named `clang-mp-23` and `clang++-mp-23`, as is the case with the MacPorts compilers. Adjust these names to your system. Note that the compilers that ship with Xcode on macOS may not provide all sanitizer features.

First set up a virtual environment into which the sanitizer-instrumented python-igraph can be installed.

Set the necessary options to build the vendored C core with instrumentation:

```
export IGRAPH_CMAKE_EXTRA_ARGS='-DUSE_SANITIZER=Address;Undefined -DCMAKE_BUILD_TYPE=Debug'
```

We build the glue code with instrumentation as well:

```
CC='clang-mp-23 -fsanitize=address -fsanitize=undefined' CXX='clang++-mp-23 -fsanitize=address -fsanitize=undefined' python setup.py install
```

Since Python itself is not instrumented, the sanitizer libraries must be pre-loaded before running it. The most convenient way to find out how to do this is to attempt to run the test suite without this pre-loading, `python -m unittest`. This will conveniently print pre-loading instructions, for example:

```
==74717==ERROR: Interceptors are not working. This may be because AddressSanitizer is loaded too late (e.g. via dlopen). Please launch the executable with:
DYLD_INSERT_LIBRARIES=/opt/local/libexec/llvm-23/lib/clang/23/lib/darwin/libclang_rt.asan_osx_dynamic.dylib
"interceptors not installed" && 0
```

Note: If you do not see any error message then something is wrong.

Finally we can run the test suite like so:

```
ASAN_OPTIONS='detect_leaks=1' DYLD_INSERT_LIBRARIES=/opt/local/libexec/llvm-23/lib/clang/23/lib/darwin/libclang_rt.asan_osx_dynamic.dylib python -m unittest
```

`ASAN_OPTIONS='detect_leaks=1'` is necessary on macOS only (not Linux) to enable leak detection. This will also detect leaks in other Python packages that are being exercised. Specifically, it detects a large number of leaks in `matplotlib`, and a few in `numpy`. To avoid printing these leak warnings, disable running the affected tests, for example by not installing `matplotlib` into your virtualenv.

#### R/igraph

In order to instrument igraph, [R itself must be built with sanitizers as well](https://cran.r-project.org/doc/manuals/r-release/R-exts.html#Using-Address-Sanitizer). Instructions for building R from https://github.com/wch/r-source/ are at https://github.com/wch/r-source/wiki.

To enable AddressSanitizer, add the `-fsanitize=address` flags directly to the compiler commands (i.e. `CC`, `CXX`, `OBJC`, `FC`) instead of `CFLAGS`, so that they will be used for linking as well.

**Warning:** Do not mix AddressSanitizer-instrumented code from Clang and GCC ([ref](https://github.com/google/sanitizers/issues/1085)). If you are using Clang and gfortran together, only enable AddressSanitizer for Clang, not for gfortran.

On macOS with MacPorts, the setup could look as follows. Adapt these settings to your own system and compiler.

```
export CC="clang-mp-23 -fsanitize=address" CXX="clang++-mp-23 -fsanitize=address" FC=gfortran-mp-11 OBJC="clang-mp-23 -fsanitize=address"
export CPPFLAGS=-I/opt/local/include CFLAGS="-g -fno-omit-frame-pointer -Og" CXXFLAGS="-g -fno-omit-frame-pointer -Og" LDFLAGS="-L/opt/local/lib"
```

After setting these environment variables, configure and build R, and install it to a custom prefix.

```
./configure --prefix=$HOME/my_r_prefix
make
make install
```

Start R, and check that the value of `.libPaths()` points to a location within the private prefix you chose.

Before compiling R/igraph: if you have a custom `~/.R/Makevars`, disable it temporarily so that R would use the default compilers and flags, i.e. the same ones it was built with.

When running the R/igraph test suite, disable parallel testing by setting the `TESTTHAT_PARALLEL=false` environment variable. This is necessary to make sure that the tests are run in the main process, and that LeakSanitizer appear will be printed upon exiting.

In order to get line numbers in ASan stack traces, igraph must be loaded from the development directory instead of an installed location. Do this using `library(devtools); load_all()`.



