# User.DescriptionEntity

A structure containing entities found in a user's profile description

``` swift
public struct DescriptionEntity: Codable 
```

## Inheritance

`Codable`

## Properties

### `urls`

URL entities found in a user's profile description

``` swift
public let urls: [URLEntityDetails]?
```

### `hashtags`

Hashtag entities found in a user's profile description

``` swift
public let hashtags: [TagEntity]?
```

### `mentions`

@mention entities found in a user's profile description

``` swift
public let mentions: [MentionEntity]?
```

### `cashtags`

$cashtag entities found in a user's profile description

``` swift
public let cashtags: [TagEntity]?
```
