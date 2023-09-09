You can write Fennel code in any editor, but some editors make it more
comfortable than others. Most people find support for syntax
highlighting, automatic indentation, and delimiter matching
convenient, as working without these features can feel tedious.

Other editors support advanced features like an integrated REPL, live
reloading while you edit the program, documentation lookups, and
jumping to source definitions.

If your favorite editor isn't listed here, that's OK; stick with what
you're most comfortable with.  You can usually get decent results by telling
your editor to treat Fennel files as if they were Clojure or Scheme
files.

These are all 3rd-party projects; mentions here are not endorsements.

## Built-in support

* [TIC-80](https://tic80.com)
* [Vis](https://github.com/martanne/vis) (colors only)
* [Textadept](https://github.com/orbitalquark/textadept) (colors only)
* [SciTE](https://scintilla.org/) and other editors using scintilla
  * Including [ZeroBrane Studio](https://studio.zerobrane.com/) (currently only when running from git)
* [Kakoune](http://kakoune.org/)

## External support

* [Emacs: fennel-mode](https://git.sr.ht/~technomancy/fennel-mode) (basically all the features)
* [Vim: fennel.vim](https://github.com/jaawerth/fennel.vim) (colors and indentation) - maintained fork of [bakpakin/fennel.vim](https://github.com/bakpakin/fennel.vim)
* [NeoVim: conjure](https://conjure.fun/) (repl support, supplements fennel.vim)
* [Visual Studio Code: vsc-fennel](https://github.com/kongeor/vsc-fennel) (colors only)
* [Visual Studio Code: vscode-fennel-ls](https://codeberg.org/adjuvant/vscode-fennel-ls) (static analysis)
* [Vis: vis-parkour](https://repo.or.cz/vis-parkour) (structured editing, autoindent, basic REPL)
* [Textadept: ta-parkour](https://repo.or.cz/ta-parkour) (structured editing, autoindent, basic REPL)
* [Howl: howl-parkour](https://repo.or.cz/howl-parkour) (structured editing, autoindent, basic REPL)
* [Lite: lite-plugins](https://github.com/rxi/lite-plugins) (colors only)
* [Lite-XL: lite-xl-plugins, lite-xl-lsp](https://github.com/lite-xl/lite-xl) (most things, try [this fork][1] for preconfigured Fennel support)
* [Sublime Text: Fennel](https://github.com/gbaptista/sublime-text-fennel) (colors and completions)

If your text editor supports the [Language Server Protocol](https://langserver.org/) then
you can use [fennel-ls](https://git.sr.ht/~xerool/fennel-ls) to get
access to a number of useful static analysis features.

## Extending editors with Fennel

* NeoVim: [hotpot](https://github.com/rktjmp/hotpot.nvim), [tangerine](https://github.com/udayvir-singh/tangerine.nvim) or [aniseed](https://github.com/Olical/aniseed)
* [Kakoune: luar](https://github.com/gustavo-hms/luar)

[1]: https://github.com/technomancy/lite-xl
