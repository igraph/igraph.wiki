### Basic usage

[Sanitizers](https://github.com/google/sanitizers/) are useful for finding bugs in igraph. They are most conveniently enabled through the `USE_SANITIZERS` CMake option, typically set to `Address;Undefined`. Other useful values are `Address`, `Undefined`, `Leak`, `Memory` and `MemoryWithOrigins`. Note that the memory sanitizer [requires all dependencies (including the C++ standard library) to be instrumented as well](https://github.com/google/sanitizers/wiki/MemorySanitizerLibcxxHowTo), otherwise it produces false positives.

This setting typically causes the following compiler/linker options to be set:

 - `fsanitize=address` (or another values), enabling the sanitizer
 - `-fno-omit-frame-pointer`, necessary for usable stack traces
 - When `BUILD_TYPE` is `Debug`, `-Og` is set for reasonable performance.

The `-g` option is necessary to get line number references in stack traces. This is automatically set when `BUILD_TYPE` is `Debug`.

Programs linking to a sanitizer-instrumented igraph must also be compiled with the same sanitizers enabled, using the above-mentioned options. When this is not possible (e.g. because you are using pre-compiled binaries) then the appropriate sanitizer libraries must be preloaded. This is accomplished with the `DYLD_INSERT_LIBRARIES` and `LD_PRELOAD` environment variables on macOS and Linux, respectively.  For example, start the program as `DYLD_INSERT_LIBRARIES=/path/to/libclang_rt.asan_osx_dynamic.dylib myprog`

### Useful options

Some sanitizer behaviour can be controlled [through options set in environment variables](https://github.com/google/sanitizers/wiki/SanitizerCommonFlags). For AddressSanitizers, these options are set in the `ASAN_OPTIONS` variable.

Some useful options:

 - `detect_leaks=1` to enable leak finding when using AddressSanitizer (and not LeakSanitizer). This is enabled by default on some, but not all platforms.
 - `color=always` uses colour output even when not writing to the terminal. Useful for enabling colours when running tests using `ctest`.

### Stack traces on error

When igraph is compiled with AddressSanitizer, the default error handler will print a stack trace before aborting the program.

### Testing setup

igraph is continuously tested with sanitizers through its CI setup (the `linux_static_vendored` run, Address, Undefined and Leak) as well as OSS-fuzz (Address, Undefined, Leak, Memory).

### Troubleshooting

 - The "_ASan runtime does not come first in initial library list; you should either link runtime to your application or manually preload it with LD_PRELOAD._" error message on Linux may be caused by entries being present in `/etc/ld.so.preload`. This is the case on Raspbian. The simplest workaround is to link to ASan statically with `-static-libasan`. See https://raspberrypi.stackexchange.com/q/98654/15099 for more details.



