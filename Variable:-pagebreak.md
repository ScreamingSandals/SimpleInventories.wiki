## `pagebreak`
This simply breaks page :)

There are three types of page break:
1. `before` - Breaks page before item, so item will be on next page
1. `after` - Breaks page after item, so next items will be on next page
1. `both` - Breaks before and after item

Yaml:
```yaml
- stack: ...
  pagebreak: after
```

Groovy:
```groovy
item('...') {
  pagebreak 'after'
}
```

Result:

[[images/pagebreak-1.png]]