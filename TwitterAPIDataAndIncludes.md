# TwitterAPIDataAndIncludes

``` swift
public struct TwitterAPIDataAndIncludes<Resource: Codable, Includes: Codable>: Codable 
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

### `errors`

``` swift
public let errors: [TwitterAPIError]?
```
