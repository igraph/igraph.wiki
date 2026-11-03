**Go through this checklist when implementing new functions for igraph.**

### Basics

 - Did you use `IGRAPH_CHECK` where necessary?

 - Did you make the function interruptible?

 - Did you make sure that all allocated memory is freed even if the function is interrupted? (See `IGRAPH_FINALLY`.)

 - Did you include the function definition in `interfaces/functions.yaml`? This file is used by the high-level interfaces. See the [Stimulus documentation](https://github.com/igraph/stimulus/blob/main/docs/index.mdx) for help with the syntax.

### Check the input for validity

 - Did you think about whether this algorithm (or its implementation) works with undirected/directed graphs? Graphs with self-loops? Graphs with multi-edges?

 - If the function ignores edge directions, but does not work with multigraphs, did you consider that a directed graph with reciprocal edges (`1->2`, `2->1`) is effectively treated as a multigraph?

 - If the input is a graph: Did you check edge cases, such as the null graph, singleton graph, etc.? Special cases such as complete graphs, disconnected graphs, etc.?

 - If the algorithm works with weighted graphs, does it require non-negative or strictly positive weights? Does the program check the weight vector for validity (including length and the absence of NaN values)?

 - Could some input parameters lead to integer overflow with disastrous effects (such as segmentation fault)? Use the macros from `math/safe_intop.h` for overflow-safe arithmetic, if necessary. When creating new graphs from an `edges` vector, pay attention to the allocation of this vector. Does it exceed the maximum size?

### For implementations that use C++

 - Make sure to catch any exceptions and translate them to igraph error codes. No exception should escape an `extern "C"` function. Remember that C++ standard library functions may throw exceptions too (e.g. out of memory). `core/exceptions.h` (in particular, the `IGRAPH_HANDLE_EXCEPTIONS` macro therein) can help with this.

### When integrating a library

 - Some libraries print debugging output to the console using `printf`/`fprintf`. Make sure this printing is disabled.
 - Some libraries use random numbers. They must be patched to only use igraph's own random number generator.
 - Some libraries abort the program on error. igraph functions must never call `abort()`. If the library's error conditions cannot be converted into igraph errors (`IGRAPH_ERROR`) while ensuring that all resources (e.g. memory) are freed in error conditions, use igraph's fatal error handler (`IGRAPH_FATAL`).

### Documentation

 - Remember to document what is valid input (see _Check input for validity_ section above).

 - When adding references, make sure to use a DOI-based permalink. Such links are guaranteed not to break.

 - When appropriate, mention reasonable default parameter values, as a guide to the maintainers of the high-level interfaces.

 - When adding new functions, include `\experimental` as the first line of the documentation text.

 - Follow the [[Documentation guidelines]].

### New functions are usually marked experimental

If you added a new function, it should be marked as "experimental", except in special cases. Do this by:

 - Adding `\experimental` in the documentation, just after `\brief`, separated by empty lines from the preceding and following text.
 - Adding `IGRAPH_EXPERIMENTAL` to the function declaration in public headers.

### Changelog

 - After merging a new feature or a breaking change, immediately add a note in [CHANGELOG.md](https://github.com/igraph/igraph/blob/main/CHANGELOG.md) under the [main] heading.