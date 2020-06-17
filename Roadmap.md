Here are some things we might work on in future versions of Fennel.

None of this should be interpreted as a commitment to land a specific
feature, just a list of possibilities.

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

## Extensible Compiler Checks

Moved to a separate [plugins page](Plugins).

## Fennel-in-Fennel

Moved to a separate [self hosting page](SelfHosting)
