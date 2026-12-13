**Note:** Currently (igraph 1.x series), all new contributions should be based on the `main` branch.

Prerequisites for this tutorial:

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
 - Register the test by adding its name, without the `.c` extension, to the matching `add_legacy_tests()` list (for unit tests) or `add_examples()` list (for examples) in `tests/CMakeLists.txt`.

For unit tests only:

 - Be sure to `#include "test_utilities.h"` at the start of the program, and add `VERIFY_FINALLY_STACK()` just before the final `return 0`.
 - `test_utilities.h` contains many utility functions for outputting various data structures such as vectors or graphs. Use these whenever possible. 

For examples only:

 - The example's name should match the function whose usage it demonstrates.
 - All examples must be included in the documentation, within the doc comment of the relevant function. The syntax to use is `\example examples/simple/igraph_something.c`.

### What and how to test?

 - Be sure to exercise functions as fully as possible.
 - The [[Checklist for new (and old) functions]] contains tips on what edge cases to pay attention to.

### Writing to disk

If a test needs to write temporary files to disk, use `TEST_TMP_FILE("name")` with an appropriate name. The macro `TEST_TMP_FILE` is defined in `test_utilities.h` and will add a prefix unique to the given name. See the `ncol` test for an example.

### Tips and things to pay attention to

 - Make sure that when everything is as expected, the test program returns with exit code 0 (**don't forget the `return 0`**).
 - Do not record the program's output blindly when creating `.out` files. Do verify manually that the output is indeed as expected. 
 - Simple things, such as an expected value, can be checked using `IGRAPH_ASSERT(value == 42)`. If the test fails, `IGRAPH_ASSERT` will print an informative message that includes the line number. _Do not use `assert` from `assert.h` as it gets disabled when compiling in "release" mode with `NDEBUG` defined!_
 - More complicated things, such an expected output vector, are better tested by printing them and using an `.out` file.
 - Try to write tests in such a way that if they fail, it is easy to tell what exactly failed. For example, when outputting many values, also output what they are, e.g. `printf("Foo centrality for g1:\n"); print_vector(&foo);`.
 - `test_utilities.h` contains many useful helper functions for printing vectors, matrices and graphs in a way that is suitable for tests, or checking for expected errors. Use them.
 - Use `CHECK_ERROR()` to test that a call fails with a specific error code. In randomized tests, where it is not known in advance which inputs are invalid, call `igraph_set_error_handler(igraph_error_handler_ignore)` before the loop so that expected errors do not abort the test, check the returned `igraph_error_t` directly, and restore the previous handler afterwards.
 - After adding an `.out` file, it is necessary to re-run `cmake`, otherwise it will not be used.
 - When using an `.out` file, ensure that the test output does not depend on `IGRAPH_INTEGER_SIZE`, which may be either 32 or 64, depending on the current platform and configuration.
 - **Test must be fast.** They should take time at most on the order of 0.01 s, unless testing a feature absolutely requires longer runtimes.

### Running tests

After making any modifications to test, re-run `cmake ..` in the build directory. In most cases this happens automatically, but not in special circumstance, such as when adding a new `.out` file.

A simple and platform independent way to build and run all tests with a single command is `cmake --build . --target check`.

To build and run tests in parallel on 4 cores (`-j4`), use

```
cmake --build . --target build_tests -j4
ctest --progress --output-on-failure -j4
```

### Debugging tips

 - A single test can be re-built by building the target `test_testname`. For example, to only build `igraph_bridges.c`, use `make test_igraph_bridges`. The test program executables will appear in the `tests` subdirectory of the build directory. Thus, you can run the `igraph_bridges` test by executing `tests/test_igraph_bridges` from the build directory.
 - If igraph was built with AddressSanitizer support, every error will be accompanied by a stack trace. This eases debugging. Within the CI checks, `igraph.igraph (linux_static_vendored)` has AddressSanitizer enabled. Look at the output of this check to see the stack traces.

### Advanced topics

 - **Skipping tests:** If the program returns the exit code 77, the test is skipped. For an example, see `tests/unit/tls1.c`.
