## `absolute`
This sets absolute position!

If you set `absolute: 0` it will be on first page, first row and first column!

### We recommended to use relative position variables such as `skip`, `linebreak`, `pagebreak`, `column` etc.

Yaml:
```yaml
- stack: ...
  absolute: 3
```

Groovy:
```groovy
item('...') {
  absolute(3)
}
```