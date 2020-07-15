One long-term goal of Fennel is to make it so that Fennel is written
in itself. This presents several challenges, but we have taken an
incremental approach that has allowed us to ship several pieces
in Fennel already.

## ☑ Fennelview (pretty-printer)

This has been implemented in Fennel since the beginning, which was
made easier by keeping it as a separate file.

## ☑ Built-in macros

This includes simpler things like `when`, `doto`, and `lambda`, which
were formally Lua special forms, but also big features like
`match`. Also nearly every new additional form now gets implemented as
a macro in Fennel now instead of as a special in Lua.

## ☑ The REPL

The old Lua implementation was replaced with one done in
Fennel. However, the repl and macros are both implemented as strings
embedded inside Fennel's Lua compiler, making them a bit more
cumbersome to edit.

## ☑ Fennelfriend

The improved compiler errors were implemented in a separate module.

## ☑ The Launcher

In 0.4.0 the `fennel` launcher script was replaced with a Fennel
version, allowing `include` to be used to create a standalone file
instead of loading a separate `fennelview.fnl` file at runtime.

## ☑ Test suite

The core is written in Lua, and the more "outer" things are tested in
Fennel. We can precompile the core tests into Lua, but until we do
that, we need them not to rely upon the things that they are testing.

## ☑ Utils functions

These are almost all just pure functions; very easy to port to Fennel.

Basic general-purpose table functions:
* stablepairs, map, kvmap, allPairs, copy

AST-related functions:
* list
* sym
* sequence
* expr
* varg
* isList
* isSym
* isTable
* isSequence
* isMultiSym
* isQuoted
* isExpr
* deref

Other functions:
* isValidLuaIdentifier
* propagateOptions
* getenv
* debugOn
* luaKeywords (not actually a function)

## ☑ The Parser and Tokenizer

This has not been integrated into Fennel itself, but a self-hosted
implementation exists as part of
[Fennel the Book](https://benaiah.me/pastes/fennel-the-book.html)

Only three functions are needed outside this module:
* granulate
* stringStream
* parser

## ☑ The Compiler

This is the heart of the whole thing.

```lua
{
    -- compiling functions:
    compileString=compileString, compileStream=compileStream,
    compile=compile, compile1=compile1, emit=emit, destructure=destructure,

    -- AST functions:
    gensym=gensym, autogensym=autogensym, doQuote=doQuote,
    macroexpand=macroexpand, globalUnmangling=globalUnmangling,
    applyManglings=applyManglings, globalMangling=globalMangling,

    -- scope functions:
    makeScope=makeScope, keepSideEffects=keepSideEffects,
    declareLocal=declareLocal, symbolToExpression=symbolToExpression,

    -- general functions:
    assert=assertCompile, metadata=makeMetadata(), traceback=traceback,
}
```

## ☑ Special forms

Mostly this module just adds definitions to the `specials` field of
the global scope table created in the previous section. However, some
of the functions that must be defined in order to make the specials
work are also needed later on:

* wrapEnv
* makeCompilerEnv
* currentGlobalNames
* loadCode
* macroLoaded
* searchModule
* doc

## ☑ "outer"

In order to make this happen, we first need to split each of these
sections above out into "pseudo-modules" which isolate and enforce
module boundaries so we can untangle everything and make sure that the
dependencies between the different parts are clear.

Apart from the four modules mentioned above, there is an "outer"
module which pulls them all together and implements a few high-level
functions:

* make-searcher
* dofile-fennel
* eval
* repl

This section of code must also define built-in macros and construct a
module table that serves as the public API.

Once everything is split out into distinct modules, we can port the
"outer" module to Fennel and use `--require-as-include` to bring in
the existing Lua implementation as-is.

At that point each individual module can be ported on a case-by-case
basis to Fennel and moved into the outer `fennel.fnl` file. We would
keep the `fennel.lua` compiled output checked into the repo, and
possibly a copy of the old pre-self-hosted compiler as well.

## ☐ Cleanup tasks

* ☐ Remove camelCasing from everywhere except public API
* ☐ Convert as many specials as possible to macros
* ☐ Remove all (lua :break) calls from compiler
* ☐ Remove all early returns from compiler
* ☐ Replace docSpecial with using special fn's own docstrings
