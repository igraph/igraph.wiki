We regularly receive feature requests and know many graph scientists that would like to contribute a new algorithm or function to igraph. Thanks for contributing, don't be shy with those PRs!

**This page will guide you through a typical journey of adding a function to igraph.**

## Step 1: Reach out
<img src="https://raw.githubusercontent.com/igraph/igraph.org/master/img/igraph_logo_black.svg" width="60">

We are friendly and responsive, so why don't you reach out on our [forum](https://igraph.discourse.group/) and propose your idea!

We don't want to police new contributors: the purpose of this page is to help you focus your precious brain power on the algorithm instead of the intricacies of the library.

## Step 2: Open a draft pull request
Once your idea has been discussed a little and it is clear that the function is missing, it's time to open a **draft pull request**. Here's how that goes:

 1. Create a GitHub account if you don't have one.
 2. Fork the igraph/igraph repo and clone the fork onto your computer.
 3. Pull in the `main` branch from our upstream repository:

    ```bash
    git remote add upstream https://github.com/igraph/igraph.git
    git fetch upstream
    ```

 4. Create a new branch for your work. We typically use the `fix/` prefix for bugfixes and the `feat/` prefix for new features, so you could start with something like:

    ```bash
    git checkout -b feat/simple_algo upstream/main
    ```

 5. Push your branch to your online fork and open the draft pull request:

    ```bash
    git push --set-upstream origin feat/simple_algo
    ```

    and then refresh the webpage of your repo and at the top you'll find a green button: **Start pull request**. Click on it and make sure you open:
    - a *draft* PR
    - against the `main` branch

At that point, we know you've started working on it. Because it's a draft, we also know you're not done with it yet.

## Step 3: Start coding!

### Public function signature

Each one of us codes in a different style, but typically you would start by deciding the **name** (which must start with `igraph_`) and *arguments* of your function, i.e. the function *signature*.

The `include` folder contains header `.h` files with all public function declarations. Each file describes a specific topic within the vast realm of graphs. If you find a header file that is related to your function, open it and add the declaration in a place that looks reasonable, e.g.:

```C
IGRAPH_EXPORT igraph_error_t igraph_simple_algo(const igraph_t *graph, igraph_vector_int_t *res);
```

For the sake of example, let us assume that we added it in `igraph_structural.h`.

Notice:

 - `IGRAPH_EXPORT` comes before anything else.
 - Many functions return an `igraph_error_t` error code. In fact, if your function can fail in any way, it _must_ return an `igraph_error_t` with an igraph error code, and you need to use output arguments for the "real" result of the function.
 - Input arguments that do not change, and are passed by reference (i.e. a pointer), must be marked `const`.
 - The result of the function is passed as a pointer. The order of arguments is typically: the graph itself, then the output argument(s), then any mandatory arguments for which there are no reasonable defaults,  then the remaining input arguments for which reasonable defaults may exist in higher-level interfaces. See [[Guidelines for function argument ordering]] for detailed guidance.

It is common to push a commit (or several) during this process to discuss the function signature. Feel free to ping us on the forum when you are done or if you are unsure what signature is best!

### Implementation skeleton

Implementation `.c` files are in subdirectories of the `src` directory. Each subdirectory refers to a different topic.

If your function fits into an existing `.c` file, add it at the bottom. If your function is a whole new kind of fish, just create a new `.c` file in the appropriate subdirectory.

#### New C file

If you are starting a new `.c` file, at the top of the file you must include igraph's license message:

```c
/*
   IGraph library.
   Copyright (C) 2022  The igraph development team <igraph@igraph.org>

   This program is free software; you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation; either version 2 of the License, or
   (at your option) any later version.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <https://www.gnu.org/licenses/>.
*/
```

Then include the header where you placed your function's declaration,

```C
#include "igraph_structural.h"
```

as well as the headers from which you expect to use functions, e.g.:

```C
#include "igraph_error.h"
#include "igraph_interface.h"
#include "igraph_vector.h"
```

Note: **at this stage no exact list is expected**, just wing it.

Your function signature is known at this stage, so you can start a skeleton implementation:

```C
igraph_error_t igraph_simple_algo(const igraph_t *graph, igraph_vector_int_t *res) {
    /* This is a simple algorithm that computes the number of vertices and edges in the graph. */

    /* If everything went well, return no error. */
    return IGRAPH_SUCCESS;
}
```

If you created a new `.c` file, it must be added to the build system. Simply add it to the file `src/CMakeLists.txt` in the "Declare the files needed to compile the igraph library" section.

It is a good idea at this point to commit into the PR to signal you are ready for the actual implementation.

## Step 4: Flesh out the implementation

If your function is simple enough, you can just code the algorithm down, e.g.:

```c
igraph_error_t igraph_simple_algo(const igraph_t *graph, igraph_vector_int_t *res) {
    /* This is a simple algorithm that computes the number of vertices and edges in the graph. */
    const igraph_int_t vcount = igraph_vcount(graph);
    const igraph_int_t ecount = igraph_ecount(graph);

    IGRAPH_CHECK(igraph_vector_int_resize(res, 2));

    VECTOR(*res)[0] = vcount;
    VECTOR(*res)[1] = ecount;

    /* If everything went well, return no error. */
    return IGRAPH_SUCCESS;
}
```

The code need not be perfect at this stage, but please check out our [[Tips on writing igraph code]].

### Auxiliary functions

If your code is not very simple, you might want to separate chunks of code into auxiliary functions. In igraph, an auxiliary function that is too specific to become a public—or API—function will not appear in the header files, but only in the `.c` file of the function it supports.

