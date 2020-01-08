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

## Expanding the Metadata API

We could use a couple more macros to make programmatic interaction
with metadata better.

## Fennel-in-Fennel

This one is more of a pie-in-the-sky goal, but moving to a self-hosted
compiler would make some things a lot nicer. The good thing about this
goal is that it can be achieved in a step-by-step way, first by moving
as many specials as possible into macros, porting the repl, porting
the core compiler, and then porting the parser.
