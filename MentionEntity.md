# MentionEntity

An @username mention entity found in a string, with indices in its parent string

``` swift
public struct MentionEntity: EntityObject 
```

## Inheritance

[`EntityObject`](./EntityObject)

## Properties

### `start`

The start index for this entity

``` swift
public let start: Int
```

### `end`

The end index for this entity

``` swift
public let end: Int
```

### `username`

The UTF-8 text of the mentioned username

``` swift
public let username: String
```
