Looking to contribute to igraph? Here are the basics that you need to know.

 - The first step is to learn [how to compile igraph and run the units tests](https://igraph.org/c/html/latest/igraph-Installation.html). Next, learn to [write and compile a basic program that uses the library](https://igraph.org/c/html/latest/igraph-Tutorial.html).
 - You will find many useful resources [in the wiki](https://github.com/igraph/igraph/wiki), including a tutorial on contributing your first function, as well as guidance on writing unit tests and documentation.
 - Please submit a pull request as soon as you have a basic setup: for example, a skeleton of a new function and a unit test. Be sure to have the box "Allow edits by maintainers" checked. [Here is an example](https://github.com/igraph/igraph/pull/1859/commits/fe2d383144c72860a4c97bbd899ff8ccf804eebd) from the first commit in a previous, successful contribution. [Mark your pull request as "draft"](https://github.blog/2019-02-14-introducing-draft-pull-requests/), and continue to push your changes regularly. If you do the work this way, in public view, we can provide early feedback.
 - Keep the template text for the PR, answer all questions within the template, and tick the box to indicate that you agree to assigning the copyright to the igraph team. We cannot accept pull requests without this.
 - When you are ready, mark the pull request as "ready for review". This should be done only after: (1) there are no conflicts with the `develop` branch (2) all continuous integration tests pass. Then someone will review your work and provide feedback.


**Note:** As of 2025 March, please discuss with us whether your PR should be targeted on the `master` branch or `develop` branch before beginning!