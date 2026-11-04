# Benchmarking igraph

### Running benchmarks

The benchmark programs are contained in `tests/benchmarks`. Build them using the `build_benchmarks` target, and run them individually, or run them all together using the `benchmark` target.

### Considerations about multi-threading

BLAS implementations are often multi-threaded. igraph uses BLAS both directly and through ARPACK. To control the (maximum) number of threads, set the following environment variables:

 - `VECLIB_MAXIMUM_THREADS` for Apple Accelerate (macOS only)
 - `OPENBLAS_NUM_THREADS` for OpenBLAS
 - `MKL_NUM_THREADS` for MKL

Be aware that on some platforms it is possible for igraph to use one BLAS library directly and another one through ARPACK. When igraph is compiled with an external ARPACK, that ARPACK is not necessarily using the same BLAS as igraph itself is using.

Some igraph functions also use OpenMP. Use `OMP_NUM_THREADS` to control the number of threads.  Currently, the following part of igraph use OpenMP:

 - PRPACK (PageRank functions with PRPACK method)
 - plfit (`igraph_power_law_fit`)

### Writing benchmarks

_Also written for AI coding agents._

Benchmarks are standalone C programs in `tests/benchmarks/`, registered with `add_benchmarks()` in `tests/CMakeLists.txt` and built with the `benchmark_<name>` target. Include `bench.h`, call `BENCH_INIT()` at the start of `main()`, and wrap each measured block in `BENCH("description", code)`. `REPEAT(code, n)` runs a block n times, to scale up cases that are too fast to time. Seed the random number generator so that inputs are reproducible, and print nothing besides the `BENCH` lines.

Aim for about 1 second per timing. Timings below about 0.1 seconds are not accurate; timings above about 10 seconds make the benchmark tedious to use. Prefer a few representative cases (sizes, densities, parameter values that exercise different code paths) over a full grid: a program should have between roughly 4 and 20 timings and finish in under a minute.

When timings are meant to be compared with each other, for example the same function on graphs with similar vertex and edge counts but different structure, or different methods on the same graph, choose inputs so that the comparison is meaningful. Keeping them comparable can push some timings above 1 second; that is fine.

Measure in a Release build without sanitizers, with LTO and as a shared library (`-DCMAKE_BUILD_TYPE=Release -DIGRAPH_ENABLE_LTO=ON -DBUILD_SHARED_LIBS=ON`), on a machine that is otherwise idle. `BENCH` reports real, user and system time with millisecond resolution.
