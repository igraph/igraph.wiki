Most of the following settings are undocumented, but useful during igraph development. For documented aspects of configuration and installation, see https://igraph.org/c/html/latest/igraph-Installation.html

## CMake flags

 - `-DIEEE754_DOUBLE_ENDIANNESS_MATCHES=YES` forces the IEEE-754 endianness test to succeed. This is useful e.g. on the Windows UWP platform where CMake's `try_run()`, used by this test, does not work because executables cannot be run.
 - `-DFORCE_COLORED_OUTPUT=ON` forces compiler diagnostics to use colours with GCC and Clang even when not outputting to a terminal. This is useful to enable colours when using `ninja`.
 - `-DFLEX_KEEP_LINE_NUMBERS=ON` includes line numbers in Flex and Bison's output. This allows diagnostic and error messages to refer to the original Flex and Bison files instead of the generated source files, which will differ from Flex/Bison version to version. However, this also causes absolute paths to be included in the generated sources, which may reveal private information about your system (such as the path to the igraph sources which may include the name of your home directory, i.e. your username).

## Build targets

The following targets are useful to build manually using `cmake --build . --target targetname`.

 - `all` (the default) builds only the library.

#### Testing

 - `check` builds and runs tests. This is the usual way to run the entire test suite.
 - `test` runs tests and examples (but does not build them).
 - `build_tests` builds all tests and examples.
 - `build_fuzzers` builds fuzzers, if enabled, but it needs special configuration. See [[Fuzzing]].
 - `test_name` or `example_name` builds the test or example program `name.c`. This is useful for (re)building individual tests. These tests can then be run selectively using `ctest -R testname --output-on-failure`.

#### Benchmarking

 - `build_benchmarks` builds all benchmarks.
 - `benchmark` builds and runs all benchmarks. It is best to first finish building benchmarks using the `build_benchmarks` target, then wait for the CPU to cool before running them, to avoid thermal throttling.
 - `benchmark_name` builds the benchmark program `name.c`. This is useful for (re)building individual benchmarks. The `benchmark_name` executable will be present in the `tests` directory.

#### Documentation

These will only work if all necessary tools were detected during configuration time.

 - `doc` builds documentation in all formats.
 - `html` builds only the HTML documentation.
 - `pdf` builds only the PDF documentation.
 - `info` builds the Texinfo documentation.

#### Other

 - `parsersources` generates C sources for the file format parsers (from the Bison and Flex files). This is useful if you need all C source files to be present, for example so that an IDE can index them.
 - `dist` creates a ready to compile source archive that includes the parser sources and HTML documentation. This is how source archives published through GitHub releases are generated.

## Continuous integration

Pull request checks run on Azure Pipelines and on GitHub Actions.

**Azure Pipelines** runs the main build-and-test matrix (Linux, macOS, Windows; static and shared; vendored and external dependencies; 32- and 64-bit `igraph_int_t`). The `linux_static_vendored` job is the most stringent: Debug build with Address and Undefined sanitizers, extra sanitizer options, and generated locales so that `igraph_enter_safelocale()` is exercised. Look at it first when a PR fails. `linux_static_vendored_32` is the same configuration with 32-bit integers.

Azure results can be read without a login through the REST API, which is useful for AI coding agents:

 - Builds for a pull request: `https://dev.azure.com/igraph-team/igraph/_apis/build/builds?api-version=7.0&branchName=refs/pull/<PR>/merge`
 - Jobs and log URLs of one build: `https://dev.azure.com/igraph-team/igraph/_apis/build/builds/<id>/timeline?api-version=7.0`
 - One log: `https://dev.azure.com/igraph-team/igraph/_apis/build/builds/<id>/logs/<n>?api-version=7.0`

**GitHub Actions** runs MSYS2 (Windows/MinGW), Stimulus (checks that `interfaces/functions.yaml` matches the C prototypes), Codecov, CodeQL, CIFuzz and emulated architectures.
