Here are some things we might work on in future versions of Fennel.

None of this should be interpreted as a commitment to land a specific
feature, just a list of possibilities.

## Parser Macros

See [the parser macros](ParserMacros) page.

## save bytecode in --compile-binary

The `--compile-binary` command currently embeds your Fennel program as
a byte array of source in a C file before compiling that to a
binary. It would be more efficient to compile it to bytecode and embed
the bytecode in the C source.

## Expanding the Metadata API

We could use a couple more macros to make programmatic interaction
with metadata better.

We might also consider moving AST metadata to use the same system; the
current system is a bit of a mishmash since lists and non-list tables
are treated differently.

## Simultaneous Multi-value and Guard Pattern Matching

Right now in the `match` macro, you can write a multi-valued pattern
using parens, and you can use parens to indicate guard patterns. But
right now we don't support both at the same time.
