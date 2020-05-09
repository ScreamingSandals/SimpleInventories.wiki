# `write`
If write is false, then this item won't be rendered. You can use it for example for hidden guis. Also look to [`locate`](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable%3A-locate)

Yaml:
```yaml
- write: false
  stack: STONE # you never see this
  id: myContainer
  items: # you can open this with locate variable
  - STONE
```

Groovy:
Because these variable is not needed with true (that's default), only with false, we have special structure for this in Groovy.
```groovy
hidden('myContainer') /* <-- This is an id*/ {
  /* Here can be just items */
  item('STONE')
}
```