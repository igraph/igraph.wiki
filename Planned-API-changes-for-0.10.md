We will break a significant part of the API in version 0.10 when we finally transition from `igraph_vector_t` to `igraph_vector_int_t` (32-bit or 64-bit) to store values that are treated as indices (e.g., vertex or edge indices). We should take this opportunity to also fix any long-standing issues with the current igraph API design. This wiki page lists proposals for additional changes in the API of version 0.10 that are _not_ directly related to the integer transition.


## Open, _non-wishlist_ issues that imply an API change

- [ ] Jaccard and Dice similarity should allow from_vs and to_vs instead of a single vs ([#175](/igraph/igraph/issues/175)).
- [ ] Handling arbitrary delimiters in edge list files ([#797](https://github.com/igraph/igraph/issues/797)), and / or adding a proper CSV parser with an arbitrary delimiter and a quoting character?
- [ ] BFS/DFS output redesign ([#814](https://github.com/igraph/igraph/issues/814)). Right now the output of the BFS/DFS traversal contains several vectors (`father`, `pred` etc) where the i-th element refers to the i-th vertex, and these vectors contain NaN for unvisited vertices (will change to -1 with the integer transition if nothing changes). I'm not sure if this is the best representation, especially if the graph is very large but the BFS/DFS traverses only a small part of it. The alternative would be to consider the `order` vector as the primary result, and list the parent / predecessor vertices in `father`, `pred` etc in the order the vertices appear in `order`.
- [ ] `fixed` argument of DrL layout should be removed as it never worked anyway ([#916](https://github.com/igraph/igraph/issues/916))
- [ ] `VECTOR` and `STR` pollute the C global namespace ([#1001](https://github.com/igraph/igraph/issues/1001)). This is a valid argument; OTOH, working with igraph becomes much more tedious if these were renamed to `IGRAPH_VECTOR` and `IGRAPH_STR`. My proposal was to protect these with a macro named `IGRAPH_PLEASE_DONT_POLLUTE_THE_GLOBAL_NAMESPACE`; users who are concerned with us hijacking `VECTOR` and `STR` could then define this macro before including igraph headers and then get the `IGRAPH_`-prefixed variant.
- [ ] Multiple problems with `igraph_unfold_tree()` ([#1146](https://github.com/igraph/igraph/issues/1146)), the biggest one being that it accepts multiple roots but does not handle them properly. Another proposal is to return the edge index mapping.
- [ ] Some functions that take an `igraph_bool_t loops` argument should take an enum instead that allows the user to specify whether loops should be counted once, twice or not at all ([#1193](https://github.com/igraph/igraph/issues/1193)).
- [ ] Callback versions of clique and maximum independent vertex set finder functions ([#1220](https://github.com/igraph/igraph/issues/1220)).
- [ ] Callbacks should return an `igraph_error_t` to allow errors from callbacks to propagate back to the igraph core, and also for planned termination of the search by the user (by returning `IGRAPH_STOP`) ([#1791](https://github.com/igraph/igraph/issues/1791))


## Other problems that we have found on our own

- [ ] It is impossible to retrieve the edge IDs of all the edges between two vertices without knowing in advance how many such edges there are; there should be an obvious way to retrieve all such edge IDs into an integer vector.
- [ ] Callbacks should be consistent in the sense that they should _maintain_ their ownership over vectors and other dynamically allocated objects passed to the user in the callback; this is because in the vast majority of cases the user is using a callback because he is _not_ interested in storing all the items it receives via the callback. Currently this is not consistent; for instance, the callbacks in `igraph_maximal_clique_callback()` pass a newly allocated vector to the user, and the user is responsible for freeing it if he does not want to hold on to it, which leads to lots of unnecessary allocations and deallocations when the user is simply aggregating something from the cliques (e.g., finding the size of the largest clique).

## Caching of graph properties

Caching of commonly needed graph properties (such as multigraph, loops, connected, etc.) is going to require changes to the graph data structure and the "small core" API. It would make sense to do this at the same time, as the project is not very large (not nearly as large as the integer transition).  We still need to open an issue for this and describe a concrete proposal.

## Suggestions that should be discussed

- Some functions like hub_and_authority_scores take an igraph_arpack_options_t, which makes the interface harder to understand than necessary. Can't we just set the default options?
- Should igraph_decompose_destroy() exist as a separate function for vector_ptr destruction? Shouldn't the general vector_ptr destructors handle it?