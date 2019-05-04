## `items`
Items is List of childs (other items). If item has this variable, after click it opens gui with childs!

```yaml
- stack: # ItemStack of item
    ==: org.bukkit.inventory.ItemStack
    ...
  items: # childs
  - stack:
    ==: org.bukkit.inventory.ItemStack
```