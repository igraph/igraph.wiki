This document keeps track of planned major changes for 0.11 that have a global impact on the library, affecting many different functions. Modifications to individual functions that do not have broad impact are not listed here. See also [[Planned API changes for 0.11]].

### Re-working progress handling

Progress handling can't be improved due to no support for nesting functions that report progress.

 - https://github.com/igraph/igraph/issues/1884
 - https://github.com/igraph/igraph/issues/2199

### Re-working attribute handling

There is no public interface for many basic attribute operations, such as setting individual attribute values. The way to do this is specific to each attribute handler.

 - https://github.com/igraph/igraph/issues/2073
 - https://github.com/igraph/igraph/issues/1317

### Support for ILP64 BLAS/LAPACK

Currently igraph assumes that BLAS/LAPACK use an `int`-equivalent to represent integers, and does not support 64-bit BLAS/LAPACK.

 - https://github.com/igraph/igraph/issues/2033

### Consistent representation of permutations

The representation of permutations is inconsistent. Some functions use a "direct", some an "inverse" representation.

 - https://github.com/igraph/igraph/issues/1930

