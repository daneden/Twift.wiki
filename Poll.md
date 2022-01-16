# Poll

``` swift
public struct Poll: Codable, Identifiable 
```

## Inheritance

`Codable`, [`Fielded`](./Fielded), `Identifiable`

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

### `options`

``` swift
public let options: [Option]
```

### `durationMinutes`

``` swift
public let durationMinutes: Int?
```

### `endDatetime`

``` swift
public let endDatetime: Date?
```

### `votingStatus`

``` swift
public let votingStatus: VotingStatus?
```
