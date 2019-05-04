## `stack`
Stack property is just any Bukkit's ItemStack

```yaml
- stack:
    ==: org.bukkit.inventory.ItemStack # Important line!!
    v: 1519 # version of ItemStack (1519 = 1.13, 1952 = 1.14, on legacy versions don't use this variable)
    type: APPLE # Material of ItemStack
    amount: 1 # Amount of ItemStack
    meta: # Optional
      ==: ItemMeta # Important line if you want to use ItemMeta
      meta-type: UNSPECIFIC # Important line
      display-name: "Armor" # Optional: display name of item
      ... # and other ItemMeta settings
```
