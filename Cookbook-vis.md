The [vis](https://git.sr.ht/~martanne/vis) editor can be configured with fennel.

Add the following to your `~/.config/vis/visrc.lua`

```
require('vis')

local fennel = require("fennel")
table.insert(package.loaders or package.searchers, fennel.searcher)

local config = require("config")
```

Create an example config called `~/.config/vis/config.fnl`

```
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