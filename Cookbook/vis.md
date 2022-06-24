The [vis](https://git.sr.ht/~martanne/vis) editor can be configured with fennel.

Add the following to your `~/.config/vis/visrc.lua`

```lua
require('vis')
local fennel = require("fennel")
local config = fennel.dofile("/home/user/.config/vis/config.fnl")
```

Create an example config called `~/.config/vis/config.fnl`

```fennel
(vis.events.subscribe vis.events.WIN_OPEN
                      (fn [win]
                        (vis:command "set number on")
                        (vis:command "set autoindent on")
                        (vis:command "set tabwidth 4")
                        (vis:command "set expandtab on")
                        (vis:command "set ignorecase on")))

(fn nmap [k b]
  (vis:map vis.modes.NORMAL k b))

(nmap ";;" :<vis-window-next>)
```

Make sure that the path to [fennel.lua](https://github.com/bakpakin/Fennel/blob/main/bootstrap/fennel.lua) is `~/.config/vis/fennel.lua`

You can use [antifennel](https://fennel-lang.org/see) if you need help converting lua code to fennel.

An alternative approach to configuring vis with fennel is to compile a fennel file to lua:

```
$ fennel --compile visrc.fnl > visrc.lua
$ cp visrc.lua ~/.config/vis/visrc.lua
```

## visrc.fnl
```
(require :vis)

(vis.events.subscribe vis.events.WIN_OPEN
                      (fn [win]
                        (vis:command "set number on")
                        (vis:command "set autoindent on")
                        (vis:command "set tabwidth 4")
                        (vis:command "set expandtab on")
                        (vis:command "set ignorecase on")))

(fn nmap [k b]
  (vis:map vis.modes.NORMAL k b))

(nmap ";;" :<vis-window-next>)

```

Now run `vis` with your newly compiled `visrc.lua` config file.
