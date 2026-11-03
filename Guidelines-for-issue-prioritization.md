# Guidelines on issue prioritization

igraph is a scientific library for network analysis and graph theory. It is written in C, but mainly used through its high-level interfaces (Python, R and Mathematica, etc.) This determines how we view the seriousness of various issues.

1. Silent wrong results are the worst sin a scientific library can commit. They may lead to the publication of invalid results in academic papers.
2. Crashes (such as a segmentation fault) should be fixed, especially since they can take down the session of a user when using igraph through a high-level interface. However, when a crash occurs, it is immediately clear to the user that something went wrong. This is not as serious as a silent wrong result.
3. Problems that may occur during plausible igraph usage are higher priority than those that can only be triggered by exceedingly unlikely or specially crafted input.

Deciding on fixes to certain issues involves compromises. In these cases we consider long-term maintainability, code complexity, and performance along with the seriousness of the issue.

Crashes triggered only by specially crafted input are taken more seriously when it comes to file format readers (`igraph_read_graph_...()` functions). These are extensively tested through [OSS-Fuzz](https://google.github.io/oss-fuzz/).

A particular class of bugs to pay special attention to is setting the graph property cache (`igraph_i_property_cache_set_bool()` and related functions) to incorrect values. A property cache holding incorrect information can cause unpredictable failures in other functions that are called at a later time. Therefore wrong-cache bugs are always considered high severity.