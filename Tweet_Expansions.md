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
case pollIds(pollFields: Set<Poll.Fields> = [])
```

### `mediaKeys`

``` swift
case mediaKeys(mediaFields: Set<Media.Fields> = [])
```

### `authorId`

``` swift
case authorId(userFields: Set<User.Fields> = [])
```

### `mentionedUsernames`

``` swift
case mentionedUsernames(userFields: Set<User.Fields> = [])
```

### `geoPlaceId`

``` swift
case geoPlaceId(placeFields: Set<Place.Fields> = [])
```

### `inReplyToUserId`

``` swift
case inReplyToUserId(userFields: Set<User.Fields> = [])
```

### `referencedTweetsId`

``` swift
case referencedTweetsId
```

### `referencedTweetsAuthorId`

``` swift
case referencedTweetsAuthorId(userFields: Set<User.Fields> = [])
```
