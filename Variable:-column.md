## `column`
This sets item's column!

There are 9 colums (3 with name)
* `0`, `left`, `first`
* `1`
* `2`
* `3`
* `4`, `center`, `middle`
* `5`
* `6`
* `7`
* `8`, `right`, `last`

Yaml:
```yaml
- stack: ...
  column: 1
```

Groovy:
```groovy
item('...') {
  column(1)
}
```

Result:

[[images/column-1.png]]