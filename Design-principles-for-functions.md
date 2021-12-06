# Design principles for _igraph_ functions

These principles are meant to serve as guidelines rather than rigid rules. In decreasing order of priority, they are:

### 1. Correctness and predictability

Whenever possible, functions should not deviate from the standard definitions used in graph theory and network science textbooks in surprising ways.  Users of the library should be able to rely on their knowledge of graphs, rather than their knowledge of _igraph_, to interpret and understand results.

In general, functions should check their input for validity directly in the C layer. Use warnings to alert users to situations they may not have expected.

**Examples:**

 - If a function does not work with multigraphs, it should check that the input is simple.
 - If a numerical method has not converged to sufficient accuracy, there should be a warning.

### 2. Generality

Try to generalize concepts for the broadest possible range of inputs. For example, insead of throwing an error for edge cases such as the null graph or singleton graph, consider if the concept at hand can be defined for these cases in a consistent way.

**Examples:**

 - The average shortest path length is meaningful for connected graphs. According to the Principle of Predictability, if the graph at hand is not connected, the `average_path_length()` should indicate this to the user. A simple way is to throw an error, but returning infinity for disconnected graphs also alerts the user while broadening the scope of the function.

### 3. Flexibility

Anticipate future use cases, and try to cover as many of them as possible. _igraph_ is a research tool: it should enable users to push the boundaries of our knowlegde and experiment with new concepts.

**Examples:**

 - According to the Principle of Generality, `average_path_length()` returns infinity for disconnected graphs. However, there are other reasonable generalizations, such as restricting averaging to vertex pairs between which there is a path. The function implements this alternative genralization, and also returns the number of non-reachable vertex pairs, allowing the user to define their own generalization.
 - Label propagation is well-studied only on undirected graphs. However, since the implementation easily generalizes to directed graphs, igraph allows for considering edge directions as well.
