## General

### How do I get every object of a given type?

`(object/instances-by-type ::type-of-your-object)`

### How do I delete every object of a given type?

`(map object/destroy! (object/instances-by-type ::type-of-your-object))`

### How do I inspect any html element in Light Table?

Use the `:dev-inspector command. More info [here](https://groups.google.com/forum/#!searchin/light-table-discussion/debugger/light-table-discussion/UuY5YeCxeEU/BUk3Wer7fLIJ)

