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

Unique identifier of the expanded poll.

``` swift
public let id: ID
```

### `options`

Contains objects describing each choice in the referenced poll.

``` swift
public let options: [Option]
```

### `durationMinutes`

Specifies the total duration of this poll.

``` swift
public let durationMinutes: Int?
```

### `endDatetime`

Specifies the end date and time for this poll.

``` swift
public let endDatetime: Date?
```

### `votingStatus`

Indicates if this poll is still active and can receive votes, or if the voting is now closed.

``` swift
public let votingStatus: VotingStatus?
```
