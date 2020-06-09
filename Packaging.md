# Packaged For:

Fennel is currently packaged & maintained on the following distributions

* Alpine Linux (Maintainer: Will Sinatra <wpsinatra@gmail.com>)
* Arch Linux (Maintainer: Katie Wolfe <wolfe@katie.host>)
* Debian Linux (Maintainer: Elana Hashman <ehashman@debian.org>)

(If you're aware of other distributions, please add them herein!)

# Dependencies:
One of the following:
lua5.1, lua5.2, lua5.3, luajit

# Make Dependencies:
One of the following:
lua5.1-libs, lua5.2-libs, lua5.3-libs, luajit-libs
lua5.1-dev, lua5.2-dev, lua5.3-dev, luajit-dev

# Building Fennel:
Fennel can be distributed as a compiled binary, or as a lua script

## Compiled:
Simply invoke the following in your build form

```
build() {
    make fennel-bin
}
```

By default the Makefile lists the following lua libs and include directory, these are Debian specific.

```
STATIC_LUA_LIB ?= /usr/lib/x86_64-linux-gnu/liblua5.3.a
LUA_INCLUDE_DIR ?= /usr/include/lua5.3
```

On Alpine we've had to patch the Makefile with the following lib and directory, due to the way Lua is packaged.

```
STATIC_LUA_LIB ?= /usr/lib/liblua-5.3.so.0.0.0
LUA_INCLUDE_DIR ?= /usr/include/lua5.3
```
Otherwise compilation on glibc and musl libc systems is the same.

## As Lua:
Simply invoke the following in your build form

```
build() {
    make fennel
}
```

On Alpine, due to the way Lua is packaged, only Lua5.1 provides a symlink to /usr/bin/lua. By default Fennel's Makefile uses #!/usr/bin/env lua. On Alpine we've added the following to the build form, to properly link to Lua5.3

```
sed -i "s|#!/usr/bin/env lua|#!/usr/bin/env lua5.3|" fennel
````

# Installing:
The following files should be accounted for in the Fennel package:
fennel, fennelview.lua, fennelfriend.lua, fennel.lua, fennel.1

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