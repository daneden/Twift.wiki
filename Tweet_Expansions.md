# Tweet.Expansions

Available fields that can be expanded on Tweet objects

``` swift
public enum Expansions: Expansion 
```

## Inheritance

[`Expansion`](./Expansion)

## Enumeration Cases

### `pollIds`

Expands associated Poll objects

``` swift
case pollIds(pollFields: Set<Poll.Field> = [])
```

### `mediaKeys`

Expands associated Media objects

``` swift
case mediaKeys(mediaFields: Set<Media.Field> = [])
```

### `authorId`

Expands the User object of the Tweet author

``` swift
case authorId(userFields: Set<User.Field> = [])
```

### `mentionedUsernames`

Expands the User objects of any mentioned users

``` swift
case mentionedUsernames(userFields: Set<User.Field> = [])
```

### `geoPlaceId`

Expands the Place details of any tagged place

``` swift
case geoPlaceId(placeFields: Set<Place.Field> = [])
```

### `inReplyToUserId`

Expands the User object of the author of the tweet this tweet is replying to

``` swift
case inReplyToUserId(userFields: Set<User.Field> = [])
```

### `referencedTweetsId`

Expands tweets that are quoted in this Tweet

``` swift
case referencedTweetsId
```

### `referencedTweetsAuthorId`

Expands the User object of the author of the Tweet(s) this Tweet is referencing

``` swift
case referencedTweetsAuthorId(userFields: Set<User.Field> = [])
```
