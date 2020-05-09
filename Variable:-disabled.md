# `disabled`
If this variable is true item interactions will be disabled.

Yaml:
```yaml
- stack: some_item_definition
  items: # because disabled is true, you can't open it
  - STONE
  disabled: true
```

Groovy:
```groovy
item('some_item_definition') {
  disabled(true)

  item('STONE') // because disabled is true, you can't open it
}
```