Because Fennel can be used in so many different contexts, it can be
difficult to know how to prepare your code so it can be used by
others. Here is a selection of different methods and tips for how to
work with them:

## Running from source

For certain kinds of programs, you don't need any fancy distribution
mechanism beyond simply running from a source checkout. In this case
it's best to simply include a copy of the standalone `fennel` Lua
script (from running `make fennel` in the Fennel codebase) in your
repository.

For instance, the [pengbot][pengbot] IRC bot can be run just by
executing `make run` in a source checkout:

```
run:
	./fennel pengbot.fnl $(SERVER) $(PORT) $(NICK) $(CHANNEL)
```

## Simple Scripts

If you have a standalone Fennel script that doesn't use any C
libraries, the easiest way to distribute it for others to use is to
compile it to Lua and put a `#!/usr/bin/env lua` shebang at the top of
the file output. This will run on any system that already has Lua
installed.

    $ echo "#!/usr/bin/env lua" > myprogram
    $ fennel --require-as-include --compile myprogram.fnl >> myprogram
    $ chmod 755 myprogram

The `--require-as-include` flag will make it so your compiled program
includes any files required directly. It will not include transitive
requires from Lua, so you may need to directly require some of those
modules which you wouldn't otherwise need.

If you do have dependencies on C code, it gets trickier. Depending on who
you're distributing to, you can recommend in your documentation (or in
a load error message) that your users install the libraries using
`apt`, `luarocks`, etc, and distribute your file as per above. Or you
can compile a binary.

## Binary executable

If you want to distribute something that works on systems that don't
already have Lua, you can compile a binary that includes Lua along
with your program. You will have to compile a separate binary for every
OS+architecture you want to support, but this can be completely
standalone. You will need a compiled `liblua.a` archive as well as the
development headers for Lua.

    $ fennel --compile-binary myprogram.fnl myprogram \
        /usr/lib/x86_64-linux-gnu/liblua5.3.a /usr/include/lua5.3

These are the paths you would use for Lua 5.3 on a Debian-based system.

Installing `gcc-mingw-w64-i686` package and exporting `CC=i686-w64-mingw32-gcc`
allows you to cross-compile Windows binaries from a Debian-based system,
but you will need to check out Lua from source and build `liblua.a`
for windows using `i686-w64-mingw32-gcc` first:

    $ curl https://www.lua.org/ftp/lua-5.3.5.tar.gz | tar xz
    $ make -C lua-5.3.5 mingw CC=i686-w64-mingw32-gcc # creates lua-5.3.5/src/liblua.a

The --compile-binary method can also be used to distribute standalone
programs that use C libraries; see the [Cookbook HTTP](Cookbook-http)
page for details.

## LÖVE (love2d)

One of the most popular uses of Fennel is to create games with the
[LÖVE][love2d] framework. The [min-love2d-fennel][love2d-min] project
skeleton provides everything you need to get started.

The included Makefile can create executables for Windows, Mac OS, and
Linux-based systems as well as `.love` files which are portable to any
system if you install the LÖVE framework manually. It also supports
automating publishing to [itch.io][itchio], the fabulous game hosting
web site.

In this case, all the Fennel code is loaded from `.fnl` files during
development, but then precompiled into `.lua` code for
distribution. This allows a nice tight feedback loop during
development but doesn't involve the compiler unnecessarily later on.

## Luarocks

TODO: someone should write this who uses luarocks!

[pengbot]: https://git.sr.ht/~technomancy/pengbot
[luastatic]: https://github.com/ers35/luastatic
[love2d]: https://love2d.org
[love2d-min]: https://gitlab.com/alexjgriffith/min-love2d-fennel
[itchio]: https://itch.io
