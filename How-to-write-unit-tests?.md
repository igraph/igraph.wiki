**Note:** Currently (before the igraph 0.9 release), all new additions should be contributed to the `develop` branch.

Prerequsites for this tutorial:

 - Know how to compile igraph
 - Know how to compile and run a program that uses igraph

----

### Introduction

igraph's unit tests consist of stand-alone programs whose exit code and output is checked.

There are two kinds of basic tests in igraph:

 - **Unit tests** with the sole purpose of verifying that igraph works correctly (`tests/unit` directory).
 - **Educational examples** that are included in the documentation (`examples/simple` directory). These should be short and simple. While all examples are run together with the other tests, their primary purpose is not testing, but to demonstrate igraph usage.

There is no technical difference in how _examples_ and _tests_ are checked.

In order for a test to pass:

 - The program's exit code must be `0`. Any other code (except 77, see *Advanced topics*) causes the test to fail.
 - The program must either not output anything, or its output must match the expected output, as specified in a separate file.

### Creating a simple test

 - Write a program, e.g. `foo.c`, and place it into `tests/unit` (if it is a unit test) or in `examples/simple` (if it is an example).
 - Create an expected output file with the same name and the `.out` extension, e.g. `foo.out`. If the program does not output anything, this step can be skipped.
 - Register the test by adding it to `tests/CMakeLists.txt`.

For unit tests only:

 - Be sure to `#include "test_utilities.inc"` at the start of the program, and add `VERIFY_FINALLY_STACK()` just before the final `return 0`.
 - `test_utilities.inc` contains many utility functions for outputting various data structures such as vectors or graphs. Use these whenever possible. 

For examples only:

 - The example's name should match the function whose usage it demonstrates.
 - All examples must be included in the documentation, within the doc comment of the relevant function. The syntax to use is `\example examples/simple/igraph_something.c`.
 - Do not include a copyright notice.

### What and how to test?

 - Be sure to exercise functions as fully as possible.
 - The [[Checklist for new (and old) functions]] contains tips on what edge cases to pay attention to.

## Running tests

After making any modifications to test, re-run `cmake ..` in the build directory. In most cases this happens automatically, but not in special circumstance, such as when adding a new `.out` file.

A simple and platform independent way to build and run all tests with a single command is `cmake --build . --target check`.

To build and run tests in parallel on 4 cores (`-j4`), use

```
cmake --build . --target check -j4
ctest --progress --output-on-failure -j4
```

### Advanced topics

 - **Skipping tests:** If the program returns the exit code 77, the test is skipped. For an example, see `tests/unit/tls1.c`.
