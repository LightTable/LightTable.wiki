## How can I configure my proxy?
There is [an issue](https://github.com/LightTable/LightTable/issues/1094) about that

## How do I set the default Clojure version when running Instarepl outside of the context of a Clojure project?

Update ./lighttable/project.clj by adding/changing :dependencies \[\[org.clojure/clojure "x.x.x" ]] where x.x.x is of course the Clojure version you want to use by default in your Instarepl sessions whenever LightTable doesn't run in the context of a Clojure project (i.e. double clicking on a shortcut on the desktop to run LightTable).

## How do I connect to an external lein repl?

1. Add `lein-light-nrepl` as a dependency to your project (See [Connect to an nREPL server? section](http://docs.lighttable.com/#how) in the official docs for more).
2. Start your lein repl:

  ```
  $ lein repl :headless
  nREPL server started on port 59305 on host 127.0.0.1
  ```
3. Using the command bar, execute the command `Connect: Add Connection`. Select the `Clojure (remote nREPL)` connection and specify the port from your repl session. For the above example this would be `localhost:59305`.

## How do I load custom javascript files on startup?

Add a `lt.objs.plugins/load-js` behavior to your `user.behaviors` to load javascript files. For example:

```clojurescript
:app [(:lt.objs.plugins/load-js ["/Users/me/full/path/to/my.js"])]
```

## How do I define a custom file type?

Add a `:lt.objs.files/file-types` behavior to your `user.behaviors`. For example, to define a filetype `.foo`:

```clojurescript
:files [(:lt.objs.files/file-types [{:name "foo" :exts [:foo] :mime "text/x-foo" :tags [:editor.foo]}] )]
```

## How do I prevent LightTable from automatically filling in the pair to `([{"`?

Add the following to your user.keymap:

```clojurescript
 :- {:editor.keys.normal {"\"" [(:editor.repeat-pair "\"")]
                          "(" [(:editor.open-pair "(")]
                          ")" [(:editor.close-pair ")")]
                          "[" [(:editor.open-pair "[")]
                          "{" [(:editor.open-pair "{")]
                          "]" [(:editor.close-pair "]")]
                          "}" [(:editor.close-pair "}")]
                          "backspace" [:editor.backspace-pair
                                       :editor.backspace-indent]}}
```

## How do I load custom css at startup?

Put your css in a file and insert the `:lt.objs.plugins/load-css` into your user.behaviors:

```clojurescript
...
{:app [ ...
       (:lt.objs.plugins/load-css "/full/path/to/my.css")]}
```


## How do I load custom js at startup?

Put your css in a file and insert the `:lt.objs.plugins/load-js` into your user.behaviors:

```clojurescript
...
{:app [ ...
       (:lt.objs.plugins/load-js "/full/path/to/my.js" true)]}
```
