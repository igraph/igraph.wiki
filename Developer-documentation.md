Most of the following settings are undocumented, but useful during igraph development.

## CMake flags

 - `-DIEEE754_DOUBLE_ENDIANNESS_MATCHES=YES` forces the IEEE-754 endianness test to succeed. This is useful e.g. on the Windows UWP platform where CMake's `try_run()`, used by this test, does not work because executables cannot be run.
 - `-DFORCE_COLORED_OUTPUT=ON` forces compiler diagnostics to use colours with GCC and Clang even when not outputting to a terminal. This is useful to enable colours when using `ninja`.
 - `-DFLEX_KEEP_LINE_NUMBERS=ON` includes line numbers in Flex and Bison's output. This allows diagnostic and error messages to refer to the original Flex and Bison files instead of the generated source files, which will differ from Flex/Bison version to version. However, this also causes absolute paths to be included in the generated sources, which may reveal private information about your system (such as the path to the igraph sources which may include the name of your home directory, i.e. your username).

## Build targets

 - `all` (the default) builds only the library.

#### Testing

 - `checks` builds and runs tests.
 - `test` runs tests (but does not build them).
 - `build_tests` builds all tests.
 - `build_benchmarks` builds all benchmarks.
 - `test_name`, `example_name` and `benchmark_name` build the test, example or benchmark program `name.c`. This is useful for building only individual tests or benchmarks.

#### Documentation

These will only work if all necessary tools were detected during configuration time.

 - `doc` builds documentation in all formats.
 - `html` builds only the HTML documentation.
 - `pdf` builds only the PDF documentation.

#### Other

 - `parsersources` generates C sources for the file format parsers (from the Bison and Flex files).
 - `dist` creates a ready to compile source archive that includes the parser sources and HTML documentation. This is how source archives published through GitHub releases are generated.

 

