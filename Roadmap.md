Here are some things we might work on in future versions of Fennel.

None of this should be interpreted as a commitment to land a specific
feature, just a list of possibilities.

## whole-table destructure

Sometimes you want to destructure a table but you also want to have
the entire table available too. In Clojure you can do:

    (let [{abc :abc :as whole} {:abc 123}] (prn abc whole))

That particular notation is not suitable for Fennel, but we should
come up with an analogous feature, if we can come up with a syntax
that works for it.

## save bytecode in --compile-binary

The `--compile-binary` command currently embeds your Fennel program as
a byte array of source in a C file before compiling that to a
binary. It would be more efficient to compile it to bytecode and embed
the bytecode in the C source.

## Table macros

We recently introduced `map` and `kvmap` to the compiler internals,
and it's helped clean up a fair bit of code. We could also expose it
in Fennel code itself, although it would have to me a macro which
would expand to an `each` call because of the restriction of having no
runtime.

The `map` function is simple:

    (map [1 2 3] (fn [x] (+ x 2)))

This uses ipairs to loop over the table in question and always returns
a sequential table. The arguments are backwards from most lisps, but
consistent with Lua's `table` functions which always take the table first.

For `kvmap` it's more complicated. The mapped function should take
both the key and the value as arguments. We could make it so that if
the function returns two values, they're taken as a key and value to
be put in the output table, but if it returns one value, then it's put
in using `table.insert`. With this behavior, `kvmap` can be used as a
`filter` function.

In addition, both functions could use `#(. $1 ,f)` as their mapped
function when provided with a keyword or number as the "function".

Since `kvmap` is a superset of `map` we could omit the latter; the
only annoyance is that the mapped function takes an extra arg.

We might also consider an `imap` macro that operates on iterators
instead of tables.

## Expanding the Metadata API

We could use a couple more macros to make programmatic interaction
with metadata better.

We might also consider moving AST metadata to use the same system; the
current system is a bit of a mishmash since lists and non-list tables
are treated differently.
