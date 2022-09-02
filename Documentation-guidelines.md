### Example

```c
/**
 * \function igraph_similarity_dice
 * \brief Dice similarity coefficient.
 *
 * The Dice similarity coefficient of two vertices is twice the number of their
 * common neighbors divided by the sum of their degrees. This function
 * calculates the pairwise Dice similarities for some (or all) of the vertices.
 *
 * \param graph The graph object to analyze.
 * \param res Pointer to a matrix, the result of the calculation will
 *        be stored here. The number of its rows and columns is the same
 *        as the number of vertex IDs in \p vids.
 * \param vids The vertex IDs of the vertices for which the
 *        calculation will be done.
 * \param mode The type of neighbors to be used for the calculation in
 *        directed graphs. Possible values:
 *        \clist
 *        \cli IGRAPH_OUT
 *          the outgoing edges will be considered for each node.
 *        \cli IGRAPH_IN
 *          the incoming edges will be considered for each node.
 *        \cli IGRAPH_ALL
 *          directed graphs will be treated as undirected.
 *        \endclist
 * \param loops Whether to include the vertices themselves as their own
 *        neighbors.
 * \return Error code:
 *        \clist
 *        \cli IGRAPH_ENOMEM
 *           not enough memory for temporary data.
 *        \cli IGRAPH_EINVVID
 *           invalid vertex IDs.
 *        \cli IGRAPH_EINVMODE
 *           invalid mode argument.
 *        \endclist
 *
 * Time complexity: O(V^2 d),
 * where V is the number of vertices in the vertex iterator given, and d is the
 * (maximum) degree of the vertices in the graph.
 *
 * \sa \ref igraph_similarity_jaccard(), a measure very similar to the Dice
 *   coefficient.
 *
 * \example examples/simple/igraph_similarity.c
 */

igraph_error_t igraph_similarity_dice(const igraph_t *graph, igraph_matrix_t *res,
                                      const igraph_vs_t vids,
                                      igraph_neimode_t mode, igraph_bool_t loops)
```
----

### General style guidelines 

**Functions and other symbols** are documented:

 - Right before they are defined (`.c` files) or declared (`.h` files, less common)
 - In *documentation comments* starting with the special string `/**` and ending with `*/`
 - With one empty line after the documentation

