## OSS-fuzz

igraph's graph format readers are currently being fuzzed continuously on [OSS-fuzz](https://oss-fuzz.com/docs). We are also experimenting with using fuzzers to check the correctness of some other functions.

Part of the setup lives in the igraph repo, https://github.com/igraph/igraph/tree/master/fuzzing. Another part lives in the OSS-fuzz repo, https://github.com/google/oss-fuzz/tree/master/projects/igraph

## Fuzzing locally

We can build "fuzz targets", i.e. an executable for each file within the `fuzzing` directory, using CMake. The method to build them that is described here is meant to be convenient specifically for local fuzzing, and differs from the `build.sh` method used on OSS-fuzz.

Use a Clang with libfuzzer support. Open-source Clang has it, Apple Clang does not. If you are on a Mac, install open-source Clang using MacPorts or Homebrew.

Configure igraph with `-DBUILD_FUZZING=ON` then build the `build_fuzzers` target. This adds `-fsanitize=fuzzer-no-link` to igraph and `-fsanitize=fuzzer` when building the fuzz targets. Note that `-fsanitize=fuzzer` links a special `main` function, so it must only be used with the fuzz targets.

It makes sense to also enable sanitizers.

## How to use the fuzz targets?

There will be one executable for each fuzz target. You can run them in the following ways:

 - Just run them to fuzz with random data.
 - Provide a directory as the command line argument to take the initial test cases from there. The fuzzer will further mutate them.
 - Provide a file as the command line argument to run with a _single_ test case.
 - Use the `-minimize_crash=1` command line parameter, along with a test case, to produce a minimal test case.
 - Use `-help=1` to get help.

The [libFuzzer documentation](https://llvm.org/docs/LibFuzzer.html) describes further command line options.

## Build recipes (for convenience)

#### MacPorts

```
CC=clang-mp-23 CXX=clang++-mp-23 cmake .. -DBUILD_FUZZING=ON -DUSE_SANITIZER=Address -DCMAKE_BUILD_TYPE=Debug
cmake --build . --target build_fuzzers
```

The fuzzer executables will be placed in the `fuzzing` directory within the build directory.

## Running the test suite when igraph is configured with `-DBUILD_FUZZING=ON`

Fuzzing mode interferes with the test suite. If you need to run both tests and fuzzers, it is best to build them in separate build directories.

If you want to try to build tests anyway, enable sanitizers. Without this, the test executables won't link. Note that some of the test executables may not function correctly; in particular the DrL test crashes with SIGILL Illegal instruction on Apple Silicon macs.