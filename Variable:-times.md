# `times`
This variable repeats the rendering of the item.

Yaml:
```yaml
- stack: STONE
  times: 9 # you will see line filled with stone (9 slots will be filled)
``` 
You can also use shorter format:
```yaml
- cosmetic repeat 5
- STONE repeat 6
- DIRT for 1 of bronze repeat 4
```

Groovy:
```groovy
item('stone') {
  times(9) // you will see line filled with stone (9 slots will be filled)
}
``` 
You can also use shorter format:
```groovy
item('STONE repeat 6')
item('DIRT for 1 of bronze repeat 4')
```