**Note: Temporal graphs are not currently on the roadmap as of April 2024! This page is kept for archival only.**

### Introduction

Essentially we need a data structure in which we can assign time labels to vertices and edges. In the most general framework, one can assign a list containing "birth" and "death" time points, to each vertex and edge. This might seem overkill, but it is needed as soon as we have data in which vertices can disappear and reappear.

Ideally the data structure should be compatible with the one we have in igraph currently. Changing it is not impossible, but it is a considerable amount of work. Extending is probably OK, and it is inevitable, anyway.

### Current (static) representation

The current data structure of igraph is a doubly-indexed unordered edge list, in a flat representation. Let's assume that the graph has `n` vertices and `m` edges. The edges of the graph are themselves stored in two vectors, called `from` and `to`. Edge 0 is `from[0] -> to[0]`, edge 1 is `from[1] -> to[1]`, etc. (Undirected graphs are the same, there is a separate binary flag to decide directedness.)

The first index is stored in the vectors `oi` and `os`. `oi` is essentially an ordering of the edges, so that `oi[0]` is the first edge, `oi[1]` is the second edge, etc. The ordering is first according to the source vertex of the edge, then according to the target vertex of the edge. `oi` contains `n+1` elements and `oi[x]` gives the first edge of vertex `x`. `oi[n+1]` points after the last edge of the last vertex.

The second set of index vectors are in `ii` and `is` and they are the same as `oi` and `os`, but they sort and index the edges according to the target vertex.

For undirected graphs, undirected edges are stored only once, and the smaller vertex id of the edge becomes the source vertex.

So in total igraph uses `4*m+2*n+4` numbers to store a graph (without attributes of course). The vectors `from`, `to`, `oi` and `ii` are each of length `m`, vectors `os` and `is` are of length `n+1`, and two additional numbers are used to store the number of vertices and the directedness. (Another handful bytes are used to store the vector data types themselves, 2*4 bytes per vector, for the six vectors.)

This representation is somewhat generous with space, because the original edge list in unordered. If that was ordered, then we would not need the `oi` order vector, and would retain the same asymptotic time complexities for all operations.

The other way of wasting space is that igraph uses double precision floating point numbers (8 bytes each) to store all the edge information. This is because of historic reasons, some systems only had two byte portable integers back then. We could simply use four byte integers everywhere, halving the memory footprint of a graph.

### Proposed dynamic representation

The proposed representation would use that the original edge list in the graph is not sorted, and would sort it according to the birth times of the edges. It would also assume that the vertices are sorted according to their birth times. 

With more details, we need 4 new vectors (integers this time!): `vb`, `eb`, `vd`, `ed`. The first two are of length `T+1`, where `T` is the number of time steps, the last two of length `n` and `m` respectively:
- We assume that vertices are ordered according to their birth time, and `vb[t]` contains the smallest vertex id born at time step `t`. For simplicity the last element, `vb[T]` is a guard element that always contains `n`, the first unused vertex id.
- We also assume that edges are ordered according to their birth dates, and `eb[t]` contains the smallest edge id born at time step `t`. There is a guard element at the end of the vector.
- Vectors `vd` and `ed` contain the death times of the vertices and edges. In a strictly growing network, where vertices and edges never die, these are not used at all.

An additional change is that `oi` and `ii` as well are ordered according to the birth times first (and then according to source and target vertices). This makes it easy to find incident edges of a vertex, within a given time period. Since all edges and vertices are supposed to live forever (i.e. born in time step 0 and die in time step Inf), this is a natural generalization on the current data type.

This representation has several nice properties:

1. Being an extension of the static representation, all existing igraph functions work properly on dynamic graphs, by simply ignoring the time information and using all vertices/edges ever present. 
1. If the network is strictly growing, then we only need vectors `vb` and `eb`.
1. If the number of time steps is small compared to the number of vertices and edges, then `vb` and `eb` are small, so not much extra space is needed for them. (This is especially efficient if the network is strictly growing.)
1. In a strictly growing network, we can consider the prefixes of the edge list and `os` and `is` indices as a snapshot of the network at a given time point. This way we can create a snapshot in-place, without actually copying the graph.

If the network is completely dynamic, then the situation is a bit more messy, because we need to consider `vd` and `ed`, and these take up more space, and also the prefix of the edge list is not a valid snapshot any more. But if we want to keep the original static data structure intact, then there is nothing we can do about this, unfortunately.

### User interface from C

In C, graphs are mutable, so they could contain a `now` field that refers to the current time point. We can have the usual slicing functions, that create new (usually smaller) graphs, of course. We can also have "in-place" slicing by setting the `now` field.

If we have in-place slicing at the C level, then it is very easy to write R/Python interfaces, because they can just use that.

