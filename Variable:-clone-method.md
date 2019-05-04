## `clone-method`
This sets clone method!

There are three clone methods:
1. `default`, `missing` - This is the default mehod! It clones just missing variables!

   ```yaml
   - id: §hello
     stack:
       ==: org.bukkit.inventory.ItemStack
       v: 1519
       type: APPLE
   - clone-method: default
     clone: §hello
     stack:
       ==: org.bukkit.inventory.ItemStack
       v: 1519
       type: DIRT
     # Final item will be DIRT
   ```
1. `override` - This always clones all variables from parent item!

   ```yaml
   - id: §hello
     stack:
       ==: org.bukkit.inventory.ItemStack
       v: 1519
       type: APPLE
   - clone-method: override
     clone: §hello
     stack: # This will never been used
       ==: org.bukkit.inventory.ItemStack
       v: 1519
       type: DIRT
     # Final item will be APPLE
   ```
1. `increment`, `increment-<method>` - This merges two lists (for example `items:`) and for other variables uses method after dash `increment-missing`, `increment-override`

   ```yaml
   - id: §hello
     stack:
       ==: org.bukkit.inventory.ItemStack
       v: 1519
       type: APPLE
     items:
     - stack: ...
     - stack: ...
   - clone-method: increment
     clone: §hello
     stack: # This will never been used
       ==: org.bukkit.inventory.ItemStack
       v: 1519
       type: DIRT
     # Final item will be DIRT
     items:
     - stack: ...
     - stack: ...
     # Final number of childs will be 4
   ```