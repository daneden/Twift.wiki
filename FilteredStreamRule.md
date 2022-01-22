# FilteredStreamRule

``` swift
public struct FilteredStreamRule: Codable, Identifiable 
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

Unique identifier of this rule. This is returned as a string in order to avoid complications with languages and tools that cannot handle large integers.

``` swift
public let id: ID
```

### `value`

The rule text as submitted when creating the rule.

``` swift
public let value: String
```

### `tag`

The tag label as defined when creating the rule.

``` swift
public let tag: String?
```
