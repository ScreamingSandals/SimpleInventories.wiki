# `insert`
This variable inserts contents of items variable into another item or items.
```yaml
# Example
- insert: main
  items:
  - STONE
  - DIRT

- type: LIME_WOOL
  id: myMenu

# Example 2
- insert: 
  - main
  - $myMenu # it will be inserted to current end of this category
  - $myBlock # it will be inserted to start of this category on its initialization
  items:
  - STONE
  - DIRT

- type: GLOWSTONE
  id: myBlock
```