# Introduction

The igraph C library supports several interfaces, currently R, Python and Mathematica. Often, much of the glue code between the C library and the interfaces is rather repetitive. In order to automate the code generation of the glue code between the C library and an interface, there is an automated tool available, called Stimulus, available from [`tools/stimulus.py`](https://github.com/igraph/igraph/blob/master/tools/stimulus.py). Stimulus accepts two definition files, one for functions, and one for types, which it both parses, and turns into generated code. In principle, the generated code can be any language, but currently, it is mostly used for the R interface. For that interface, it generates both the C glue code and a large part of the R interface itself, with additional R functionality being supplied in separate R source files.

`stimulus.py` can be called as follows:

```
stimulus.py -f <function-file>
            -t <type-file>
            -l language
            -i <input-file>
            -o <output-file>
            -h --help -v
```

The `<function-file>` and `<type-file>` are the definition files for the functions and the types respectively. We will explain them in greater detail below. The `language` is an identifier of a language (currently only `RR`, `RC`, and `RNamespace`) are used in practice. The `<input-file>` is in principle simply read and output to the `<output-file>`, to which any generated code will also be written.

# Language

In `stimulus.py`, each language is represented separately by its own `CodeGenerator` class. The language specific `CodeGenerator` *must* derive from the base `CodeGenerator` class provided in `stimulus.py`, and *must* be prepended with the language identifier. For example, the code generator of the C code for the R interface is named `RCCodeGenerator`. The identifier `language` that is provided as an option to `stimulus.py` corresponds to its code generator class. For example, specifiying `-l RC` in `stimulus.py` will use the `RCCodeGenerator` class to generate the code.

# Definition files

The definition files contain a list of items (either functions or types) that are the basis for generating code. The basic idea is that each function will be translated in some way, using the specified types Hence, the function definitions are common to all interfaces, and simply describe the actual C API. The type definition are language specific, and may also contain language specific descriptions.

The format of the definition files is the same for both functions and types. Although it share some resemblance with the YAML format, it is not the same. A single definition is provided by a single block of non-blank lines. The beginning of each block consists of the identifier of the item (either a function or a type), which is not indented, and contains a number of properties for that item, where each property is indented. The identifier, and all properties are closed by a `:`, similar to YAML. Lines starting with `#` are considered comments. Lines can be broken over several lines by specifying a `\` at the end of the line, a line-continuation strategy used more commonly. Each block is separate by one or more blank lines. In short, the general format is:

```
<identifier>:
    <property>: <value>
    <property>: <value>
    ....

<identifier>:
    <property>: <value>
    <property>: <value>
```

## Function definitions

## Type definitions

