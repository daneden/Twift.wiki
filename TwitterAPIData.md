# TwitterAPIData

The response object from the Twitter API containing the requested object(s) in the `data` property

``` swift
public struct TwitterAPIData<Resource: Codable>: Codable 
```

## Inheritance

`Codable`

## Properties

### `data`

The requested object(s)

``` swift
public let data: Resource
```

### `errors`

Any errors associated with the request

``` swift
public let errors: [TwitterAPIError]?
```
