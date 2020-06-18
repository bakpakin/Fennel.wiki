This document sketches out a proposed high-level design for a plugin system
to allow the compiler to be extended in ways beyond just macros;
implementation is currently happening on the `plugin` branch. On this branch
you can activate a plugin by adding `--compiler-plugin myplugin.fnl` as a
command-line argument.

A plugin is a table which contains functions that get called by the compiler
at various extension points in the compilation process. At this time the
return value is always ignored; plugins typically act by throwing errors when
they detect problems. Plugins are loaded in
[compiler scope](https://fennel-lang.org/reference#compiler-api).

The interface for compiler plugins is necessarily coupled somewhat closely
with the implementation of the compiler itself, so the plugin system is
probably going to be the most volatile and least stable part of Fennel.

## Example

See [linter.fnl](https://github.com/bakpakin/Fennel/blob/plugin/linter.fnl) and
[fennelfriend.fnl](https://github.com/bakpakin/Fennel/blob/plugin/fennelfriend.fnl).

## Extension points

Right now these are the supported functions a plugin can provide; more may be
added in the future:

### `assert-compile`

Invoked any time the compiler needs to make an assertion.

Arguments:

* `condition`: must be truthy for the assertion to pass
* `msg`: a message to display if the assertion fails
* `ast`: the AST prompting the assertion
* `source`: a string containing the code being compiled, when available

### `call`

Invoked any time a function call is compiled. Does not include calls
to macros or special forms.

Arguments:

* `ast`: the AST being compiled
* `scope`: the scope for the compiled code

### `destructure`

Invoked whenever any destructuring is compiled.

Arguments:

* `from`: the AST of the expression being destructured
* `to`: the AST the value is being bound to
* `scope`: the scope for the compiled code

### `do`

Invoked at the end of any `do` block.

Arguments:

* `ast`: the AST being compiled
* `scope`: the scope for the compiled code

### `fn`

Invoked at the end of any function being compiled.

Arguments:

* `ast`: the AST being compiled
* `scope`: the scope for the compiled code

### `parse-error`

Invoked when the parser encounters invalid input.

Arguments:

* `msg`: a message describing the failure
* `filename`: the file being parsed, or "unknown"
* `line`: the line number on which the error occurred, or "?"
* `byteindex`: the byte offset in the file at which the error occurred
* `source`: a string containing the code being compiled, when available

### `symbol-to-expression`

Invoked any time a symbol is referenced in the context of an
expression. Can be a multisym.

Arguments:

* `ast`: the AST being compiled
* `scope`: the scope for the compiled code

