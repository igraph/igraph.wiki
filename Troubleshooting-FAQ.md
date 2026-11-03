# igraph C library troubleshooting FAQ

### The version number detection failed with: `-128-NOTFOUND`

Possible reasons:

 - Downloaded the GitHub-generated source archive instead of the release tarball.
 - Using a git clone that is too shallow.
 - For some reason the tags are missing from the clone.

When igraph is built, the version number is determined from multiple sources. First the build system looks for a file named `IGRAPH_VERSION`, and if there is one, it uses the version number in that file. All igraph release tarballs include this file so this covers the official release tarballs. If you know for sure what the version number is, you can create this file manually to get rid of the error.

If the `IGRAPH_VERSION` file is not found, it is assumed that the source tree is cloned from Github, so we attempt to use `git describe` to get the version number of the package based on the nearest tag in the history of the project. This can fail for multiple reasons:

 - You do not have `git` on your machine. Solution: install `git`.
 - You cloned the repository from Github with the `--depth` option and the clone was too shallow to contain the nearest tag. Solution: run `git checkout` without the `--depth` option.
 - Running `git describe` failed for some other reason. Solution: run `git describe` and try to figure out why it fails.

### igraph fails to compile with a newly released compiler

Though unlikely, this may happen due to the introduction of new warnings. The igraph build system treats warnings as errors by default. This can be turned off by setting the `IGRAPH_WARNINGS_AS_ERRORS` option to `OFF` in CMake.

Please report any such issues so that they can be fixed in igraph promptly.

### Compilation fails on RHEL 8 and clones (Rocky Linux, CentOS), as well as Ubuntu 22.04-24.04

_Note: This issue does not affect igraph 1.1 and later._

RHEL 8 contains a patched version of libxml2 2.9.7 that adds unexpected fields to the `xmlEntity` struct. This causes compiler warnings that are treated as errors by the igraph build system. The symptom will be:

```
igraph/src/io/graphml.c:73:1: error: missing field 'guard' initializer [-Werror,-Wmissing-field-initializers]
};
^
1 error generated.
```

Ubuntu 22.04 LTS and 24.04 LTS, which also include libxml2 2.9.x, received a similar patch in mid-2026, causing similar problems when compiling igraph.

This warning can be safely ignored by setting the `IGRAPH_WARNINGS_AS_ERRORS` option to `OFF` in CMake.

See also: https://github.com/igraph/igraph/issues/2698 and https://github.com/igraph/igraph/issues/2931

### The `example::safelocale` test is failing on macOS

This is a bug in macOS versions 13.0-14.0. Use macOS 14.1 or later.