It is not too hard to rewrite the minimal interface, so that they observe the `now` attribute.

### User interface from R

#### Limitations

The current igraph R package uses an immutable semantic, which is standard in R. Actually, before the introduction of reference classes recently, it was hard to use a mutatable semantic, anyway. This is not very handy for large objects, because even if one only changes a byte in a large object, the whole object will be copied in the memory. This means that slicing the graph will necessarily create a copy of it. If we (or Tamás, rather) ever implement time-dependent graphs in Python, then slicing will be more efficient in Python.

#### Specifying time points

Internally time points are simply integers from `0` to `T-1`. In R, however, we can use dates or symbolic names, whatever we want. For this we add a graph attribute called `calendar`, which contains our symbolic time points in natural order, and the R functions make sure that this is translated to the internal ids (and back). This is similar to the handling of symbolic vertex names.

#### Creating graphs

The user simply supplies the birth and (if any) death times of all vertices and edges, in symbolic or internal notation. This could be in a data frame, or some other way. To be worked out fully.

#### Slicing

A time-dependent graph has a 'currrent point of time' graph attribute, called `now`. This can be in internal integer ids, or symbolic ones coming from a calendar. All functions that support time slicing consider this attribute. This is somewhat problematic, because it requires the modification of many functions, but maybe it is doable. Essentially many (most? all?) igraph functions need to check if the graph is dynamic, and if it is and the `now` attribute is present, then slice the graph first. Unless it is a special function that deals with the whole time-dependent evolution, of course.

#### More about `now`

To change the 'current point of time', we can simply overwrite the `now` graph attribute, or we can create functions called `ff` (fast-forward) and/or `rew` (rewind), to go somewhere else in time. E.g.

```r
g <- graph.dynamic(mydata, now='1998', calendar=seq(1991, 2000))
degree(g)   # node degrees in 1998
g <- ff(g)  
degree(g)   # node degrees at the end of time
g <- rew(g, '1994')
degree(g)   # node degrees in 1994
g$now
# prints '1994'
g$now <- 1996
degree(g)   # node degrees in 1996
```

#### The `at` argument

We could also add an `at` argument to the functions, to slice the graph, before the computation. This could be at a later stage, though, because there are ~500 public igraph functions to modify, even if some of them are auto-generated, which makes things easier. 

Supporting `now` is easier, because we can handle that at the time of the conversion of the graph, which happens the same way, in a single function, for all igraph R functions.

One possible way for `at` to work is to make it a function and compute "on the language", e.g.

```r
at("1996", degree(g))
```

Then we do not have to modify all functions. `at()` would take a time point, and an expression, then check the expression, and before evaluating it, replace all (dynamic) igraph objects with the sliced version. We could have additional arguments to handle the more difficult cases when there are multiple igraph objects in the expression, but we don't want to slice all of them, etc. This actually looks quite good.

#### Using the tilde to slice

Another possibility to time slice using the tilde operator. This is much easier to implement, but it is probably less efficient, because we probably need to create a copy of the graph. E.g.

```
degree(g ~ -1996)      # degree at 1996
degree(g ~ 1996)       # only edges (and vertices?) created in 1996
degree(g ~ 1996-2000)  # edges between 1996 and 2000
degree(g ~ 1996-Inf)   # edges after 1996
degree(g ~ +1996)      # edges after 1996, not too readable
```

This is theoretically good, unfortunately it messes up regular R formulae, e.g. in `lm`, not sure why.

### Implementation in R

#### Implementation of `at()`

There are essentially two cases here. In the first case, we cannot do the computation in place, so we need to slice to create a new graph. This is easy and straightforward.

The second case, we want to do the computation in place, this is more tricky, because R objects are immutable in general, except environments. The in-place slicing can be done when converting the R object to `igraph_t`, this is fine, but we need to supply the time point(s) to slice at. This could be done before the `.Call()` call, with another function, and static variables. This is of course not thread-safe, but R itself is not thread-safe, so this is not an issue.

If we assume that all graphs are sliced at the same time point within an `at()` call, then we don't need to handle the problem of encoding which graph is sliced at which time points.

#### Other possible problems and challenges

- The functions that manipulate the graphs before passing them to the C level are problematic, because these will be changed to handle slicing. E.g. the set operations that work on vertex names are like this, the rest must be identified.
- It is a question how deeply we should go into the supplied expression. E.g. `at("1996", degree(g))` is clear, but what if the graph has an attribute that is a graph itself. Do we care about that? It is hard to set the limit for the depth. It is clear the we need to go deep because some functions take a list of graphs, so we need to look into the list for sure. It helps that lists are essentially the single container type in R (FIXME: for sure?), so we only need to look into objects for which `is.list()` is `TRUE`. We could also check if the object has class `igraph`, to leave attributes that are graphs alone.
