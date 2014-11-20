## Essential ClojureScript

LightTable is written in [ClojureScript](http://clojure.org/clojurescript).

First check out [David Nolen's tutorial](https://github.com/swannodette/lt-cljs-tutorial).

For more about ClojureScript, [read its wiki](https://github.com/clojure/clojurescript/wiki).

## Internals

* Introduction to BOT: [The IDE as a value](http://www.chris-granger.com/2013/01/24/the-ide-as-data/)
* Official [README](https://github.com/LightTable/LightTable/blob/master/README.md)
* Helpful LT [discussion topic](https://groups.google.com/forum/#!topic/light-table-discussion/T3DhzWhabok).
* [Getting Started Programming Light Table](http://devblog.reverb.com/post/85325435561/getting-started-programming-light-table) by Joshua Emmons

## Creating a plugin

* Lein template: https://github.com/mdhaney/lt-plugin-template
* Quick Start: http://youtu.be/j91Li9kL0t8 See [Notes](#notes) for updated paths 
* Jakub Arnold [plugin creating tutorial](http://blog.jakubarnold.cz/2014/01/13/light-table-plugin-tutorial.html).
* Developing a Groovy Light Table client ([1](http://codewader.blogspot.no/2014/02/a-groovy-light-table-client-step-1.html), [2](http://codewader.blogspot.no/2014/02/a-groovy-light-table-client-step-2.html), [3](http://codewader.blogspot.no/2014/05/a-groovy-light-table-client-step-3.html) [4](http://codewader.blogspot.no/2014/05/a-groovy-light-table-client-step-4.html)) by Magnus Rundberget

## How do I ...
* [[Developer FAQ]]
* [communicate with a background process](https://github.com/mads379/lt-ocaml/tree/ehco-server-example)
* [build eval for a language](https://groups.google.com/d/msg/light-table-discussion/Dg0ldzLx4F4/AYNiYCLwhlwJ)

## Notes 
From version 0.6.0 the `~/.lighttable/plugins` path shown in http://youtu.be/j91Li9kL0t8 is no longer valid, editors are now backed by first class documents. Right paths for local plugins:
* mac: ~/Library/Application Support/LightTable/plugins
* linux: ~/.config/LightTable/plugins
* windows: %APPDATALOCAL%/LightTable/plugins

Due to Issue [1042](https://github.com/LightTable/LightTable/issues/1042) the `App: Reload behaviors` command will not reload the plugin source. To pick up changes either use interactive eval or restart Light Table.