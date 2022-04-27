# TwitterAPIError

An error returned from the Twitter API

``` swift
public struct TwitterAPIError: Codable, Hashable 
```

## Inheritance

`Codable`, `Hashable`, `LocalizedError`

## Properties

### `title`

The summary of the encountered error

``` swift
public let title: String
```

### `detail`

The details for the encountered error

``` swift
public let detail: String
```

### `type`

A URL for developers to learn more about the kind of encountered error

``` swift
public let type: URL
```

### `resourceId`

The unique ID for the resource (if any) where the error originated

``` swift
public let resourceId: String?
```

### `resourceType`

The resource type for the resource (if any) where the error originated

``` swift
public let resourceType: String?
```

### `errors`

``` swift
public let errors: [ErrorDetail]?
```

### `errorDescription`

The human-readable description for the error

``` swift
public var errorDescription: String? 
```
