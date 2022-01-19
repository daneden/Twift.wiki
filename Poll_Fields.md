# Poll.Fields

Additional fields that can be requested on Poll objects

``` swift
public enum Fields: String, Codable, CaseIterable, Field 
```

## Inheritance

`CaseIterable`, `Codable`, [`Field`](./Field), `String`

## Enumeration Cases

### `durationMinutes`

``` swift
case durationMinutes = "duration_minutes"
```

### `endDatetime`

``` swift
case endDatetime = "end_datetime"
```

### `votingStatus`

``` swift
case votingStatus = "voting_status"
```
