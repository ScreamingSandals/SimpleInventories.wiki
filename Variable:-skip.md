## `skip`
This skips number of fields!
If there are `skip: 1` it skips 1 field after previous item, so this field will be empty

Yaml:
```yaml
- stack: ...
  skip: 3
```

Groovy:
```groovy
item('...') {
  skip(3)
}
```

Result:

[[images/skip-1.png]]