# Place

``` swift
public struct Place: Codable, Identifiable 
```

## Inheritance

`Codable`, `Identifiable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = String
```

## Properties

### `id`

``` swift
public let id: ID
```

### `fullName`

``` swift
public let fullName: String
```

### `containedWithin`

``` swift
public let containedWithin: [Place.ID]?
```

### `country`

``` swift
public let country: String?
```

### `countryCode`

``` swift
public let countryCode: String?
```

### `geo`

``` swift
public let geo: GeoJSON?
```

### `name`

``` swift
public let name: String?
```

### `placeType`

``` swift
public let placeType: String?
```
