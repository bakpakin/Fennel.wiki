## `\directfennel`:

This defines `\directfennel`, a TeX macro like [\directlua](https://wiki.luatex.org/index.php/Writing_Lua_in_TeX), for embedding Fennel code within a `.tex` file:

```tex
\def\directfennel#1{%
  \directlua{require("fennel").install().eval("\luaescapestring{#1}")}}
% example usage:
\directfennel{(tex.print "hello, world")}
```

(Assuming fennel.lua is somewhere LuaTeX can find, like the .tex file's directory). Calling `tex.print` sends data back to TeX: the macro `\directfennel{(some-code)}` expands to the text that was `tex.print`-ed while running (some-code). A Fennel-LaTeX hello world:
```tex
\documentclass{article}
\def\directfennel#1{%
  \directlua{require("fennel").install().eval("\luaescapestring{#1}")}}
\begin{document}
  \directfennel{(tex.print "hello, world")}
\end{document}
```
TeX expands the parameter of `\directfennel` before sending it to Fennel, which allows passing data from TeX to Lua:
```tex
\def\greet#1{\directfennel{(tex.print "hello, ") (tex.print "#1")}}
\greet{world}
```