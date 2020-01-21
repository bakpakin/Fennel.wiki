Here are some things we might work on in future versions of Fennel.

None of this should be interpreted as a commitment to land a specific
feature, just a list of possibilities.

## Macroexpander

Right now the macro system is a bit difficult to debug because macros
get converted directly into special forms at definition which emit Lua
directly, so there's no way to see the data structures returned by the
macro.

https://github.com/bakpakin/Fennel/issues/183

## Improved importing of macros

The existing `require-macros` form loads all macros from a given module
into the current scope. This is less than ideal because it doesn't let
you statically identify which macros come from which modules. We
should load macros in a way that makes them feel more like locals.

https://github.com/bakpakin/Fennel/issues/180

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

## Extensible Compiler Checks

There are a couple ideas for static analysis steps we would love to
support that might not be a good fit to include in Fennel itself. We
should include a compiler API that will allow 3rd-party code to
perform checks such as [module field existence](https://p.hagelb.org/fennel-module-fields.html)
 or [module function arity](https://p.hagelb.org/fennel-module-arity.html).

## Expanding the Metadata API

We could use a couple more macros to make programmatic interaction
with metadata better.

## Fennel-in-Fennel

This one is more of a pie-in-the-sky goal, but moving to a self-hosted
compiler would make some things a lot nicer. The good thing about this
goal is that it can be achieved in a step-by-step way, first by moving
as many specials as possible into macros, porting the repl, porting
the core compiler, and then porting the parser.
