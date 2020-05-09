# `price-type`
Price-type is part of generic shop variables and determines currency.

Yaml:
```yaml
- stack: ...
  price: 5
  price-type: bronze # <---
```

Groovy:
```groovy
item('...') {
  price '5'
  priceType 'bronze' // <---
}
```