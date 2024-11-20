# igraph C library troubleshooting FAQ

### igraph fails to compile with a newly released compiler

Though unlikely, this may happen due to the introduction of new warnings. The igraph build system treats warnings as errors by default. This can be turned off by setting the `IGRAPH_WARNINGS_AS_ERRORS` option to `OFF` in CMake.

Please report any such issues so that they can be fixed in igraph promptly.

### Compilation fails on RHEL 8 or clones (Rocky Linux, CentOS)

RHEL 8 contains a patched version of libxml2 2.9.7 that adds unexpected fields to the `xmlEntity` struct. This causes compiler warnings that are treated as errors by the igraph build system. The symptom will be:

```
igraph/src/io/graphml.c:73:1: error: missing field 'guard' initializer [-Werror,-Wmissing-field-initializers]
};
^
1 error generated.
```

This warning can be safely ignored by setting the `IGRAPH_WARNINGS_AS_ERRORS` option to `OFF` in CMake.

See also: https://github.com/igraph/igraph/issues/2698


