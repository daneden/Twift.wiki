# Media

``` swift
public struct Media: Codable, Identifiable 
```

## Inheritance

`Codable`, [`Fielded`](./Fielded), `Identifiable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = String
```

## Properties

### `mediaKey`

``` swift
public let mediaKey: ID
```

### `id`

``` swift
public var id: ID 
```

### `type`

``` swift
public let type: MediaType
```

### `durationMs`

``` swift
public let durationMs: Int?
```

### `height`

``` swift
public let height: Int?
```

### `nonPublicMetrics`

``` swift
public let nonPublicMetrics: Metrics?
```

### `organicMetrics`

``` swift
public let organicMetrics: Metrics?
```

### `promotedMetrics`

``` swift
public let promotedMetrics: Metrics?
```

### `publicMetrics`

``` swift
public let publicMetrics: PublicMetrics?
```

### `width`

``` swift
public let width: Int?
```

### `altText`

``` swift
public let altText: String?
```

### `previewImageUrl`

``` swift
public let previewImageUrl: URL?
```

### `url`

``` swift
public let url: URL?
```
