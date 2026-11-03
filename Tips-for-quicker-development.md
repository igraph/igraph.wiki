You are well on your way to completing your first PR, and understand the basic principles of writing igraph code. But you find the endless recompile-test cycles of C development to be tedious and time consuming. Here are some tips on how to be more efficient.

### Efficient development

 * We strongly recommend using a Unix-like system (Linux or macOS) for development. If you are on Windows, consider using WSL.
 * Once you've configured igraph using CMake, use the `ccmake` utility to easily make changes to configuration options. Run `ccmake .` in your build directory to get started. Change options, hit `c` to reconfigure, `g` to regenerate build files, and you're ready to re-build!
 * Use a good IDE and learn how to use its refactoring features. While reviewing your PR, we may ask you to rename variables, functions, or reorder function parameters before the PR can be merged. IDEs can automate these tasks. [CLion](https://www.jetbrains.com/clion/) (free for non-commerical use), [Qt Creator](https://www.qt.io/offline-installers), and [Visual Studio Code with the C/C++ Extension Pack](https://code.visualstudio.com/docs/languages/cpp) are all capable choices.
 * Learn how to be efficient when using the terminal. Use a good Unix shell, or shell setup, that offers autocomplete for common tasks such as build targets, git branch names, etc. 

### Build performance

 * Make sure you have `ccache` installed: it can reduce rebuild times to under 10 seconds. The igraph build system makes use of it automatically.
 * Use parallel build. If you use `make` (the default with CMake on Unix systems), use the `-j` option. 
 * You can use `ninja` as an alternative to `make`: it will noticeably speed up both CMake running times and build times, and performs parallel builds by default. Pass `-GNinja` to `cmake` to choose the Ninja generator. You can set the `CMAKE_GENERATOR` environment variable to set your default generator. Consider adding this variable to your profile.
 * Make sure that [all dependencies](https://igraph.org/c/html/latest/igraph-Installation.html#igraph-Installation-prerequisites) are installed on your computer. While igraph bundles most of these, using external versions reduces build times.

### Testing and debugging

 * You can set the `CTEST_PARALLEL_LEVEL` environment variable to run tests in parallel by default. Consider adding this to your profile.
 * You can build a single test using the appropriate target. `make test_igraph_is_tree` would build only this single test. You can then either run the test executable manually as `tests/test_igraph_is_tree` or also check its output using `ctest -R igraph_is_tree`.
 * Make use of sanitizers during development: [[Using sanitizers to find bugs]].
 * It is sometimes useful to have more than one CMake build directory, containing different configurations. Within the igraph source tree, directory names of the form `build` and `build-*` are ignored in `.gitignore`. Use these names.