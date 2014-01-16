Add the following snippet to `Settings: User behaviors`.

```clojure
{:+ {
     ...
     :editor.keys.vim.normal {">" [:paredit.grow.right]
                              "<" [:paredit.shrink.right]
                              "cmd-shift-," [:paredit.shrink.left]
                              "cmd-shift-." [:paredit.grow.left]}}}
```