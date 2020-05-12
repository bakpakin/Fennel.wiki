# Self Hosting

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

## ☐ The Parser and Tokenizer

This has not been integrated into Fennel itself, but a self-hosted
implementation exists as part of [Fennel the Book](https://benaiah.me/pastes/fennel-the-book.html)

## ☐ The Compiler Core

This ... is going to be hard. Once we've gotten to this point it's
hard to see how progress can continue to be incremental; it may
necessitate the rest of it being done in one fell swoop.

## ☐ Remaining special forms

Possibly these can be rewritten in terms of the `lua` special?

## ⛞ Test suite

The core is written in Lua, and the more "outer" things are tested in
Fennel. We can precompile the core tests into Lua, but until we do
that, we need them not to rely upon the things that they are testing.
