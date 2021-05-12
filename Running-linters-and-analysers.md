# Linters and analysers

## [Clang Static Analyzer](https://clang-analyzer.llvm.org/)

### From the command line

Your Clang installation should have come with a script called [`scan-build`](https://clang-analyzer.llvm.org/scan-build.html). This may have different names in some package managers. For example, in MacPorts, the script belonging to Clang 11 is called `scan-build-mp-11`.

`scan-build` will set the `CC` and `CXX` environment variables to a special compiler executable that generates analysis reports, runs the build tool given as its argument, then collects those reports and creates an interactive webpage to browse them.  

> Note by @szhorvat: There are reports that older versions may require `make` instead of `ninja`. I verified that the analyser included with Clang 11 works with `ninja`.

Assuming `ninja` as the build tool,

```
scan-build cmake -GNinja ..
scan-build ninja
```

You should now see each problem output to the terminal. When the build is finished, `scan-build` will output instructions on how to view the final report in a web browser. Example:

```
scan-build: 93 bugs found.
scan-build: Run 'scan-view /var/folders/31/l_62jfs110lf0dh7k5n_y2th0000gq/T/scan-build-2021-05-12-160823-64252-1' to examine bug reports.
```

Follow these instructions to get an interactive webpage, and remember that `scan-view` may also have an alternative name on your system.

### Run within Xcode

Browsing the reports is more convenient within Xcode. First, create an Xcode project with CMake:

```
cmake -GXcode ..
```

Now open it:

```
open igraph.xcodeproj
```

Xcode will ask whether to automatically create schemes. It is fine (and quickest) to confirm this.

To run the analyser, within Xcode, choose Product -> Analyze.

By default, this will use Xcode's default Clang version. To permanently patch Xcode to use a different (perhaps newer) Clang build, use the `set-xcode-analyzer` script which comes with LLVM Clang. For example,

```
set-xcode-analyzer --use-checker-build=/opt/local/libexec/llvm-11/
```

The `--use-checker-build` argument must point not to an executable, but to the root directory of the Clang installation.

## [cppcheck](http://cppcheck.sourceforge.net/)

TODO