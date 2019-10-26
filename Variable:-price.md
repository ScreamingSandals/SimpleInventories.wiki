# `price`
Variable price is one of generic shop variables. `price` determines count of `price-type` and there are more formats:

Just price:
```yaml
- stack:
    ==: org.bukkit.inventory.ItemStack
    ...
  price: 5 # <---
  price-type: bronze
```

With price-type using seperator `of`:
```yaml
- stack:
    ==: org.bukkit.inventory.ItemStack
    ...
  price: 5 of bronze
```

With price-type without separator (price-type can't start with `of` and parsing could be slower):
```yaml
- stack:
    ==: org.bukkit.inventory.ItemStack
    ...
  price: 5 bronze
```