Auxiliary non-public functions that may be used in multiple compilation units have names starting with `igraph_i_` where the `_i_` stands for *internal*, i.e. not for public use. Auxiliary functions used only within a single source file may have arbitrary names, but must be declared `static` to ensure they are not visible to other compilation units. For instance we could outsource the edge calculation to a—rather silly, admittedly—aux function:

```c
static igraph_error_t simple_algo_count_edges(const igraph_t *graph, igraph_int_t *n) {
    *n = igraph_ecount(graph);
    return IGRAPH_SUCCESS;
}

igraph_error_t igraph_simple_algo(const igraph_t *graph, igraph_vector_int_t *res) {
    /* This is a simple algorithm that computes the number of vertices and edges in the graph,
       and stores them in an already initialized vector. */
    const igraph_int_t vcount = igraph_vcount(graph);
    igraph_int_t ecount;

    IGRAPH_CHECK(simple_algo_count_edges(graph, &ecount));

    IGRAPH_CHECK(igraph_vector_int_resize(res, 2));

    VECTOR(*res)[0] = vcount;
    VECTOR(*res)[1] = ecount;

    /* If everything went well, return no error. */
    return IGRAPH_SUCCESS;
}
```

If your auxiliary function can fail and it returns an igraph error code, you also need to wrap it in `IGRAPH_CHECK`, which takes care of inspecting the returned error code and bailing out early if needed.

Committing regularly during the fleshing out is common. It gives you savepoints and can elicit useful feedback from the igraph team. Don't worry too much about bad code for now: the PR is in *draft* state, so we won't criticize for silliness or inaccuracies!

## Step 5. Documentation

Public functions are documented before the function definition in the `.c` file using a special syntax which is described in our [[Documentation guidelines]]. For instance:

```c
/**
 * \function igraph_simple_algo
 * \brief Number of vertices and edges.
 *
 * This function finds the number of vertices and edges in the graph.
 *
 * \param graph The input graph.
 * \param res Pointer to an initialized vector where the results will be stored.
 *    It will be resized to length 2. Element 0 contains the number of vertices;
 *    element 1 contains the number of edges.
 * \return Error code.
 *
 * Time complexity: O(1), the information is stored in the graph
 * object already.
 */

igraph_error_t igraph_simple_algo(const igraph_t *graph, igraph_vector_int_t *res) {
```

Auxiliary functions don't need this level of polished docs, however a block comment before their definition, outlining what the function does, is useful and recommended.

To build the documentation, each function must be included in one of the `.xxml` files found in the `doc` subdirectory.

Commit to the draft PR once documentation is in place.

## Step 6. Tests

Good tests are essential! In igraph:
 - Tests sit in the `tests/unit` directory.
 - Tests are registered within `tests/CMakeLists.txt`.

First, let's add a file called `igraph_simple_algo.c` into `tests/unit`:

```c
/*
   IGraph library.
   Copyright (C) 2021  The igraph development team <igraph@igraph.org>

   This program is free software; you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation; either version 2 of the License, or
   (at your option) any later version.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   You should have received a copy of the GNU General Public License
   along with this program.  If not, see <https://www.gnu.org/licenses/>.
*/

#include <igraph.h>

#include "test_utilities.h"

int main() {
    igraph_t graph;
    igraph_vector_int_t result;

    /* Set default seed to get reproducible results. */
    igraph_rng_seed(igraph_rng_default(), 42);

    /* Simple undirected graph. */
    igraph_small(&graph, 10, IGRAPH_UNDIRECTED,
                 0,1, 0,2,
                 -1);

    /* Initialize the vector into which the function will write its results. */
    igraph_vector_int_init(&result, 0);

    /* Run the algorithm. */
    igraph_simple_algo(&graph, &result);

    /* Output the result. */
    printf("No. of vertices: %" IGRAPH_PRId ", no. of edges: %" IGRAPH_PRId ".\n", VECTOR(result)[0], VECTOR(result)[1]);

    /* Verify simple expectations directly using IGRAPH_ASSERT. */
    IGRAPH_ASSERT(! igraph_is_directed(&graph));

    /* Destroy data structures when we are done with them. */
    igraph_vector_int_destroy(&result);
    igraph_destroy(&graph);

    VERIFY_FINALLY_STACK();

    return 0;
}
```

In case you wonder what `IGRAPH_PRId` means in the middle of the `printf` statement: `igraph_int_t` can be a 32-bit or a 64-bit integer depending on how igraph is compiled, and `IGRAPH_PRId` makes sure that you get the correct format string within `printf`. You _always_ need to use `IGRAPH_PRId` when printing variables of type `igraph_int_t`.

Then, we create a file `igraph_simple_algo.out` in the same folder that contains the expected result:

```
No. of vertices: 10, no. of edges: 2.
```

(Pay attention to the newline.)

Finally, we look through the categories in `tests/CMakeLists.txt` and identify one that seems related, and add the name of the test there. If none are related, we create a new block:

```cmake
# simple properties

add_legacy_tests(
  FOLDER tests/unit NAMES
  igraph_simple_algo
)
```

Commit once the tests are in place.

For more information, see [[How to write unit tests?]]

## Step 7. Polish

The implementation above is generally finished. Now is the time to go through our [[Checklist for new (and old) functions]] and verify that your function is memory safe and in line with the general coding style of igraph.

Among other things, we need to add the function name to `interfaces/functions.yaml` to ensure the function will be usable by igraph's interface generator, and visible in the R language interface.

Almost all new functions stay experimental for a period. If you contributed an entirely new function, add `\experimental` to its documentation, separated from `\brief` by an empty line, and add `IGRAPH_EXPERIMENTAL` to the function declaration within public headers. See `VERSIONING.md` for information on experimentation functions.

## Step 8. Congratulations!

This concludes this simple journey about adding a function to igraph.

For details or if you have suggestions on how to improve this guide, contact us on the [igraph forum](https://igraph.discourse.group/)!