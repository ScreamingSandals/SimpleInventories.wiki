# `write`
If write is false, then this item won't be rendered. You can use it for example for hidden guis.
```yaml
- write: false
  type: STONE # you never see this
  id: myContainer
  items: # you can open this with locate variable
  - STONE
```