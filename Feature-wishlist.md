Originally compiled from [this discussion](https://groups.google.com/forum/#!msg/light-table-discussion/ua7quu0v2s4/wqXd5KuVVsAJ).

Most desired features may be implemented as [LightTable plugins](https://github.com/LightTable/LightTable#plugins). Although some facilities require LT's core modification or adding hook into LT's core.

## General

  * shell/console plugin <[discussion](https://groups.google.com/d/msg/light-table-discussion/HWYf0rXdulE/nnUujqP5n0sJ)>
  * inline editing functionality similar to Brackets http://brackets.io/
  * Remote browsing/editing over SSH (like *Emacs* tramp)
  * A SQL plugin for interacting with databases
  * JsLint and JsMin <[discussion](https://groups.google.com/forum/#!topic/light-table-discussion/oUiGIRobjLI)> (why not [JSHint](https://github.com/LightTable/JSHint)?)
  * MDN definition lookup (general documentation lookup plugin?)
  * Theme editor
  * Checkers/hinters for supported languages. Something like [flycheck](https://github.com/flycheck/flycheck)? General linting plugin with hooks in language modes?
  * Macros (the ability to store the sequence of keystrokes, replay it and, may be, save it as ClojureScript code)
  * Bookmark facility (the ability to bookmark a line in a file and save it in a workspace)
  * Merge mode (merging/diffing files inside LT)
  * [Editorconfig](http://editorconfig.org/) plugin
  * [Rectangles](http://www.gnu.org/software/emacs/manual/html_node/emacs/Rectangles.html)
  * Plugin for [fossil](http://www.fossil-scm.org/index.html/doc/tip/www/fossil-v-git.wiki)
  * Print a given tab
  * [Scrollbar search highlighter](https://github.com/LightTable/LightTable/issues/1575)
  * Ability to cut-and-paste an Instarepl session (code + results) to a text file

## Done

* Keyboard based directory browser (like dired in *Emacs* and/or Vim's NERDtree)
* Paredit-like functionality for supported languages (select syntax form, expand selecton)
* [Git plugin](https://github.com/LightTable/LightTable/wiki/Git-Plugin-design) (like [magit](https://github.com/magit/magit)?). <[discussion](https://groups.google.com/d/msg/light-table-discussion/ua7quu0v2s4/Qt_6ceHi5nYJ)>
  * Reuse some code from [ungit project](https://github.com/FredrikNoren/ungit)?

## Inspired by

All of us came to LightTable from some other environment. Let's describe its killer features you can't live without so someone consider porting it to LT.

### Emacs
  * A [kill ring](http://www.gnu.org/software/emacs/manual/html_node/emacs/Kill-Ring.html)/[mark ring](http://www.gnu.org/software/emacs/manual/html_node/emacs/Mark-Ring.html).
  * [Orgmode](http://orgmode.org/) - see [sacha](https://github.com/cldwalker/sacha)

### Vim
### SublimeText
  * minimap sidebar [closed bug report](https://github.com/LightTable/LightTable/issues/781)
  * multiple cursors / column edit / ctrl-d to select text matching selection, etc
    * Relevant: the [next major release of CodeMirror](http://codemirror.net/4/doc/upgrade_v4.html) will have multiple-selection support.
  * Go to definition anywhere in project with fuzzy complete

### Jetbrains/Eclipse/Netbeans, etc
  * Find usages (IntelliJ)
  * Jump to source definition (including for libs and core)
  * recently open files panel

## Language plugins

  * <del>Ruby</del> <ins>[work in progress](https://github.com/LightTable/LightTable/wiki#plugins)</ins>
  * <del>Haskell</del> <ins>[work in progress](https://github.com/LightTable/LightTable/wiki#plugins)</ins>
  * F#
  * C#
  * R: someone interested in this?
  * Lua: same as above?
  * CoffeeScript
  * C/C++ <[discussion](https://groups.google.com/forum/#!msg/light-table-discussion/IZWv-84NU6g/tWyQtCRVAMkJ)>
  * Java
  * <del>PHP</del> <ins>[work in progress](https://github.com/LightTable/LightTable/wiki#plugins)</ins>
  * TypeScript
