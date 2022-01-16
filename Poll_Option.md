# Poll.Option

A single option in a Tweet poll

``` swift
public struct Option: Codable 
```

## Inheritance

`Codable`

## Properties

### `position`

The (1-based) index of this option as displayed in the poll

``` swift
public let position: Int
```

### `votes`

The number of votes received for this poll option

``` swift
public let votes: Int
```

### `label`

The UTF-8 string label for this poll option

``` swift
public let label: String
```
