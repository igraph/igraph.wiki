These are a set of benchmark tasks to gauge not the performance, but the usability of network analysis libraries.

Please edit this wiki page, and insert solutions to these little exercises using various graph libraries in various programming languages (including all three high-level interfaces of igraph). We will use this comparison to improve igraph's high-level APIs and make sure that they stand out in usability.

----

## Community visualization

 1. Identify communities in the Zachary karate club network.
 2. Visualize the communities.
 3. Add a legend to the plot, showing the index of each community (e.g. a numeric label for each community colour).


## Clique percolation

The clique percolation method can identify overlapping communities. It proceeds like this:

 - Find all `k`-cliques.
 - Two cliques that overlap in at least `k-1` vertices are considered connected.
 - A community is a connected component of cliques according to the above connectivity rule.

The task:

 1. Write a function that implements clique percolation for arbitrary `k`. 
 2. Compute the result for `k=3` for the karate club network. 
 3. Visualize it, making sure to handle overlapping communities correctly.


## Identifying multi-edges

 1. Create a random multigraph with `n` vertices and `m` edges. Both multi-edges and self-loops are allowed.
 2. Identify vertex pairs between which there is more than one edge.
 3. Create a list of edge-groups corresponding to the above. In igraph, edges should be identified based on their index, thus the output is a list of edge index lists.
 4. Simplify the multi-edges, but keep self-loops. The resulting graph should have edge weights which are equal to the edge multiplicity in the original graph.

Suggested parameters: `n=20`, `m=60`.


## Assortativity in connected graphs

 1. Generate `k` random graphs with `n` vertices and `m` edges each, and record their assortativities in a list.
 2. The same as above, but this time only generate connected graphs. Use rejection sampling.
 3. Compare the mean and standard deviation of the assortativity values in these two cases. Optionally, plot and compare histograms.

Suggested parameters: `k=10000, n=30, m=33`.


## Giant component

Create a plot illustrating the giant component phase transition in Erdős-Rényi graphs on `n` vertices. The horizontal axis must be the (edge count) / (vertex count) ratio and range from 0 to 2. The vertical axis must be the fraction of vertices contained within the giant component.

Suggested parameter: `n=10000`


## Targeted attack

Create an undirected preferential attachment graph on `n` vertices, adding `k` edges in each step. Keep removing the highest betweenness vertex until only `n/2` vertices remain. At each step, record the fraction of vertices in the largest component. Plot this value as a function of the number of steps taken.

Suggested parameters: `n=200`, `k=3`.


## Isomorphic duplicates

Generate 1000 random graphs with 5 vertices and 5 edges. Remove isomorphic duplicates from the result list.


## Voronoi partitions

 1. Create a _connected_ geometric random graph with `n=100` vertices, cutoff `0.13`. Use rejection sampling to ensure connectedness.
 2. Weight the edges by their geometric length.
 3. Select three vertices at random. These are our centrepoints.
 4. For each centrepoint, identify the group of vertices which are closer to it (in graph distance) than to the others. This gives a partitioning of the vertices. Plot the partitions. The plot should use the original coordinates of the geometric random graph.


## Visualize cliques

 1. Identify all 4-cliques in the Zachary karate club network. There are 11 in total.
 2. Create a figure with 11 subplots, each showing one clique highlighted in the graph in whatever way.
 3. Same as above, but this time the highlighting should be done by using a separate style for both the vertices and edges contained within the clique.


## Visualize vertex properties using size

Visualize the eigenvector centrality in the Zachary karate club network by making the area (not radius) of each vertex be proportional to its centrality.


## Visualize vertex and edge properties using colour

 1. Generate a random geometric graph with 100 vertices and cutoff 0.15.
 2. Set the edge weights to be proportional to the geometric distance of their endpoints.
 3. Visualize the graph using the actual vertex positions.
 4. Colour vertices and edges based on their betweenness value, using a gradient scale. Vertex and edge betweenness should be scaled to their respective colour scales separately.
 5. Same visualization as above, but now vertex and edge betweenness values should be scaled together (i.e. they should be comparable to each other). Add a colour bar as plot legend. Label the plot with the description "Edge and vertex betweenness".


## Connected components

Implement finding (weakly) connected components from scratch. Do not use the library's built-in connected component finder.
