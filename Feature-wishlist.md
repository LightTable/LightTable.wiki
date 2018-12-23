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
  * Print a given tab to a printer
  * [Scrollbar search highlighter](https://github.com/LightTable/LightTable/issues/1575)
  * Ability to cut-and-paste an Instarepl session (code + results) to a text file
  * Beautify code (see issue [#617](https://github.com/LightTable/LightTable/issues/617))
  * Code bubbles / function view
  * Recover unsaved Instarepl sessions
  * [Semantic highlighting](https://web.archive.org/web/20151008061015/http://brooks.io/syntax-highlight)
  * Extend/shrink selection by semantic units like [expand-region](http://emacsrocks.com/e09.html)
  * Autoformat/beautify code ([issue](https://github.com/LightTable/LightTable/issues/617), see [ClangFormat](http://clang.llvm.org/docs/ClangFormat.html), [universalindent](http://universalindent.sourceforge.net/features.php), sublime code formatter)
  * Keyboard macros as supported by both [vim](http://vim.wikia.com/wiki/Macros) and [emacs](http://www.emacswiki.org/emacs/KeyboardMacros#keyboard_macro).
  * Visualize recursive processes – see [this issue](https://github.com/LightTable/LightTable/issues/31)
  * Ubuntu Unity command integration – see [this issue](https://github.com/LightTable/LightTable/issues/558)
  * Detect file type from shebang line (`#!`) – see [this issue](https://github.com/LightTable/LightTable/issues/1079)
  * Handle file encodings – see [this issue](https://github.com/LightTable/LightTable/issues/2013)
  * Built-in workspace keyboard navigation (consider also modeling on Emacs `dired`): https://github.com/bfabry/workspace-nav/issues/7 
  * jsx support (syntax highlighting and error checking, for example) [per the data-flow js framework hosted at Facebook, React](http://facebook.github.io/react/docs/jsx-in-depth.html)
  * If there is a highlighted region of text, do operations within only that region (along the lines that Emacs does). This is very useful for search-and-replace within a given code block (conditional) or code scope (function).
  * Command for jumping to previous/last-active tab [see #460](https://github.com/LightTable/LightTable/issues/460)
  * Navigate and interact via keyboard for all the things (e.g. connections); see [#1106](https://github.com/LightTable/LightTable/issues/1106)
  * List commands in command bar by category; see [this issue](https://github.com/LightTable/LightTable/issues/2083)
  * Font settings per editor (file type) - see [this issue](https://github.com/LightTable/LightTable/issues/1460)
  * light skin - see [this issue](https://github.com/LightTable/LightTable/issues/1403)
  * Disable autocompletion for numbers and inside comments – see [this issue](https://github.com/LightTable/LightTable/issues/1064)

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
  * [occur](https://www.gnu.org/software/emacs/manual/html_node/emacs/Other-Repeating-Search.html)

### Vim
  * A plug-in to move around at lightning fast. [EasyMotion](https://github.com/easymotion/vim-easymotion)

### SublimeText
  * minimap sidebar [closed bug report](https://github.com/LightTable/LightTable/issues/781)
  * ctrl-d to select text matching selection with multiple cursors (only thing I miss)
  * Go to definition anywhere in project with fuzzy complete
  * Saved state (When you open LightTable every tab, tabset, and even cursor position will be like it was the last time you used it)

### Jetbrains/Eclipse/Netbeans, etc
  * Find usages (IntelliJ)
  * Jump to source definition (including for libs and core)
  * recently open files panel
  * Smart renaming of function, variables etc. (replaces all occurrences intelligently, not just string-replace)
  * Support for namespaces (phpStorm; can resolve class-names relative to the current namespace)
  * Support for phpdoc-annotations (phpStorm; so that the editor knows which kind of object a certain variable is, can show autocompletes, ..)

## Language plugins

  * C#
  * R: someone interested in this?
  * Lua: same as above?       + löve2D rendering context and [live coding](http://studio.zerobrane.com/)
  * C/C++ <[discussion](https://groups.google.com/forum/#!msg/light-table-discussion/IZWv-84NU6g/tWyQtCRVAMkJ)>
  * Java
  * TypeScript
  * Fortran
  * Meteor
  * Puppet