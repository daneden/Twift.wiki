# TwitterAPIDataAndIncludes

A response object from the Twitter API containing the requested object(s) in the `data` property, and expansions in the `includes` property

``` swift
public struct TwitterAPIDataAndIncludes<Resource: Codable, Includes: Codable>: Codable 
```

## Inheritance

`Codable`

## Properties

### `data`

The requested object(s)

``` swift
public let data: Resource
```

### `includes`

Any requested expansions

``` swift
public let includes: Includes?
```

### `errors`

Any errors associated with the request

``` swift
public let errors: [TwitterAPIError]?
```
