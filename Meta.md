# Meta

An object containing pagination information for paginated requests

``` swift
public struct Meta: Codable 
```

## Inheritance

`Codable`

## Properties

### `resultCount`

The number of results in this page

``` swift
public let resultCount: Int
```

### `nextToken`

The pagination token for the next page of results, if any

``` swift
public let nextToken: String?
```

### `previousToken`

The pagination token for the previous page of results, if any

``` swift
public let previousToken: String?
```
