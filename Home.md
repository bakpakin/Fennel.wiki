Welcome to the Fennel wiki!

Lists of:

* [Codebases](Codebases) written in Fennel
* [Cookbook](Cookbook) of Fennel programming techniques
* [Editor support](Editors) for Fennel
* [Package managers](Packaging) that include Fennel
* [Writing](Writing) about Fennel

There are many different [ways to distribute](Distribution) Fennel code
depending on the context.

You can enhance the REPL by installing and configuring [readline](Readline).

## Lua Runtimes

Fennel is officially supported on:

* [PUC Lua](https://www.lua.org) versions 5.1, 5.2, 5.3, and 5.4
* [LuaJIT](https://luajit.org)

Fennel works but isn't officially supported on these Lua implementations:

* [Fengari](https://fengari.io/) (Javascript runtime)
* [RaptorJIT](https://github.com/raptorjit/raptorjit/) (LuaJIT fork)
* [gopher-lua](https://github.com/yuin/gopher-lua) (Golang)

You can also use it with these bindings to PUC:

* [NLua](https://github.com/nlua/nlua) (.NET)
* [Sweet Moon](https://github.com/gbaptista/sweet-moon) (Ruby, also supports LuaJIT)
* [HsLua](https://hslua.org/) (Haskell)

Fennel does not work on these due to bugs in the Lua implementations:

* [luerl](https://github.com/rvirding/luerl/issues/91) (Erlang runtime)
* [Cobalt](https://github.com/SquidDev/Cobalt) (Java virtual machine)
* [LuaJ](https://github.com/luaj/luaj/issues/6) (Java virtual machine)
* [rembulan](https://github.com/mjanicek/rembulan/issues/17) (Java virtual machine)
* [moonsharp](https://github.com/moonsharp-devs/moonsharp/issues/285) (.NET runtime)
* [guile-lua-rebirth](https://gitlab.com/NalaGinrut/guile-lua-rebirth/-/issues/8) (Guile)

On the JVM, LuaJ and Rembulan are abandonware; they have basic
string-handling bugs that cause Fennel to fail. Cobalt is an actively
developed LuaJ fork and has fixed the showstopper bugs, but it's not a
general-purpose Lua implementation; it's purpose-built just to support
a specific Minecraft mod and lacks a package system and basic I/O functions.
You can use it to run Fennel code, but it requires [some tricks](https://git.sr.ht/~technomancy/fennel.clj).

This only means that they cannot run the Fennel compiler. Code written
in Fennel and then AOT-compiled to Lua will usually work fine, except
on Guile where almost nothing works.

## Tools

These tools support Fennel right out of the box:

* [cloc](https://github.com/AlDanial/cloc/issues/338) (count lines of code)
* [Jeejah](https://gitlab.com/technomancy/jeejah) An nREPL server for Fennel and Lua
* [pygments](https://bitbucket.org/birkenfeld/pygments-main/pull-requests/783) (syntax highlighting)
* [chroma](https://github.com/alecthomas/chroma/pull/530) (syntax highlighting)
* [TIC-80](https://github.com/nesbox/TIC-80/pull/597) (fantasy retro game console)
* [fnlfmt](https://git.sr.ht/~technomancy/fnlfmt) (formatter)
* [fenneldoc](https://gitlab.com/andreyorst/fenneldoc) Documentation validation and generation tool
* [Linguist](https://github.com/github/linguist) syntax highlighting and language breakdown graphs library, used by Github
* [tree-sitter-fennel](https://github.com/travonted/tree-sitter-fennel) Fennel grammar for [Tree-sitter](https://tree-sitter.github.io/tree-sitter/), which in turns allows editors that use it (Neovim for example) to have syntax highlighting for Fennel
* [fennel-ls](https://sr.ht/~xerool/fennel-ls/) A language server for intelligent editing of the Fennel Programming Language
* [fennel-language-server](https://github.com/rydesun/fennel-language-server) Fennel language server protocol (LSP) support, written in Rust.
* [scintilla](https://scintilla.org) is a text editor component that contains [an LPeg grammar for Fennel](https://github.com/orbitalquark/scintillua/blob/default/lexers/fennel.lua)
* [deps](https://gitlab.com/andreyorst/deps.fnl) a dependency and PATH manager for Fennel.

These tools support Fennel with some manual tweaks:

* [bat](https://github.com/sharkdp/bat#adding-new-syntaxes--language-definitions) A **cat(1)** clone with syntax highlighting and Git integration (e.g. install [this repo](https://github.com/gbaptista/sublime-text-fennel) as a `bat` Custom Language)

## Scripting via embedded Fennel

Use Fennel instead of Lua to configure/script your software:

* [awesome-wm](https://gist.github.com/christoph-frick/d3949076ffc8d23e9350d3ea3b6e00cb) (How to use Fennel to configure the window manager [awesome](https://awesomewm.org/))
* [OpenResty REST API](https://github.com/christoph-frick/openresty-fennel-rest-api) (Example project for building a JSON REST API with Fennel on [OpenResty](https://openresty.org/en/))
* [Neovim](https://neovim.io/) (It can be configured in Lua and thanks to [Hotpot](https://github.com/rktjmp/hotpot.nvim) you can use Fennel wherever Lua is supported (which is pretty much everywhere: plugins, colors, syntax, etc.))
* [Spacehammer](https://github.com/agzam/spacehammer) (keyboard-driven workflows for Mac OS)
* [LuaTex](Fennel-in-LuaTeX). LuaTeX is a fork of the TeX typesetting system with hooks for Lua integration. LuaTeX contains an embedded Lua interpreter, so it can run Fennel code. See the [Fennel in LuaTeX wiki page](Fennel-in-LuaTeX) for details.


## Support / more resources

- On Lua:
  - [Lua mailing list](http://www.lua.org/lua-l.html) - for questions about the Lua language itself or specific Lua modules (most module authors hang out there!)
  - [Lua documentation](http://www.lua.org/docs.html) - documentation on the Lua language, including the reference manual
  - [Lua forum](https://luaforum.com) - a beginner friendly Lua community
- There are lots of recordings of great talks from
  [FennelConf](https://conf.fennel-lang.org/all) on a variety of different
  Fennel topics.
