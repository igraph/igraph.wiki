**Note: igraph 1.0 was released. This page is currently outdated, and is pending triage and restructuring for igraph 2.0. Please ignore it.**

This document keeps track of planned major changes for 1.0 that have a global impact on the library, affecting many different functions. Modifications to individual functions that do not have broad impact are not listed here. See also [[Planned API changes for 1.0]].

### Re-working progress handling

Progress handling can't be improved due to no support for nesting functions that report progress.

 - https://github.com/igraph/igraph/issues/1884
 - https://github.com/igraph/igraph/issues/2199

### Re-working attribute handling

There is no public interface for many basic attribute operations, such as setting individual attribute values. The way to do this is specific to each attribute handler.

 - https://github.com/igraph/igraph/issues/2073
 - https://github.com/igraph/igraph/issues/1317

Apparently there's also no way to retrieve the type of an attribute, which would be needed by others:

 - https://github.com/shadow/tgen/blob/fa98ebdcd309e1e5a3d9596e58dda05efd99c5e7/src/tgen-markovmodel.c#L96

### Re-work graph union / intersection

This has an impact on attribute handling.

 - https://github.com/igraph/igraph/issues/2258

### Support for ILP64 BLAS/LAPACK

Currently igraph assumes that BLAS/LAPACK use an `int`-equivalent to represent integers, and does not support 64-bit BLAS/LAPACK.

 - https://github.com/igraph/igraph/issues/2033

### Consistent representation of permutations

The representation of permutations is inconsistent. Some functions use a "direct", some an "inverse" representation.

 - https://github.com/igraph/igraph/issues/1930

### Unifying the handling of "mapping" vectors

The representation of mappings from new vertex IDs to old vertex IDs or vice versa is consistent with user expectations in most functions; however, there are two exceptions (`igraph_induced_subgraph_map()` and `igraph_delete_vertices_idx()`) where one of the mapping vectors uses an offset of +1 to allow zero to represent "unmapped" vertices. This will be fixed in 1.0.

 - https://github.com/igraph/igraph/issues/2255

