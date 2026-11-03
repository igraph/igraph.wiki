**Note:** This document describes generating coverage reports locally. In most cases, it is more convenient to use https://app.codecov.io/gh/igraph/igraph

Code coverage reports indicate what fraction of the code is exercised by the unit tests. This is useful information when writing new tests or extending existing tests. See [[How to write unit tests?]]

Currently, code coverage reports can only be generated on Unix-like systems (i.e. Linux or macOS) with a gcc-like compiler (gcc or clang).

Required tools:

 - `gcov` (may come with your compiler)
 - `lcov`

To generate test coverage reports, follow these steps:

 - Create and enter the build directory.
 
   ```
   mkdir build
   cd build
   ```

 - Configure igraph and enable coverage reports. In older versions it was necessary to use the "Unix Makefiles" generator instead of "Ninja", but "Ninja" should work as well now.

   ```
   cmake .. -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DIGRAPH_ENABLE_CODE_COVERAGE=ON
   ```

 - Build igraph. This step is necessary before generating the reports.

   ```
   make
   ```

 - Build and run the tests and generate the reports.

   ```
   make coverage
   ```

 - To view the reports, open `build/coverage/index.html`.


