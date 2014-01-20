Add the following to `Settings: User behaviors`.

```clojure
{:- {
     ...
     :app [:lt.objs.menu/create-menu
           :lt.objs.menu/set-menu]
     :window [:lt.objs.menu/set-menu]}}
```


