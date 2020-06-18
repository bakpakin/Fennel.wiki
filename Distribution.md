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

If you have a standalone Fennel script that doesn't use any 3rd-party
libraries, the easiest way to distribute it for others to use is to
compile it to Lua and put a `#!/usr/bin/env lua` shebang at the top of
the file output.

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
`apt`, `luarocks`, etc, and distribute your file as per above. 

## Static executable

Another option would be using [luastatic][luastatic] to produce a
self-contained executable. However, if you call certain C libraries
this may not be an option; for instance, luasocket is difficult to
link statically.

Rough example:

    $ mv fennel launcher.lua
    $ luastatic launcher.lua fennel.lua fennelview.lua /usr/lib/x86_64-linux-gnu/libluajit-5.1.a -I /usr/include/luajit-2.0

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