Within the documentation block:

 - Use American English
 - Use tags starting with a backslash (`\`) such as `\function`, `\brief`, `\param` and `\return`

The function prototype will be copied into the documentation verbatim. Limit it to a width of 92 characters or less to avoid horizontally scrolling code blocks in the documentation. Wrap lines if necessary.

----

### Symbol type

```
 * \function igraph_similarity_dice
```

The documentation comment must start with markup indicating the type of object it refers to. It can be `\function`, `\struct`, `\typedef` or `\define`. Including one of these is **mandatory**.

A special object type is `\section`, used to describe an entire functionality area. `\section` stands alone, and is not associated with the following piece of code.

----

### Brief description

```
 * \brief Dice similarity coefficient.
```

`\brief` is a short description of the function. It is **mandatory**.

Keep it as short as possible. This text will appear in the table of contents, as well as in the function index. It should make it clear what the function does, especially when this is unclear from the name.

Use sentence case and end in a period.

Use one of the following styles:

 - State what the function *does* in 3rd person. For example, `igraph_add_edge` — "Adds an edge to the graph.", *not* "Add an edge to the graph."
 - State what the result *is*. For example, `igraph_vector_sum` — "Sum of the vector elements." This style is recommended for functions which return their result directly as a return value (not through an output parameter).
 - Question style, e.g. `igraph_is_bipartite` — "Is the graph bipartite?"

----

### Main description

```
 * The Dice similarity coefficient of two vertices is twice the number of their
 * common neighbors divided by the sum of their degrees. This function
 * calculates the pairwise Dice similarities for some (or all) of the vertices.
```

The brief description is followed by a detailed explanation of what the function does. This section is **optional**.

Aim for clear and concise writing. Write for a non-expert audience. For many users, `igraph` will be their first introduction to several graph theory or network science concepts.

It is recommended to include the following:

 - A short explanation (possibly a single sentence) of the graph theoretical concept that the function deals with, e.g. "Cliques are fully connected subgraphs." This is especially important if the term does not have a consistent usage in the literature.

 - Describe what the function does in detail. Explain any special or non-obvious features of this specific implementation.

 - Mention if the function works with directed or undirected graphs (e.g. if edge directions are ignored, that should be explicitly stated), and whether it supports multigraphs or graphs with self-loops.

 - Mention what algorithm is used. When appropriate, reference the literature. Always use permalinks, i.e. use DOIs for peer-reviewed papers or standard format arXiv links.

 - Include any information that is relevant for the implementors of higher-level interfaces. For example, mention what parameter values are suitable as reasonable defaults. Think about how a high-level interface may choose to expose this functionality, and what information the maintainer of that interface may require to make good decisions.  Keep in mind that the maintainer of a high-level interface may not be deeply familiar with the graph theory concepts that this function deals with.

Some useful markup constructs are

 - `\p` styles the following word as a function parameter.
 - `\c` styles the following word as code. It will be rendered in a monospace font. Use `<code>...</code>` for longer sections of inline code.
 - `\em` emphasizes a single word. It will be rendered in italics.
 - `\ref` can be used to refer to a documented function name (or other symbol). It will be rendered as a hyperlink.

There are several other markup constructs, some of which are shown in the example above.

----

### Parameter list

```
 * \param graph The graph object to analyze.
 * \param res Pointer to a matrix, the result of the calculation will
 *        be stored here. The number of its rows and columns is the same
 *        as the number of vertex IDs in \p vids.
 * \param vids The vertex IDs of the vertices for which the
 *        calculation will be done.
 * \param mode The type of neighbors to be used for the calculation in
 *        directed graphs. Possible values:
 *        \clist
 *        \cli IGRAPH_OUT
 *          the outgoing edges will be considered for each node.
 *        \cli IGRAPH_IN
 *          the incoming edges will be considered for each node.
 *        \cli IGRAPH_ALL
 *          directed graphs will be treated as undirected.
 *        \endclist
 * \param loops Whether to include the vertices themselves as their own
 *        neighbors.
```

Each parameter of the function is described in order. This section is **mandatory**.

Use sentence case and end the description of each parameter with a period.

----

### Return value

```
 * \return Error code:
 *        \clist
 *        \cli IGRAPH_ENOMEM
 *           not enough memory for temporary data.
 *        \cli IGRAPH_EINVVID
 *           invalid vertex IDs.
 *        \cli IGRAPH_EINVMODE
 *           invalid mode argument.
 *        \endclist
```

`\return` describes the meaning a function's return value. For functions, it is **mandatory**. 

When the return value is an error code, listing the possible codes and describing them is optional. Usually, this is done only when the function generates certain error codes in specific situations that merit discussion, or would aid the user in determining the reason for an error.

----

### Time complexity

```
 * Time complexity: O(V^2 d),
 * where V is the number of vertices in the vertex iterator given, and d is the
 * (maximum) degree of the vertices in the graph.
```

Mentioning the *time complexity* of the algorithm is **optional** but recommended. Use `V` to refer to the number of vertices and `E` to refer to the number of edges. E.g., linear runtime in the number of vertices is indicated as `O(V)`.

----

### See also

```
 * \sa \ref igraph_similarity_jaccard(), a measure very similar to the Dice
 *   coefficient.
```

`\sa` starts the "See also" section. It is **optional**. Use `\ref` to refer to other functions here.

----

### Example

```
 * \example examples/simple/igraph_similarity.c
```

A short example program can be included here. It is **optional**. Routine machine tests should *not* be referenced here, only examples dedicated to humans.
