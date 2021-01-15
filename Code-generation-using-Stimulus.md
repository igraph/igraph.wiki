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

Each item in the function definition file describes a function, and is included in the `igraph` repository in [`interfaces/functions.def`](https://github.com/igraph/igraph/blob/master/interfaces/functions.def). The identifier of each item corresponds to an implemented function of the `igraph` C library. As the file format is just general, in principle, it is possible to add all types of custom properties. There are however a number of common properties, which are describe in more detail below. The most important one is the `PARAMS` property, which contains a comma-separated description of the parameters of the C igraph function. This property needs to be specified for any function (assuming a function has parameters, obviously). Secondly, some parameters may depend on other pieces of code (it will become clear what this entails below), which can be specified by the `DEPS` property. A return type can be provided by the `RETURN` property, although for most `igraph` functions this is actually an error code. Since this is the most common type, if no `RETURN` property is specified, it is assumed to return an `ERROR` type. Finally, the `IGNORE` property allows to specify languages for which this function should be ignored, and no code should be hence generated for it using `generate_function`.

As stated, in principle any property can be listed here, and so language specific necessities could also be included here. The most prominent example at the moment is the `NAME-R` property, which specific the name it will use to represent this function in `R`. Additionally, the `GATTR-R` and `GATTR-PARAM-R` properties, which add graph attributes based on a specified value or an R parameter respectively.

Finally, for some functions the `FLAGS` property is specified. This is parsed and the flags are set for each function, but in practice, no flag changes any of the generated code at the moment (the only value currently used is `PROGRESS`). 

### PARAMS

The parameters of each function should be specified using a comma separated list, where each parameter is specified by a parameter type and a parameter identifier. In addition, it can be specified whether a parameter is considered to be an argument to the function, or a result of the function. This is the case for many `igraph` functions, since the actual return type is usually an error code, and hence the actual results of the function are returned through pointer arguments. Finally, a default value can be specified by setting it equal to (`=`) some value. In short, the specification is

```
PARAMS: [IN/OUT] <TYPE> identifier=DEFAULT, [IN/OUT] <TYPE> identifier=DEFAULT
```

The `TYPE` identifiers are in uppercase, and correspond to the types that will be specified in the type definition file. In principle, all type identifiers are allowed here. Under the explanation of the type definition section, the most common types will be described in more detail.

By default, a parameter is considered an argument (i.e. `IN`), so this will typically not be specified explicitly. If a parameter should be considered a result, it is specified as `OUT`. Finally, if a parameter is considered both an argument to the function, and a result, it is specified as `INOUT`. For example, adding a vertex or an edge to a graph, will mean that the `graph` argument will contain the initial graph, but it also contains the modified graph, and hence should be considered as both an incoming argument and an outgoing result.

The default specified by `DEFAULT` can refer to a list of possible defaults specified for the specific `TYPE`. For example, `CONNECTEDNESS mode=WEAK` refers to the default of `WEAK` connectedness, where `WEAK` actually refers to the default specified for the `TYPE` `CONNECTEDNESS`, which for the R code generator generates the code `c("weak", "strong")`.

## DEPS

Some parameters may require some other code to obtain some results. The different parameters are separated by commas, and the different codes are simply separated by whitespace. In short, the arguments for this dependency are specified as
```
DEPS: parameterx ON code1 code2, parametery ON code1 code2
```

For example, when specifying vertices, `R` ensures that these are correct vertex sequences for the graph (for example, translating vertex names to vertex indices). Many functions contain this dependency, specified as `DEPS: vids ON graph`, where `vids` has the type `VERTEXSET`. The dependencies can be used in the templates for the type definitions as `%I[dependency number]%` (see more detail in the type definitions). For example, `DEPS: res ON graph vids` contains two dependencies, and hence `%I1%` refers to `graph`, and `%I2%` refers to `vids`.

## Type definitions

### Types

The most common types are:

- `GRAPH`
- `BOOLEAN`
- `INTEGER`
- `VECTOR`
REAL
