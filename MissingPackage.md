# When the package system is missing

Lua includes a module system based on the [package][1] table. Modules
are first-class tables (technically not required to be a table, but in
practice they almost always are) which get returned by the [require][2]
function which also handles caching. The job of locating modules is
delegated to the `package.searchers` (or `package.loaders` in Lua 5.1)
table; a list of functions which are consulted to try to find a given
module.

The package system is intuitive and flexible enough to adapt to any
context where Lua is used. The default searchers look on disk for
files ending in `.lua` or C modules which provide the module in
question. Even when the default searchers are not applicable (for
instance, in sandboxed programs) it's still possible to use the module
system; for example, [LÖVE][3] includes searchers which can load from
its game archives instead of from disk.

## Removed package

Despite this, there are still some Lua systems which make the mistake
of removing the package system instead of adapting it; for example
[Defold][4], [MoonSharp][5], and [Cobalt][6]. This unnecessary change
breaks the `--require-as-include` functionality of Fennel; in order to
combine multiple modules into one file, Fennel emits code which relies
on the [package.preload][7] table.

Because this technique is used to compile Fennel itself, this means
that the Fennel compiler cannot be loaded into these Lua systems.

## Fixing it yourself

One of the great things about Lua's package system is that it's not
magic. In fact, Lua provides you with the necessary materials to
rebuild it entirely in user-space.

```lua
-- a userspace reimplementation of Lua's package system, for Lua
-- implementations that omit it, like Cobalt or Moonsharp.

local searchpath=function(name, path, sep, rep)
end

local preload_searcher = function(modname)
   return package.preload[modname]
end

-- TODO: You would probably want to add a file-based path searcher
-- or some searcher based on a virtual filesystem for it to be more useful.
-- As is this is mostly just enough to allow running code compiled using
-- require-as-include.

package = {loaded={},
           path="",
           preload={},
           searchers={preload_searcher},
           searchpath=searchpath}

require = function(modname)
   if(package.loaded[modname]) then
      return package.loaded[modname]
   else
      for _,searcher in ipairs(package.searchers) do
         local loader, arg = searcher(modname)
         if(loader) then
            local mod = loader(modname, arg)
            if(mod) then
               package.loaded[modname] = mod
               return mod
            end
         end
      end
   end
   error(string.format("module %s not found", modname))
end
```

[1]: https://www.lua.org/manual/5.4/manual.html#pdf-package
[2]: https://www.lua.org/manual/5.3/manual.html#pdf-require
[3]: https://www.love2d.org/wiki/love.filesystem
[4]: https://defold.com/
[5]: https://www.moonsharp.org/
[6]: https://github.com/cc-tweaked/Cobalt
[7]: https://www.lua.org/manual/5.4/manual.html#pdf-package.preload
