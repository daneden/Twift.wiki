# Geo

An object containing details for a location

``` swift
public struct Geo: Codable 
```

## Inheritance

`Codable`

## Properties

### `coordinates`

The location's coordinates

``` swift
public let coordinates: Coordinates?
```

### `placeId`

The location's unique ID

``` swift
public let placeId: String
```

### `type`

The GeoJSON type for this object

``` swift
public let type: GeoJSONType?
```
