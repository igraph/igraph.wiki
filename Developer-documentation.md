Most of the following settings are undocumented, but useful during igraph development.

## CMake flags

 - `-DIEEE754_DOUBLE_ENDIANNESS_MATCHES=YES` forces the IEEE-754 endianness test to succeed. This is useful e.g. on the Windows UWP platform where CMake's `try_run()`, used by this test, does not work because executables cannot be run.
 - `-DFORCE_COLORED_OUTPUT=ON` forces compiler diagnostics to use colours with GCC and Clang even when not outputting to a terminal. This is useful to enable colours when using `ninja`.
 - `-DFLEX_KEEP_LINE_NUMBERS=ON` includes line numbers in Flex and Bison's output. This allows diagnostic and error messages to refer to the original Flex and Bison files instead of the generated source files, which will differ from Flex/Bison version to version. However, this also causes absolute paths to be included in the generated sources, which may reveal private information about your system (such as the path to the igraph sources which may include the name of your home directory, i.e. your username).

## Environment variables

 - If the `IGRAPH_CTEST_MANUAL_BUILD` environment variable is defined, CTest will not automatically re-build all tests. This can safe time during compile-test cycles in some circumstances.
 

