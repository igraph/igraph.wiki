**Note: Temporal graphs are not currently on the roadmap as of April 2024! This page is kept for archival only.**

### Introduction

Note: as a first step, we handle growing graphs, i.e. no vertices and edges are ever deleted from the graph.

We use discrete time points, numbered continuously from zero up. `IGRAPH_BEGINNING` marks the beginning of time, and `IGRAPH_END` the end of time. All vertices and edges are added between `IGRAPH_BEGINNING` and `IGRAPH_END`.

Every graph has a `now` cursor, which points to a time point. All graph operations work on the graph, as it is at the time of `now`. There are operations to query and set the `now` cursor.

Vertices and edges are added _before_ a time step, i.e. a vertex added _in_ time step 5, is in fact added _before_ time step 5, and is present in the graph, if `now` is set to 5.

### Compatibility

By default igraph graphs are not temporal, in other words we assume that there is a single time step (`IGRAPH_BEGINNING`) when all vertices and edges were added to a graph.

### Creating temporal graphs

```c
int igraph_create_temporal(igraph_t *graph,
                              const igraph_vector_t *edges,
                              igraph_integer_t n, igraph_bool_t directed,
                              const igraph_vector_time_t *e_active,
                              const igraph_vector_time_t *e_inactive,
                              const igraph_vector_time_t *v_active,
                              const igraph_vector_time_t *v_inactive);
```

Temporal graphs can also be _created_ by adding vertices/edges with time information to a (non-temporal) graph. The non-temporal vertices and edges are assumed to be present from the beginning to the end.

```c
int igraph_add_vertices_at(igraph_data_type_temp_t *graph,
                igraph_integer_t nv, const igraph_vector_time_t *v_active,
                const igraph_vector_time_t *v_inactive, void *attr);
```

```c
int igraph_add_edges_at(igraph_data_type_temp_t *graph,
                const igraph_vector_t *edges,
                const igraph_vector_time_t *e_active,
                const igraph_vector_time_t *e_inactive, void *attr);
```

### Query temporal information

```c
igraph_time_t igraph_now(const igraph_t *graph);
```

Simply queries the `now` cursor of a graph. (For non-temporal graphs it returns `IGRAPH_END`.)

```c
int igraph_time_last(const igraph_t *graph, igraph_time_t *vertex, 
                     igraph_time_t *edge,
                     igraph_time_t *vertex_or_edge);
```

Returns the time step in (=before) which the last vertex, edge, or either of them, were added or deleted. In other words it gives the time step of the last vertex or edge (or either) event.

```c
int igraph_vertices_range(const igraph_t *graph, igraph_vs_t vs,
                igraph_vector_time_t *active, igraph_vector_time_t *inactive);
int igraph_edges_range(const igraph_t *graph, igraph_vs_t es,
                igraph_vector_time_t *active, igraph_vector_time_t *inactive);
```

Queries the birth and death times of vertices and edges. `active` and `inactive` may by null pointers, in which case they are ignored.



### Iterating over time

```c
int igraph_time_goto(igraph_t *graph, igraph_time_t at);
int igraph_time_next(igraph_t *graph);
int igraph_time_prev(igraph_t *graph);
int igraph_time_reset(igraph_t *graph);
```

Set the `now` pointer. `igraph_time_reset` goes back to `IGRAPH_BEGINNING`.

### Slicing in place

This essentially means setting the `now` cursor, and can be used to avoid copying the graph.

### Slicing

```c
int igraph_time_slice(const igraph_t *graph, igraph_t *result,
                      igraph_time_t from, igraph_time_t to);
```

Create a new graph that only includes the vertices and edges that were present at `to`, but exclude the vertices and edges that were present in the time step before `from`. I.e. if `from` is `IGRAPH_BEGINNING`, then exactly the graph at `to` will be returned.

### The minimal interface

All of this API will be implemented on top a minimal API, that has direct access to the `igraph_t`. This includes the following functions: TODO.
