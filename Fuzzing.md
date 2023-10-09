## OSS-fuzz

igraph's graph format readers are currently being fuzzed continuously on OSS-fuzz, see https://oss-fuzz.com/

Part of the setup lives in the igraph repo, https://github.com/igraph/igraph/tree/master/fuzzing Another part lives in the OSS-fuzz repo, https://github.com/google/oss-fuzz/tree/master/projects/igraph

## Testing fuzzers locally

Use a Clang with libfuzzer support. Open-source Clang has it, Apple Clang does not.

Configure igraph with `-DBUILD_FUZZING=ON` then build the `build_fuzzers` target. This adds `-fsanitize=fuzzer-no-link` to igraph and `-fsanitize=fuzzer` when building the fuzz targets.

It makes sense to also enable sanitizers. Without this, the test executables won't link. Note that some of the test executables may not function correctly when igraph is built in this mode; in particular the DrL test crashes with SIGILL Illegal instruction on Apple Silicon macs.