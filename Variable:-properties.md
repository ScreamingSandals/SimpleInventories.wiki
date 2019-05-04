## `properties`
Properties is not used by this library but you can use it in your plugin. We recommended to use properties if you want to do some action after click and if you want to modify item in gui, we recommended to use custom variable but it depends on your mind.

```yaml
- stack:
    ==: org.bukkit.inventory.ItemStack
    ...
  properties:
  - name: myProperty
    variable: "Hello World"
  - name: anotherProperty
    variable: "Hello"
    variable2: "World"
```

## How to use it in code:
```java
...

ItemInfo item = /* here you can get item from somewhere, example from event by */ event.getItem();
ItemData data = item.getData();

if (data.hasProperties()) { // Check if properties are exists
  for (Property property : data.getProperties()) {
    /* Here you can do some actions with property */
  }
}
...
```