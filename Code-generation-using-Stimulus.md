# Introduction

The `igraph` C library supports several interfaces, currently R, Python and Mathematica. Often, much of the glue code between the C library and the interfaces is rather repetitive. In order to automate the code generation of the glue code between the C library and an interface, there is an automated tool available, called Stimulus, available from [`tools/stimulus.py`](https://github.com/igraph/igraph/blob/master/tools/stimulus.py). Stimulus accepts two definition files, one for functions, and one for types, which it both parses, and turns into generated code. In principle, the generated code can be any language, but currently, it is mostly used for the R interface. For that interface, it generates both the C glue code and a large part of the R interface itself, with additional R functionality being supplied in separate R source files.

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

In `stimulus.py`, each language is represented separately by its own `CodeGenerator` class. The language specific `CodeGenerator` *must* derive from the base `CodeGenerator` class provided in `stimulus.py`, and *must* be prepended with the language identifier. For example, the code generator of the C code for the R interface is named `RCCodeGenerator`. The identifier `language` that is provided as an option to `stimulus.py` corresponds to its code generator class. For example, specifiying `-l RC` in `stimulus.py` will use the `RCCodeGenerator` class to generate the code. The key ingredient of a code generator is the `generate_function` method, which is an abstract method in the `CodeGenerator` base class, and which should be implemented for any language specific class.

# Definition files

The definition files contain a list of items (either functions or types) that are the basis for generating code. The basic idea is that each function will be translated in some way, using the specified types Hence, the function definitions are common to all interfaces, and simply describe the actual C API. The type definition are language specific, and may also contain language specific descriptions.

The format of the definition files is the same for both functions and types. Although it share some resemblance with the YAML format, it is not the same. A single definition is provided by a single block of non-blank lines. The beginning of each block consists of the identifier of the item (either a function or a type), which is not indented, and contains a number of properties for that item, where each property is indented. The identifier, and all properties are closed by a `:`, similar to YAML, and are always in UPPERCASE. Lines starting with `#` are considered comments. Lines can be broken over several lines by specifying a `\` at the end of the line, a line-continuation strategy used more commonly. Each block is separate by one or more blank lines. In short, the general format is:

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

Each item in the function definition file describes a function, and is included in the `igraph` repository in [`interfaces/functions.def`](https://github.com/igraph/igraph/blob/master/interfaces/functions.def). The identifier of each item corresponds to an implemented function of the `igraph` C library. As the file format is just general, in principle, it is possible to add all types of custom properties. There are however a number of common properties, which are describe in more detail below. The most important one is the `PARAMS` property, which contains a comma-separated description of the parameters of the C igraph function. This property needs to be specified for any function (assuming a function has parameters, obviously). Secondly, some parameters may depend on other parameters (it will become clear what this entails below), which can be specified by the `DEPS` property. A return type can be provided by the `RETURN` property, although for most `igraph` functions this is actually an error code (which it is assumed to be by default). Finally, the `IGNORE` property allows to specify languages for which this function should be ignored, and no code should be hence generated for it using `generate_function`.

### PARAMS

The parameters of each function should be specified using a comma separated list, where each parameter is specified by a parameter type and a parameter identifier. In addition, it can be specified whether a parameter is considered to be an argument to the function, or a result of the function. This is the case for many `igraph` functions, since the actual return type is usually an error code, and hence the actual results of the function are returned through pointer arguments. Finally, a default value can be specified by setting it equal to (`=`) some default value. In short, the specification is

```
PARAMS: [IN/OUT] <TYPE> identifier=DEFAULT, [IN/OUT] <TYPE> identifier=DEFAULT
```

The `TYPE` identifiers are in uppercase, and correspond to the types that will be specified in the type definition file. In principle, all type identifiers are allowed here. Under the explanation of the type definition section, the most common types will be described in more detail.

By default, an argument is considered an incoming arguments (i.e. `IN`), so this will typically not be specified explicitly. If an argument should be considered a result, it is specified as `OUT`. Finally, if an argument is considered both an argument to the function, and a result, it is specified as `INOUT`. For example, adding a vertex or an edge to a graph, will mean that the `graph` argument will contain the initial graph, but it also contains the modified graph, and hence should be considered as both an incoming argument and an outgoing result.

## Type definitions

### Types

The most common types are:

- `GRAPH`
- `BOOLEAN`
- `INTEGER`
- `VECTOR`
REAL
