igraph has excellent portability across platforms, verified in [PR #3098](https://github.com/igraph/igraph/pull/3098), which we need to maintain. This page has notes about portability testing, and documents findings from such tessts.

It is important to remember that flags or feature macros that enable certain standards will usually also remove features/functions that are not in that standard. Defining `_POSIX_SOURCE` will remove functions not in POSIX, and can break C++ code on multiple platforms. The strict mode flag `-std=c99` (as opposed to `-std=gnu99`) also removes functions, and currently breaks igraph. With glibc, needed features can be re-enabled by defining `_DEFAULT_SOURCE`.

To test igraph in strict mode, pass the following options to CMake:

    -DCMAKE_C_EXTENSIONS=OFF -DCMAKE_C_FLAGS=-D_DEFAULT_SOURCE

The first one uses strict mode (`-std=c99` instead of `-std=gnu99`), the second re-adds functions that strict mode removed.

### Notes on feature macros

 - Old versions of igraph defined `_GNU_SOURCE`. This problematic, both because it is specific to certain systems and because it replaces some functions with non-standards-compliant versions. In particular, it silently breaks the vendored GLPK my switching to the GNU version of `strerror_r()`, used in `xstrerr()`.
 - Later versions of igraph, up to 1.0.x, used `_POSIX_C_SOURCE=200809L`. This broke the build on macOS and several BSD. macOS required also adding `_DARWIN_SOURCE`, and BSD package maintainers patched out `_POSIX_C_SOURCE`.