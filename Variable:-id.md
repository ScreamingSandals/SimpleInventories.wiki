## `id`
This marks your item with id for future clones or adjustments!

Yaml:
```yaml
- id: "myBestItem" 
  ...
```

Groovy:
```groovy
item('...') {
  id 'myBestItem'
}
/* ... */
```

Then you will have to use ids on other places with $ prefix: `$myBestItem`