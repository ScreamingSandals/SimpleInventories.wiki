# `locate`
This variable can send you on click to category with another id or to `main`.

Yaml:
```yaml
- write: false
  id: test
  items:
  - DIRT
  - STONE
- locate: '$test'
  stack: 'SPONGE'
```

Groovy:
```groovy
hidden('test') {
  item('DIRT')
  item('STONE')
}

item('SPONGE') {
  locate '$test'
}
```