# User.URLEntityDetails

Contains details about text that has a special meaning in the user's description

``` swift
public struct URLEntityDetails: EntityObject 
```

## Inheritance

[`EntityObject`](./EntityObject)

## Properties

### `start`

The start index for this entity in its containing string

``` swift
public let start: Int
```

### `end`

The end index for this entity in its containing string

``` swift
public let end: Int
```

### `url`

The UTF-8 text for the url entity

``` swift
public let url: String?
```

### `expandedUrl`

The expanded URL, if any

``` swift
public let expandedUrl: URL?
```

### `displayUrl`

The UTF-8 display string for the url entity

``` swift
public let displayUrl: String?
```
