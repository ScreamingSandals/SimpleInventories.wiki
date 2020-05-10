## `linebreak`
This simply breaks line :)

There are three types of line break:
1. `before` - Breaks line before item, so item will be on next line
1. `after` - Breaks line after item, so next items will be on next line
1. `both` - Breaks before and after item

Yaml:
```yaml
- stack: ...
  linebreak: before
```

Groovy:
```groovy
item('...') {
  linebreak 'before'
}
```

Result:

[[images/linebreak-1.png]]