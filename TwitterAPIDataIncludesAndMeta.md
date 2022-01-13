# TwitterAPIDataIncludesAndMeta

``` swift
public struct TwitterAPIDataIncludesAndMeta<Resource: Codable, Includes: Codable, Meta: Codable>: Codable 
```

## Inheritance

`Codable`

## Properties

### `data`

``` swift
public let data: Resource
```

### `includes`

``` swift
public let includes: Includes?
```

### `meta`

``` swift
public let meta: Meta?
```

### `errors`

``` swift
public let errors: [TwitterAPIError]?
```
