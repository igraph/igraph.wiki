Functions should check their input for validity. Exceptions are allowed only when the computational time taken by the check is comparable to the main task of the function.

igraph's error handling [is discussed in the documentation](https://igraph.org/c/doc/igraph-Error.html).

Conditions that prevent the function from completing its task are handled with `IGRAPH_ERROR`. `IGRAPH_ERROR` returns from the function immediately.  Warnings are reported with `IGRAPH_WARNING`.

`IGRAPH_ERRORF` and `IGRAPH_WARNINGF` have a `printf`-like syntax and make it easy to report contextual information. Use them when appropriate.

Conditions which the program cannot recover from should be handled with `IGRAPH_FATAL`. This is a last resort measure, and is generally used only when integrating other libraries with their own fatal error functions into igraph.

The guidelines for error and warning messages are the following:

 - Use sentence case, i.e. capitalize the first letter of sentences.
 - Put a full stop (`.` character) at the end of the message.
 - Keep the message as concise as possible, but do not compromise on informativeness. Multiple sentences are allowed when necessary.
 - Be as specific as possible, provide useful context for the user who will read the message. For example, instead of saying "Invalid weight values.", say "Weights must be positive." Explain _why_ the value that was provided is invalid. Report contextual information with `IGRAPH_ERRORF` when appropriate.
 - Remember that these messages will be seen by users of igraph's high-level interfaces. Avoid referring to the specificities of the C library, such as parameter names used in the C interface that may not be named the same way (or may not exist) in a high-level interface. For example, instead of saying "k must be positive.", say "The spring constant must be positive." Similarly, avoid reporting vertex/edge indices, as some high-level interfaces use 1-based indexing, and reporting a 0-based index would be confusing.