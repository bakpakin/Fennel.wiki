To create and use your own lib/my-module.fnl:

~~~sh
$ cd my-project
$ tree
.
├── lib
│   └── my-module.fnl
└── my-program.fnl
~~~

In lib/my-module.fnl:

~~~clojure
(fn say-hi [s]
  (print (.. "Hi, " s "!")))

(fn add-em [a b]
  (+ a b))

;; This table is returned when you `require` the module.
{: say-hi
 : add-em }
~~~

In my-program.fnl:

~~~clojure
#!/usr/bin/env fennel

(local fennel (require :fennel))
(table.insert package.searchers fennel.searcher)
(local my-m (require :lib.my-module))

(my-m.say-hi "Module")

(print (my-m.add-em 1 3))
~~~

(**Note:** if using Lua 5.1 or older, use `package.loaders` instead of
`package.searchers`.)

Make your program executable: `chmod +x my-program.fnl`, and run it:

~~~sh
$ ./my-program.fnl 
Hi, Module!
4
~~~

For more info on modules, see [the modules section of the
tutorial](https://fennel-lang.org/tutorial#modules-and-multiple-files).
