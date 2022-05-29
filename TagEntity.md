# TagEntity

A tag entity (such as a hashtag or cashtag) found in a string, with indices in its parent string

``` swift
public struct TagEntity: EntityObject 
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

### `tag`

The UTF-8 text of the tag itself

``` swift
public let tag: String
```
