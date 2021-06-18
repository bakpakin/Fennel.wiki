Here are some things we might work on in future versions of Fennel.

None of this should be interpreted as a commitment to land a specific
feature, just a list of possibilities.

## Require-field notation

See [the require-field](RequireField) page.

## Parser Macros

See [the parser macros](ParserMacros) page.

## Error chaining

Discussed in this [thread](https://lists.sr.ht/~technomancy/fennel/%3C87wntsup0r.fsf%40whirlwind%3E)

## Relative requires

This is a conspicuous absence from Lua which causes a lot of problems;
we should come up and document with a way to require both runtime
modules and macro modules in a way that allows the whole directory to
be relocated.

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
