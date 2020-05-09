## `clone`
This property can clone another item variables to your item!

There are three types:
1. `previous` - This clones previous item.
1. `$id` - This clones item with id. Item with id must be created before this!
1. `cosmetic` - This clones cosmetic itemstack. This ItemStack is parameter for StaticGuiCreator.

Yaml:
```yaml
- stack:
    ==: org.bukkit.inventory.ItemStack
    ...
- clone: previous
  items:
  - ...
```
You can also clone cosmetic with this short format:
```yaml
...
- STONE
- cosmetic # <---
- STONE
...
```

Groovy:
```groovy
...
item('STONE')
itemClone('previous') {
  /* items */
}
cosmetic()
item('STONE')
...
```