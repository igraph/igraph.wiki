Many igraph functions have a long list of arguments. Due to the lack of optional and keyword arguments in C, these arguments have to be spelled out explicitly even though most of them usually have sane defaults. In order to ease the cognitive workload when working with these functions, we follow certain (fluid) guidelines to decide how the arguments of an igraph function should be ordered. The guidelines below are not meant as a full and unambiguous specification, but they are usually detailed enough to be used as a baseline for new pull requests.

- If the function operates on an igraph **graph**, the graph must be a first argument. Alternatively, if the function operates on a fixed number of graphs (i.e. more than one), these must be the first arguments.

- If the graph is weighted, **weights** should be specified in an argument directly after the input graph as the two are usually not separable (the graph without the weights is not the same graph any more, and the weights do not make sense without the corresponding graph).

- **Output arguments** should come directly after the input graph. For instance, `igraph_distances()` lists the output argument for the distance matrix itself as the second argument, directly after the input graph (and the weights, if any).

- **Mandatory input arguments** (i.e. arguments for which no reasonable default exists and we assume that the user should provide them at all times) should come after the primary output arguments. For instance, `igraph_get_shortest_path()` lists the source and target vertex directly after the primary output arguments (the vertices and the edges in the shortest path).

- **Input arguments with reasonable defaults** should come after the mandatory input arguments. For instance, `igraph_get_shortest_path()` contains `mode` at the last position because in most cases `IGRAPH_OUT` is a sensible default value for this argument.

- Vertex-related arguments usually precede similar edge-related arguments; for instance, when a function provides a path in terms of vertex IDs and a path in terms of edge IDs, the path in terms of vertex IDs always comes first. Similarly, if a function uses weights for vertices and edges as well, vertex weights should come first and edge weights should come after.

- Within each argument group, arguments should be ordered in terms of relative importance (if this can be decided) such that arguments that require more attention from the user or are expected to be altered more frequently should come first. For instance, a clustering algorithm with a large number of tunable parameters should list those parameters first that are more influential to the end result.

Due to igraph's relatively long history, some of the functions (especially the ones that were implemented in the early years) do not fully conform to the guidelines outlined above, and we may also deviate from these rules on a case-by-case basis if needed, but we try to keep such deviations to a minimum.

In particular, some igraph functions distinguish between _primary_ output arguments (representing results for which the main purpose of the function is to calculate the result) and _secondary_ output arguments (providing additional, auxiliary output that is usually not needed but may be useful sometimes), and place the secondary output arguments at the very end of the argument list, even after the list of input arguments with reasonable defaults. Use your judgment to decide which one suits your function better.