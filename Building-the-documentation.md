Basic documentation build instructions are in the main doc pages:

https://igraph.org/c/html/latest/igraph-Installation.html#igraph-Installation-building-the-documentation

If documentation build fails due to validation errors, but there is no hint on what is actually wrong, it helps to validate using `xmllint`. Within the build directory, issue the following command:

```
xmllint --xinclude --noout --postvalid doc/igraph-docs.xml
```