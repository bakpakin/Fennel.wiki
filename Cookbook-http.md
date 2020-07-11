Your best bet for making HTTP calls is thru [curl](https://github.com/Lua-cURL/Lua-cURLv3/).

This code assumes you're interacting with a JSON-based API. We use
[dkjson](http://dkolf.de/src/dkjson-lua.fsl/home) here because it's
pure-lua, which eases distribution.

```clj
(include :cURL.impl.cURL) ; only necessary for standalone builds
(local curl (require :cURL))
(local view (require :fennelview))

(λ request [url]
  (let [out []]
    (with-open [h (curl.easy {:url url
                              :httpheader ["User-Agent: Fennel example"]
                              :writefunction {:write #(table.insert out $2)}})]
      (h:perform))
    (json.decode (table.concat out "\n"))))
```

Building an executable is a little more complicated when you have a C
library as a dependency, but luckily in this case it is not too bad
with the `--compile-binary` and `--native-module` Fennel options.

Clone this fork of [Lua-cURLv3](https://github.com/technomancy/Lua-cURLv3) into
your repository and use the `makefile-add-static` branch. (In the
future this should get merged into the main repository.)

The `STATIC_LUA_LIB` and `LUA_INCLUDE_DIR` variables will need to be
adjusted depending on your platform; the values below are for
Debian-based systems using Lua 5.3.

```Makefile
LUA ?= 5.3

STATIC_LUA_LIB ?= /usr/lib/x86_64-linux-gnu/liblua$(LUA).a
LUA_INCLUDE_DIR ?= /usr/include/lua$(LUA)

LUA_PATH="?.lua;Lua-cURLv3/src/lua/?.lua"

http-bin: http.fnl Lua-cURLv3/lcurl.a
	CC_OPTS="-lcurl" LUA_PATH=$(LUA_PATH) fennel --compile-binary $< $@ \
		$(STATIC_LUA_LIB) $(LUA_INCLUDE_DIR) \
		--native-module Lua-cURLv3/lcurl.a
	chmod 755 $@

Lua-cURLv3/lcurl.a:
	make -C Lua-cURLv3/ lcurl.a LUA_IMPL=$(LUA) LUA_INC=$(LUA_INCLUDE_DIR)

.PHONY: clean run
```

The `http-bin` executable produced will run on any system that has
Curl installed, but it does not need to have Lua, Fennel, or the
Lua-curl bindings.

For a complete example see the
[fennel-http-example](https://git.sr.ht/~technomancy/fennel-http-example) repo.
