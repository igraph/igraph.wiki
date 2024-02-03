**Note:** The remaining issues in this list are now retargeted for 0.11. 0.10 is now released with some of the changes described in this document.

----

See also [[Major breaking changes for 0.11]].

----

We will break a significant part of the API in version 0.11 when we finally transition from `igraph_vector_t` to `igraph_vector_int_t` (32-bit or 64-bit) to store values that are treated as indices (e.g., vertex or edge indices). We should take this opportunity to also fix any long-standing issues with the current igraph API design. This wiki page lists proposals for additional changes in the API of version 0.11 that are _not_ directly related to the integer transition.

Checked items are the ones that have already been implemented in the `develop` branch. Items without checkboxes have been declared as 'wontfix'.


## Open, _non-wishlist_ issues that imply an API change

- [ ] Jaccard and Dice similarity should allow from_vs and to_vs instead of a single vs ([#175](/igraph/igraph/issues/175)).
- Handling arbitrary delimiters in edge list files ([#797](https://github.com/igraph/igraph/issues/797)), and / or adding a proper CSV parser with an arbitrary delimiter and a quoting character? **Decision:** Won't fix.
- [ ] BFS/DFS output redesign ([#814](https://github.com/igraph/igraph/issues/814)). Right now the output of the BFS/DFS traversal contains several vectors (`father`, `pred` etc) where the i-th element refers to the i-th vertex, and these vectors contain NaN for unvisited vertices (will change to -1 with the integer transition if nothing changes). I'm not sure if this is the best representation, especially if the graph is very large but the BFS/DFS traverses only a small part of it. The alternative would be to consider the `order` vector as the primary result, and list the parent / predecessor vertices in `father`, `pred` etc in the order the vertices appear in `order`. **Postpone. We break API, need specific proposals for solutions.**
- [X] `fixed` argument of DrL layout should be removed as it never worked anyway ([#916](https://github.com/igraph/igraph/issues/916))
- [ ] `VECTOR` and `STR` pollute the C global namespace ([#1001](https://github.com/igraph/igraph/issues/1001)). This is a valid argument; OTOH, working with igraph becomes much more tedious if these were renamed to `IGRAPH_VECTOR` and `IGRAPH_STR`. My proposal was to protect these with a macro named `IGRAPH_PLEASE_DONT_POLLUTE_THE_GLOBAL_NAMESPACE`; users who are concerned with us hijacking `VECTOR` and `STR` could then define this macro before including igraph headers and then get the `IGRAPH_`-prefixed variant.
- [ ] Multiple problems with `igraph_unfold_tree()` ([#1146](https://github.com/igraph/igraph/issues/1146)), the biggest one being that it accepts multiple roots but does not handle them properly. Another proposal is to return the edge index mapping.
- [ ] Some functions that take an `igraph_bool_t loops` argument should take an enum instead that allows the user to specify whether loops should be counted once, twice or not at all ([#1193](https://github.com/igraph/igraph/issues/1193)).
- [X] Callbacks should return an `igraph_error_t` to allow errors from callbacks to propagate back to the igraph core, and also for planned termination of the search by the user (by returning `IGRAPH_STOP`) ([#1791](https://github.com/igraph/igraph/issues/1791)).


## Other problems that we have found on our own

- [X] It is impossible to retrieve the edge IDs of all the edges between two vertices without knowing in advance how many such edges there are; there should be an obvious way to retrieve all such edge IDs into an integer vector. **Fixed, we have `igraph_get_all_eids_between()` now.**
- [X] Callbacks should be consistent in the sense that they should _maintain_ their ownership over vectors and other dynamically allocated objects passed to the user in the callback; this is because in the vast majority of cases the user is using a callback because he is _not_ interested in storing all the items it receives via the callback. Currently this is not consistent; for instance, the callbacks in `igraph_maximal_clique_callback()` pass a newly allocated vector to the user, and the user is responsible for freeing it if he does not want to hold on to it, which leads to lots of unnecessary allocations and deallocations when the user is simply aggregating something from the cliques (e.g., finding the size of the largest clique).

  _SzH_: Maybe another way to put it: Will the callback have access to bits of the internal state of the main algorithm? _TN_: Of course, the callback may take this argument as `const`.

  _TN_: Argument for not having the callback own the vector: Sometimes we use the callback function just for counting. The callback function throws the data away right away. Why should we be forced to make an expensive copy then? (Maybe the main algorithm is re-using the same vector internally.)

  _TN_: If we have iterators, they need to make a copy anyway.

  Keep an eye on benchmarks, make sure there's no severe performance impact.

- [ ] `igraph_contract_vertices()` and `igraph_simplify()` simply throw away the vertex / edge attributes if the user specifies no attribute combination object, even for unaffected vertices / edges. We should evaluate whether this makes sense -- maybe it would be better to keep the "first" attribute from any groups of vertices / edges that are merged into one during these operations, or make it possible for the attribute handler to specify "null values" for the attribute types and then use the null values whenever multiple vertices / edges are merged into a single one (while keeping the vertex / edge attributes for cases when the original vertex / edge is unaffected by the operation).
- [ ] `igraph_to_undirected()` is inconsistent w.r.t. the handling of edge attributes. When the mode is `IGRAPH_TO_UNDIRECTED_EACH` and the user specifies no attribute combination object, the edge attributes are copied to the new graph verbatim. When the mode is anything else and there is no attribute combination object, the edge attributes are discarded. The behaviour should not depend on the `mode` argument.
- [X] `igraph_get_stochastic()` returns the stochastic adjacency matrix of a graph as a _dense_ matrix and it requires an _initialized_ matrix object. `igraph_get_stochastic_sparsemat()` returns the same matrix as a _sparse_ matrix and it requires an _uninitialized_ matrix object. This is inconsistent, but maybe it can be explained with how sparse matrices are constructed in general, in which case it is okay but needs to be emphasized.

  **Fixed:** `igraph_get_stochastic_sparse()` and `igraph_get_adjacency_sparse()` now both take an _initialized_ sparse matrix (just like any other igraph function) and they resize the matrix as needed.

## Caching of graph properties

- [ ] Caching of commonly needed graph properties (such as multigraph, loops, connected, etc.) is going to require changes to the graph data structure and the "small core" API. It would make sense to do this at the same time, as the project is not very large (not nearly as large as the integer transition).  We still need to open an issue for this and describe a concrete proposal.

## Suggestions that should be discussed

- [X] Some functions like `hub_and_authority_scores` take an `igraph_arpack_options_t`, which makes the interface harder to understand than necessary. Can't we just set the default options?
  - *TN*: sometimes you need to override the default ARPACK options if the algorithm does not converge and you want to increase the maximum number of iterations. This is the most typical use-case. It also provides some statistics about the last ARPACK operation upon returning from the function. Not sure if anyone have used these ever, though. I'd actually like to hide the fact that we are using ARPACK, but the convergence can really be problematic in certain graphs and it is good if the user has an escape hatch to tweak ARPACK's behaviour.
  - *SzH:* Agreed.
  - *DN:* Can we accept a NULL pointer to use default options? Then users can first try it without knowing about ARPACK, and then tweak if they have to.
  - **Decision:** Allow `NULL`.
- [X] Should `igraph_decompose_destroy()` exist as a separate function for `vector_ptr` destruction? Shouldn't the general `vector_ptr` destructors handle it?
   - *SzH*: This is not about `decompose` but about lists of `igraph_t` objects. So why tie it to `decompose`?
   - **Decision:**  This will be discussed together with the type-specific "pointer vectors". We will have an "graph list" type and `decompose_destroy` will be eventually replaced (initially deprecated) by the destructor of that type. **More discussion later when new types are introduced.**
   - **Done:** We now have `igraph_graph_list_t` and `igraph_decompose()` uses that so all is good.
- [X] Do we need `igraph_order_t`? It is used to signify increasing / decreasing sorting order. Since it's a two-values enum, we could simply use a boolean instead. Right now some functions use a boolean and some `igraph_order_t`. This should be made consistent across the library.
  - *TN*: two-value enums are used for readability; i.e. it is easier to see that `some_igraph_func(g, IGRAPH_DESCENDING)` does something in descending order than `some_igraph_func(g, 0)`, that's why I typically write the latter as `some_igraph_func(g, /* reversed = */ 0)`. This reasoning applies to all two-valued enums in the API.
  - *SzH:* The above was not my suggestion, but shall we make all functions use `igraph_order_t` then? Can someone add the list of affected functions here? Are there any which use Booleans but "True" represents ascending, and not descending (i.e. the opposite of the numerical values in `igraph_order_t`)?
  - **Decision:** Replace order-controlling booleans with an `order_t` everywhere.
- [ ] Shouldn't similarity functions (i.e. `cocitation`, `bibcoupling`, `jaccard`, `dice`) return `igraph_sparsemat_t` instead of `igraph_matrix_t`? These functions are now listed in `igraph_cocitation.h`, perhaps this should also be changed to `igraph_similarity.h`? We can then also create a `src/similarity` and split `cocitation.c` into the various similarity functions.
  - *SzH:* I support using sparse matrices. No comment on code reorganization.
  - **Decision:** Do introduce a sparse version. Maybe deprecate the dense **later** if it is clear that it is not necessary (to be seen, from experience, if dense one is useful in the long term).
- [X] Should we remove all internal use of `igraph_spmatrix_t` in favour of `igraph_sparsemat_t`, and deprecate the function?
  - *TN*: `igraph_spmatrix_t` is already marked as deprecated in the entire `develop` branch. The only function that uses it is `igraph_get_adjacency_sparse()`, which is also marked as deprecated. We can remove these in 0.11.
  - `igraph_get_adjacency_sparse()` returns a `spmatrix_t` right now. This function will need to change in 0.10—return a `sparsemat_t`.
  - Naming convention: sparse variant of functions have `_sparse` suffix.
  - **Decision:** All agree.
- [X] `IGRAPH_TOTAL` of `igraph_neimode_t` is never used, I think we can simply remove it?
  - *TN*: It's simply an alias to `IGRAPH_ALL` and I think it never gained much popularity. We can remove it.
  - *SzH:* +1.
  - **Decision:** All agree. `IGRAPH_TOTAL` removed in version 0.10.

- [X] We previously discussed creating a special `igraph_vector_of_vector_int_t` in addition to the general `igraph_vector_ptr_t` that would always contains only `igraph_vector_int_t`. This would simplify some of the aspects of ownership and memory management. It seems like a good opportunity to make that transition for 0.10. I can't find where we discussed this previously, perhaps we never put this in writing anywhere.
  - *SzH:* I cautiously support this, i.e. adding one vector-holding container for each vector type. I suggest the concise naming `vector_list`, `vector_int_list`, etc., meaning "list of integer vectors".
  - **Agreed**, but discuss details on another day.
  - **Implemented** as `igraph_vector_int_list_t`.
- [X] Similar to the previous item, should we support creating a special `igraph_vector_of_igraph_t`? There are quite a few functions that use pointer vectors to store multiple graphs.
  - **All agree**
  - **Implemented** as `igraph_graph_list_t`.
- [X] Should `igraph_get_eids(_multi)` perhaps be split in two functions? Essentially it operates in two distinct modes already, and to me it seems cleaner to separate them really into two separate functions `igraph_get_eids` (for the `pairs`) and `igraph_get_eids_path`.
   - **Decision:** Tamás will look at the low-level functions, and come up with a simple and consistent API where each function has a single purpose.
   - **Update from Tamás:** `igraph_get_eids()` now takes vertex pairs only; there is a helper function to expand a vertex path vector into a pairlist. `igraph_get_eids_multi()` is gone, but we have `igraph_get_all_eids_between()` instead.
- [X] Should `igraph_clusters` be renamed to `igraph_connected_components`, which is the usual name in graph theory? Note that we have `igraph_biconnected_components`.
  - *TN*: I'm in favour; we can keep `igraph_clusters()` as a deprecated alias and remove it in 0.11.
  - **Agreed.**
- [X] Should `igraph_tree` be renamed to something like `igraph_kary_tree`? It cannot generate any tree. We _could_ add a function that can generate arbitrary trees, e.g. for a tree or forest on `n` nodes, the input can be a vector `p` of length `n` where `p[i]` is the index of vertex `i`'s parent in the tree. If `p[i] == -1`, there is no parent (it's a root in a forest). This si essentially the parent vector returned by `igraph_bfs/dfs`.
  - *TN*: It took me a while to realize that `kary` is actually k-ary :) Can we call it `igraph_regular_tree` instead? We can then make `igraph_tree` a deprecated alias to it and remove it in 0.11.
  - *SzH*: I am not sure I support the term *"regular"* because it implies that all degrees are the same. In a binary tree, all non-leaf degrees are 3, _except_ at the root, where it is 2. In a regular tree, the root should have degree 3 as well. A quick search seems to indicate that this is indeed how "regular tree" is used most of the time, thought there are exceptions. More literature search needed.

    What do other systems call this function? networkx: `full_rary_tree`, Mathematica: `KaryTree`, Maple: `CompleteKaryTree`, Sage: `BalancedTree`. Most common is "x-ary" with your favourite choice of "x". While `balanced_tree` is tempting, I note that igraph may not return a truly balanced tree depending on how many vertices are requested. There are two approaches in general: (1) input is number `n` of nodes (networkx, igraph, Mathematica), and depending on `n`, the tree may be incomplete (2) input is number of levels (Sage, Maple), tree is always fully balanced.
  - *SzH*: I would like to have a separate and different `igraph_regular_tree(igraph_integer_t k, igraph_integer_t levels)` function as a special case of `igraph_symmetric_tree()` being implemented in [PR #1859](https://github.com/igraph/igraph/pull/1859)
  - **Decision:** Rename to `kary_tree`, and add `regular_tree`.
  - **Update:** `igraph_tree` renamed to `igraph_kary_tree`, `igraph_tree` is kept as a deprecated alias. As for `regular_tree`, that's not API breaking so we can add it any time we want.
- [X] `igraph_lattice`:
  * This should be renamed, as it can only create square lattices (in `n` dimensions), but later we will likely have functions for other types of lattices (tri, hex in 2D)
  * There is a proposal for granular periodicity control, which would be API-breaking ([#1375](https://github.com/igraph/igraph/issues/1375))
  * *TN*: we can add a new function with the periodicity control feature, make `igraph_lattice()` be a deprecated frontend to it with identical signature to what we have now, and then remove `igraph_lattice()` in 0.11.
  * **Decision:** Break it!!! Rename to `rectangular_lattice`, add periodicity control.
- [ ] `igraph_neighbors` and `igraph_degree` should both have fine-grained self-loop controls, just like `igraph_adjlist_init` (count loops zero, one or two times). This is not just a matter of a user-friendly API, but an important need. These three functions (degrees, neighbours, adjlist) are sometimes used together, and certain issues cannot be fixed because right now we cannot match their behaviours. This is necessary e.g. for fixing [#183](https://github.com/igraph/igraph/issues/183) and for allowing VF2 to work on graphs with loops.

   **Decision:** Agree, add loops argument to _public_ version as well.
   
- [X] The naming of shortest path length functions is confusing. Most would assume that `igraph_shortest_paths` returns shortest paths. In fact it returns _distances_, i.e. shortest path _lengths_, and not shortest _paths_. [Example of confused user on SO.](https://stackoverflow.com/q/70083722/) The R interface already uses better terminology (`distances` for distances/shortest path lengths, and  `shortest_paths` for paths), and so does the Mathematica interface. This is a proposal to also update the naming in C.

   **Decision:** Agreed.
   
- [ ] The naming of `igraph_get_incidence()` is not ideal because it deals with _bipartite incidence matrices_. Another (more common) meaning of incidence matrix is the matrix that described the edge-vertex incidence. The edge-vertex incidence matrix is relevant for many applications, such as Kirchhoff's laws / electrical circuits, and we should have it in igraph as well. It would be better to have more specific naming for these functions.

    **Agree:** Rename it. `incidence` --> `bipartite_incidence`, `igraph_get_bipartite_incidence()`.

    These are just throughts, decide on final naming when we add edge-vertex incidence matrix functions:

    `igraph_get_incidence_matrix()` --> edge-vertex incidence matrix

    We do not re-use the name `igraph_get_incidence()` to avoid confusion.

- [ ] There are many functions which can potentially generate a very large number of results, such as clique finders and isomorphism finders. For some applications, it is sufficient to return a single result out of the many possible ones. As discussed before, ideally, this would be done with "iterators". However, that is a big and complicated project. As a stopgap measure, shall we introduce an additional parameter that limits the number of returned results? I.e., we can get all cliques, or at most 1 clique, or at most 10 cliques. This is currently achievable with the callback function interface, so this change would only provide a convenience for C users (in high-level languages it's different). Also, for isomorphisms, we already have a way to return a single one (`igraph_isomorphic_vf2` gets one, `igraph_get_isomorphisms_vf2` gets all of them).

   **Agree.**

- We currently have edge and vertex iterators (and sequences). The interface for iterators that is currently used can perhaps be simplified (e.g. `IGRAPH_EIT_NEXT` does the same things as `IGRAPH_VIT_NEXT`). Should we perhaps try to think about the iterator interface and implement that at least for edge and vertex iterators. We won't be able to implement efficient iterators for 0.10, which can be left for 0.11, but this way we might make a start with the implementation.

   **Postpone** to 0.11

- We currently have a few graph "visitors" (BFS, DFS, random walk). Perhaps we can implement these in terms of a general "iterator" style, so that we don't need to store all results in vectors, but can simply process this exploration in a streaming fashion? This might be a simple enough process to implement as an iterator to start with.

   **Postpone** as related to iterators, 0.11.
   
- [X] Consistent naming for functions that take callbacks? We have `igraph_cliques_callback()`, `maximal_cliques_callback()`, `igraph_motifs_randesu_callback()`, _but_ we have `igraph_isomorphic_function_vf2()` and `igraph_subisomorphic_function_vf2()` instead of `igraph_get_isomorphisms_vf2_callback()` which would fit better into the general naming scheme.

   **Agreed.** At one point write down a naming conventions document.
   **Update:** `igraph_isomorphic_function_vf2()` and `igraph_subisomorphic_function_vf2()` are now renamed.

- [X] Should we remove the `modularity` argument to many community functions? In principle, calculation of modularity of any partition can be done separately, and not all community functions actually optimise this function, and not all community functions return "modularity" as calculated by `igraph_modularity`. It also suggests that modularity is *the* quality function for partition, while it is actually only one of many.

   **Decision:** Case-by-case. E.g. remove from label_prop because it doesn't use modularity internally.
   **Update:** `modularity` argument was removed from `igraph_community_label_propagation()` and `igraph_community_fluid_communities()` because these algorithms clearly do not optimize the modularity. It was kept for `igraph_community_edge_betweenness()`, which does not optimize the modularity _but_ it uses modularity to decide where to "cut" the dendrogram in order to provide a flat clustering.

- We have `igraph_split_join_distance` and `igraph_compare_communities` which uses `igraph_community_comparison_t` to select a specific way to compare functions. These should be made uniform preferably (i.e. both implemented in `igraph_compare_communities` or all as separate functions).

   **Skip for now**

---

Items from this point onwards have not been discussed internally yet.

- Should we consider changing `game` for "random graph models" to something that is a bit clearer? Using "random graph model" might be  clear but perhaps a bit long. Perhaps simply "random" or something, or "generator" (although this is sometimes also used in other contexts) or "model" is simpler, but I'm not sure if it conveys the intended meaning? We could also use something like `rgm` as an abbreviation, but I am not sure if this is clear.

   *SzH:* No strong feelings from my side about renamings, but "game" did always bother me as well. "Game" places the focus on a specific construction process. Some random graph models, such as preferential attachment, are indeed defined in terms of a process. But many others are defined in terms of the desired outcome. For example: sample trees uniformly. We don't care _how_ the sampling works. We care only about the distribution (probability of each possible graph). In fact, `tree_game()` has two very different methods. The same goes for Erdős-Rényi G(n,m): it's defined in terms of the outcome, i.e. sample graphs with `n` vertices and `m` edges uniformly. There are multiple possible implementations.

   *SzH:* The R interface uses `sample`, which is nice and short. So `igraph_sample_trees()` (sample what?), `igraph_sample_forest_fire()` (sample from which model?), `igraph_sample_degseq_graph()` (not `sample_degseq()` because we do not sample degree sequences, but graphs).

   **LATER**

- [X] We have `igraph_heap_init_array` but `igraph_vector_init_copy` to construct heaps and vectors respectively from a C array. We should unify that terminology. `igraph_stack`, `igraph_array3`, `igraph_dqueue` and `igraph_matrix` has no such constructor, but it might be useful?

   *TN:* I tried to improve consistency of naming by always using `init_array()` for cases when something is initialized from an array and `init_copy()` for cases when something is initialized from an object of the same type. The exception for the time being is `igraph_copy()` because `igraph_t` has many constructors and I don't want to force `_init_` into each and every single one of them. As for adding these functions to `igraph_stack`, `igraph_array3`, `igraph_dqueue` and `igraph_matrix`: these are not API-breaking and not urgently needed, hence I consider this bullet point complete.

- [X] It seems we have both `igraph_solve_lsap` and `igraph_maximum_bipartite_matching`. Don't they do the same thing?

  *TN:* No. `igraph_solve_lsap()` is for _balanced_ assignment problems where the number of tasks is equal to the number of workers. Plus, it takes its input as a _dense_ matrix. `igraph_maximum_bipartite_matching()` is for _unbalanced_ problems and its takes its input as a graph (which is essentially a sparse matrix). `igraph_solve_lsap()` is exported but otherwise unused in igraph itself, but it is used by the R interface where it is the workhorse of a `match_vertices()` function that attempts to match two graphs given the adjacency matrices and some seed assignment of vertices. I think there is no action to be taken here, apart from maybe deprecating `igraph_solve_lsap()` eventually if we don't want to maintain it further.

  *SzH:* I'd love to see R's graph matching implementation moved into the C core and made available to other interfaces.

- [X] We have `igraph_Calloc`, `igraph_Realloc` and `igraph_Free` as aliases for the fully uppercase versions. Couldn't we keep only the uppercase versions? We have the fully lowercase versions as functions (to be able to push to the `FINAL` stack), which we should obviously keep. We do not have a fully lowercase `igraph_calloc` or `ighraph_realloc` function, might it not be nice to also introduce those for consistency? We do have `igraph_malloc`.

    *SzH:* Note: `igraph_Calloc()` was replaced by `IGRAPH_CALLOC()` in 0.10. `igraph_Calloc()` was kept for backwards compatibility. What to do depends on whether we consider `igraph_Calloc()` public API. If yes, first deprecate then remove only in 0.11. If not, it's okay to remove in 0.10. Personally, I think it should not be public API for reasons below.

    As for introducing `igraph_calloc()`: If we do this, it can't be consistent with `IGRAPH_CALLOC()`. The macro conveniently takes a typename as second argument while the function must take a size.

    Some notes about why we have `igraph_free()` and `igraph_malloc()` functions. The motivation of `igraph_free()` was to use in `IGRAPH_FINALLY`, which requires a function. `igraph_malloc()` was introduced by myself, so it would be possible for the user to allocate memory that can be safely freed by igraph internally. We guarantee that `igraph_malloc()` and `igraph_free()` always match. At some point, IGraph/M was compiled with a mixture of MinGW and MSVC on Windows. If memory was allocated with `malloc()` from MSVC and freed by `free()` from MinGW, there _could_ be a crash under some circumstances. The typical situation is when using `vector_ptr`: the elements are allocated by the user, but they might be freed internally by igraph.  For this use case, one does not really need `calloc()` with its zeroing behaviour, so perhaps having only `igraph_malloc()` suffices.

    Note that the macros are defined in terms of `calloc()` and `free()`, not `igraph_malloc()` and `igraph_free()`. Thus, if the end user uses `IGRAPH_CALLOC()` instead of `igraph_malloc()`, they will end up with their own system's `malloc()` which may not match igraph's internal `free()`. If we want `IGRAPH_CALLOC()` to be public API, perhaps this should be fixed.

    All this said, mixing C compilers with differing C runtime libraries is just not a good idea. Matching malloc/free is not the only potential problem. There are many other things, such as whether `FILE *` pointers are compatible. We don't necessarily need to support problematic practices like compiler mixing.

    *TN*: I've tried to sort this out in the codebase. We now have all-uppercase macros and all-lowercase functions that call the all-uppercase macros, and all the all-lowercase functions are documented. We can use the all-uppercase macros if we want to save a function call. The reason why the macros are defined in terms of `calloc()`, `malloc()`, `realloc()` and `free()` is because these are the _definitive_ sources of truth for the allocators that we use. `igraph_calloc()`, `igraph_malloc()`, `igraph_realloc()` and `igraph_free()` simply call the macros, but because these are _functions_, it means that the macros are expanded at compilation time so they point to whatever allocator igraph is using internally. Users should _not_ use the macros in their own code (they are not even documented) because using them in their own could would mean that the macros are resolved to whatever allocator _their_ code is using and not igraph's allocators.

- Standardize argument order. The "input" argument (often an `igraph_t`) is typically the first argument. The "output" argument (often simply called `res`) is often the second argument, but sometimes also the last argument. Parameters for the function that affect the operation are sometimes provided as final argument, sometime provided between input and output. By standardizing this, it might make it easier to readily see how to use a certain function.

    **LATER**

- [x] Should we remove `igraph_local_scan_0`? It is simply equal to `igraph_degree` or `igraph_strength`, so I don't see the benefit of this function. Anyone interested in this will probably use `igraph_degree` and `igraph_strength` anyway, not `igraph_local_scan_0`. Similarly, should we really keep `igraph_local_scan_1_ecount` when people can just use `igraph_local_scan_k_ecount` with `k=1`? Similar remarks can be made for `igraph_local_scan_.*_them`. In addition, `igraph_local_scan_neighborhood_ecount` is not clear what it actually does. Is it using `igraph_local_scan_1_ecount`, or something else? Again, this could be simplified to just use `igraph_local_scan_k_ecount` and make the pre-calculated `neighborhoods` an optional argument.

    *TN*: In my opinion `igraph_local_scan_0()` is such a simple piece of code that it has no maintenance burden and it's unlikely to generate additional burden in the future, so I'd keep it. If it really bothers you guys, we need to go through a deprecation cycle, which _adds_ burden compared to the current situation. `igraph_local_scan_1_ecount()` is an optimized implementation of the case of `k=1` and `directed=FALSE` (just like `igraph_local_scan_0()` is an optimized implementation of the case of `k=0`), and it is called appropriately from `igraph_local_scan_k_ecount()` so again, there's no harm in keeping it and the deprecation would just add more work. As for unifying `igraph_local_scan_k_ecount()` and `igraph_local_scan_neighborhood_ecount()`, this would mean that you have a function where _either_ you need to specify `k` and ignore the neighborhood argument, _or_ you need to specify the neighborhood argument and ignore `k`, so it's the typical two-functions-in-one situation that I'd rather like to avoid. I mark this as resolved but feel free to reopen if you disagree.

- Could we revise whether `RNG_BEGIN` and `RNG_END` are really needed in the C core? They are required to support the R interface basically, getting and putting the RNG state. However, I think these calls can be transferred to the R interface. People using the C interface would be accustomed to seeding an RNG manually anyhow, so for C users it won't be necessary I believe.

    **Postpone until just before 0.10 would be released, depending on needs of R interface.** (Or maybe after 0.10.)

- Could we rename `igraph_count_multiple` to `igraph_edge_multiplicity`?

   **No stylistic (as opposed to functional) name changes in 0.10**

- Could we change `igraph_is_multiple` to return `true` (i.e. `1`) for each edge that is part of a multiple instead of only the first one? The current syntax is also not entirely unambiguous: what second edge will be marked as multiple if the "first" multiple edge is not provided in the `igraph_es_t` edge sequence? 

    *SzH*: Related: https://github.com/igraph/rigraph/issues/484

    The function `igraph_get_all_eids_between()` can now be used to retrieve all edges between two vertices.

    **LATER**

- Additionally, could we change the name to `igraph_is_multiple_edge`?

   **LATER**

- Could we rename `igraph_has_multiple` to `igraph_has_multiple_edges`?

   **LATER**

- Could we rename `igraph_is_loop` to `igraph_is_loop_edge`?

   *SzH:* I am not in favour of either of the two renamings, `multiple_edges` or `loop_edges`. I prefer to achieve clarity through consistency rather than verbosity, and I think there is value in short names. "Loop" and "multiple" are already used consistently in the API. If the motivation for this request is to avoid confusion with cycles, just don't ever use the word "loop" to mean cycle anywhere in the docs, variable names or API. 

   **LATER**

- Could we rename `igraph_is_mutual` to `igraph_is_mutual_edge`?

   **LATER**

- Could we introduce `igraph_all_mutual_edges` to check whether all edges are mutual?

   **LATER**

- [X] We should remove the `eids` option in `igraph_get_adjacency`. (**TN**: It's gone now).

- Do we really need `igraph_sort_vertex_ids_by_degree`? It seems a hugely specific function, is used only once, and can trivially be replaced by a few elementary functions. For some reason I don't see the documentation, although it does seem to be documented.

   **Make internal for 0.10,** used only in Reingold-Tilford tree layout.

- Is the name `subcomponent` commonly known to designate the component of a specific vertex? If not, perhaps we could use something like `vertex_component` instead?

    *SzH*: +1

    **LATER**

- At the moment `igraph_laplacian` supports creating both a full and a sparse matrix in a single argument, which contrasts with `igraph_get_adjacency`. In addition, the naming is inconsistent, should it not be called `igraph_get_laplacian`? On the other hand, it is called only `igraph_get_adjacency` because `igraph_adjacency` already refers to the constructor of a `igraph_t` based on an adjacency matrix. Nonetheless, it might be good to review this. These are the existing functions that start with `igraph_get`, we could review:
    * `igraph_get_edgelist`
    * `igraph_get_sparsemat`
    * `igraph_get_eid`
    * `igraph_get_eids_multi`
    * `igraph_get_eids`
    * `igraph_get_isomorphisms_vf2`
    * `igraph_get_subisomorphisms_vf2`
    * `igraph_get_incidence`
    * `igraph_get_adjacency`
    * `igraph_get_adjacency_sparse`
    * `igraph_get_stochastic`
    * `igraph_get_stochastic_sparsemat`
    * `igraph_get_all_shortest_paths`
    * `igraph_get_shortest_paths_bellman_ford`
    * `igraph_get_shortest_paths_dijkstra`
    * `igraph_get_shortest_paths`
    * `igraph_get_shortest_path_bellman_ford`
    * `igraph_get_shortest_path_dijkstra`
    * `igraph_get_all_shortest_paths_dijkstra`
    * `igraph_get_shortest_path`
    * `igraph_get_all_simple_paths`

    For some reason this only involves shortest paths, isomorphisms and getting alternative representations of a graph. Could we perhaps restrict this to representing other graphs, for which this makes sense, since without the `get` it would refer to constructing a graph based on such representations. We could then make the others simply `igraph_isomorphisms`, `igraph_all_shortest_paths`, etc.

    *SzH:* I opened https://github.com/igraph/igraph/issues/1936 before I saw this point in the wiki.

    *VT:* `get` should be used when creating an alternative representation of the graph, without `get` reconstructs the graph (e.g. `get_adjacency` and `adjacency`).

    **Laplacian done, other matrix functions in progress for 0.10**

    **Shortest paths renamed to `distances` already**

    **`shortest_path()` stays deprecated in 0.10, repurpose only in 0.11**

- Could we use `igraph_get_adjlist` instead of `igraph_adjlist_init` to get the `adjlist` for a graph? That way, `adjlist_init` could represent creating an empty adjacency list for a specific number of nodes, which is now done by `igraph_adjlist_init_empty`. We would then also have `igraph_get_adjlist_complement` instead of `igraph_adjlist_init_complementer`. For consistency, we could then also have `igraph_get_inclist`. A similar `igraph_inclist_init` does not make any sense, since an empty `inclist` does not make any sense.

    **See above, not in 0.10**

- In line with the previous suggestion, could we rename `igraph_isoclass` to `igraph_get_isoclass` and `igraph_isoclass_create` to `igraph_isoclass`? That is at least consistent with the previously suggested principle that with `get` it gets another representation, while without `get` it is interpreted as a constructor.

    **See above, not in 0.10**

- Could we change `igraph_strvector` to simply be based on the general `igraph_vector` pmt to simplify things? Or at least change the name to be consistent with it (i.e. `igraph_vector_str` instead of `igraph_strvector`)?

    **`strvector` is already refactored in a different way, it's too different to base it on vector.pmt** Nothing else to do here.

- Should we replace `father` with the more neutral `parent` throughout?

    **Rename C function arguments in 0.10, but be careful about what to do in hihgh-level interfaces because there the arg name is part of the interface**

- Should we also add a `igraph_dfs_simple` similar to `igraph_bfs_simple`?

    **LATER**

- Rework LAD subisomorphism finder API:
  * Add a callback version (callback is invoked for each subisomorphism, and allows for terminating the search)
  * Remove time limit feature. This should be implemented with callbacks instead, which are more flexible.
  * Add simplified API which uses vertex and edge colours instead of the more general `domains` specification. Note that later versions of LAD only handle colours anyway.

  **LATER**
  
- `igraph_cliques_callback` takes the graph, then the size limits, then the callback. `igraph_maximal_cliques_callback` takes the graph, then the callback, then the size limits. We should pick one or the other but not mix them.

   **Fix in 0.10 because the API of these functions is already changed there**

- Low priority suggestion: ensure that all tree generators, such as `tree_game()`, use `igraph_tree_mode_t` instead of a simple `directed` argument.

    **LATER, but: pay attention to newly added functions**

- [x] `igraph_degseq_t` constants should be renamed to better represent standard terminology

- [x] `igraph_rng_min()` is deprecated in 0.9.3 and should be removed in 0.10. RNG structs should be changed accordingly (i.e. no more `min` field).

- [x] Consider removing unimplemented functions, or at least making them non-public for the time being. This will give us the flexibility to change their API when we actually implement them. Examples:
    * [ ] `igraph_eigen_laplacian()`
    * [ ] `igraph_maximum_matching()`
    
- I would like to slowly transition away from `vector_init_seq()` (a constructor) towards a non-constructor version `vector_seq()`. First step is to add this function. -- Sz.

    **LATER**

### Non API changes:

- We have three `igraph_sample_` functions in `igraph_games.h`. Should they not belong to `igraph_random`? This does not affect the API directly, but it begs a bit the question how such sample functions relate to the actual RNG.

- Some `enum`s are not defined in `igraph_constants.h` but in their own headers (e.g. `igraph_edge_type_sw_t`). Do we want to unify that and move all `enum`s to `igraph_constants.h`?
