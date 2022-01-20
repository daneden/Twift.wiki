# Place

The place tagged in a Tweet is not a primary object on any endpoint, but can be found and expanded in the Tweet resource.

``` swift
public struct Place: Codable, Identifiable 
```

## Inheritance

`Codable`, [`Fielded`](./Fielded), `Identifiable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = String
```

### `Field`

``` swift
public typealias Field = PartialKeyPath<Self>
```

## Properties

### `id`

The unique identifier of the expanded place, if this is a point of interest tagged in the Tweet.

``` swift
public let id: ID
```

### `fullName`

A longer-form detailed place name.

``` swift
public let fullName: String
```

### `containedWithin`

Returns the identifiers of known places that contain the referenced place.

``` swift
public let containedWithin: [Place.ID]?
```

### `country`

The full-length name of the country this place belongs to.

``` swift
public let country: String?
```

### `countryCode`

The ISO Alpha-2 country code this place belongs to.

``` swift
public let countryCode: String?
```

### `geo`

Contains place details in GeoJSON format.

``` swift
public let geo: GeoJSON?
```

### `name`

The short name of this place.

``` swift
public let name: String?
```

### `placeType`

Specified the particular type of information represented by this place information, such as a city name, or a point of interest.

``` swift
public let placeType: String?
```
