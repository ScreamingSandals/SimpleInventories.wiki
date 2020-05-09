## `items`
Items is List of childs (other items). If item has this variable, after click it opens gui with childs!

Yaml:
```yaml
- stack: ...
  items: # childs
  - ...
  - ...
  - ...
```

Groovy:
```groovy
category('...') {
  item('...')
  item('...')
  item('...')
  item('...')
  item('...')
}
```