# Place.Fields

Additional fields that can be requested for Place objects

``` swift
enum Fields: String, Codable, CaseIterable, Field 
```

## Inheritance

`CaseIterable`, `Codable`, [`Field`](./Field), `String`

## Enumeration Cases

### `geo`

``` swift
case geo
```

### `name`

``` swift
case name
```

### `placeType`

``` swift
case placeType = "place_type"
```

### `country`

``` swift
case country
```

### `countryCode`

``` swift
case countryCode = "country_code"
```

### `containedWithin`

``` swift
case containedWithin = "contained_within"
```

## Properties

### `parameterName`

``` swift
static let parameterName = "place.fields"
```
