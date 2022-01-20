# Tweet.Expansions

Available fields that can be expanded on Tweet objects

``` swift
public enum Expansions: Expansion 
```

## Inheritance

[`Expansion`](./Expansion)

## Enumeration Cases

### `pollIds`

``` swift
case pollIds(pollFields: Set<Poll.Field> = [])
```

### `mediaKeys`

``` swift
case mediaKeys(mediaFields: Set<Media.Field> = [])
```

### `authorId`

``` swift
case authorId(userFields: Set<User.Field> = [])
```

### `mentionedUsernames`

``` swift
case mentionedUsernames(userFields: Set<User.Field> = [])
```

### `geoPlaceId`

``` swift
case geoPlaceId(placeFields: Set<Place.Field> = [])
```

### `inReplyToUserId`

``` swift
case inReplyToUserId(userFields: Set<User.Field> = [])
```

### `referencedTweetsId`

``` swift
case referencedTweetsId
```

### `referencedTweetsAuthorId`

``` swift
case referencedTweetsAuthorId(userFields: Set<User.Field> = [])
```
