# Packaged For:

Fennel is currently packaged & maintained on the following distributions

* Alpine Linux (Maintainer: Will Sinatra <wpsinatra@gmail.com>)
* Arch Linux (Maintainer: Katie Wolfe <wolfe@katie.host>)

(If you're aware of other distributions, please add them herein!)

# Dependencies:
One of the following:
lua5.1, lua5.2, lua5.3, luajit

# Make Dependencies:
One of the following:
lua5.1-libs, lua5.2-libs, lua5.3-libs, luajit-libs
lua5.1-dev, lua5.2-dev, lua5.3-dev, luajit-dev

# Building Fennel:
Fennel can be distributed as a compiled binary, or as a single-file Lua
script. It's up to the person packaging to decide which makes more sense in
context, but the main advantage of the binary is that it does not depend on
having Lua installed on the box, and in the context of a package manager this
is usually not particularly relevant.

## Compiled:
Simply invoke the following in your build form:

```
build() {
    make fennel-bin
}
```

The Makefile lists the following lua libs and include directory; the defaults
are Debian-specific, but overrides can be passed in as arguments to `make`.

```
STATIC_LUA_LIB ?= /usr/lib/x86_64-linux-gnu/liblua5.3.a
LUA_INCLUDE_DIR ?= /usr/include/lua5.3
```

For instance, on Alpine:

```
make fennel-bin STATIC_LUA_LIB=/usr/lib/liblua-5.3.so.0.0.0 LUA_INCLUDE_DIR=/usr/include/lua5.3
```

Otherwise compilation on glibc and musl libc systems is the same.

## As Lua:
Simply invoke the following in your build form

```
build() {
    make fennel LUA=lua5.3 # or whichever Lua executable you prefer
}
```

# Installing:
The following files should be accounted for in the Fennel package:

* `fennel`: the executable
* `fennel.1`: the man page
* `fennel.lua`: the compiler, as a Lua library
* `fennelview.lua`: the pretty printer, as a Lua library
* `fennelfriend.lua`: the enhanced compiler error messages, as a Lua library

The following package function is from the Alpine APKBUILD for Fennel, and installs fennelview, fennelfriend, & fennel.lua into /usr/share/lua/lua5.3. fennel.1 is installed to /usr/share/man/man1/fennel.1, and the fennel binary is installed to /usr/bin/fennel.

If installing the fennel script instead of the fennel binary, simply swap fennel-bin for fennel in the install call.

```
package() {
        install -Dm644 "fennelview.lua" \
                        -t "$pkgdir/usr/share/lua/$_lua_version/"

        install -Dm644 "fennelfriend.lua" \
                        -t "$pkgdir/usr/share/lua/$_lua_version/"

        install -Dm644 "fennel.lua" \
                        -t "$pkgdir/usr/share/lua/$_lua_version/"

        install -Dm644 "fennel.1" \
                        -t "$pkgdir/usr/share/man/man1/fennel.1"

        install -Dm755 "fennel-bin" \
                        "$pkgdir/usr/bin/fennel"
}
```
