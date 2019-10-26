## `stack`
Stack variable is an item that will be displayed in inventory slot. There are more ways to set this variable:

Using Bukkit's standard ConfigurationSerializer:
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

Using SimpleGuiFormat ShortStack:
```yaml
- stack: APPLE;1;"Armor";"Some lore";"Some lore"
# the format looks like this: material_identificator[;amount[;display name[;lore line[;lore line .. and many lore lines .. ]]]]
# material_identificator could be material_name, legacy_material_name or legacy_id or legacy_id:legacy_data
```

Using SimpleGuiFormat Stack:
```yaml
- stack:
    type: APPLE # this variable is just ShortStack 

    # only type is needed, things below are just optional 
    amount: 1
    display-name: "Armor"
    loc-name: "Localized name"
    custom-model-data: 99
    repair-cost: 2
    ItemFlags:
    - HIDE_ENCHANTS
    Unbreakable: false
    lore:
    - "Some lore"
    - "Some lore"
    enchants:
      LOOT_BONUS_BLOCKS: 3

    # For legacy versions
    damage: 3
    # Or (durability is just alias for damage)
    durability: 3
    
    # If you need to use Bukkit's ItemMeta, you can
    meta:
      ==: ItemMeta
      meta-type: UNSPECIFIC
      display-name: "Armor"
```