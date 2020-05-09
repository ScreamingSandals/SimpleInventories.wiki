# `price`
Variable price is one of generic shop variables. `price` determines count of `price-type` and there are more formats:

Yaml:

Just price:
```yaml
- stack: ...
  price: 5 # <---
  price-type: bronze
```

With price-type using seperator `of`:
```yaml
- stack: ...
  price: 5 of bronze
```

With price-type without separator (price-type can't start with `of` and parsing could be slower):
```yaml
- stack: ...
  price: 5 bronze
```

Groovy:

Just price:
```groovy
item('...') {
  price '5' // <---
  priceType 'bronze'
}
```

With price-type using seperator `of`:
```groovy
item('...') {
  price '5 of bronze'
}
```

With price-type without separator (price-type can't start with `of` and parsing could be slower):
```groovy
item('...') {
  price '5 bronze'
}
```
