# Poll.VotingStatus

The voting status for the associated poll

``` swift
public enum VotingStatus: String, RawRepresentable, Codable 
```

## Inheritance

`Codable`, `RawRepresentable`, `String`

## Enumeration Cases

### `closed`

A closed voting status, indicating no more votes can be submitted

``` swift
case closed
```

### `open`

An open voting status, indicating the poll can continue to receive votes until the `endDateTime`

``` swift
case open
```
