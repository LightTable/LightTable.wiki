## How can I configure my proxy?
There is [an issue](https://github.com/LightTable/LightTable/issues/1094) about that

## How do I set the default Clojure version when running Instarepl outside of the context of a Clojure project?

Update ./lighttable/project.clj by adding/changing :dependencies \[\[org.clojure/clojure "x.x.x" ]] where x.x.x is of course the Clojure version you want to use by default in your Instarepl sessions whenever LightTable doesn't run in the context of a Clojure project (i.e. double clicking on a shortcut on the desktop to run LightTable).