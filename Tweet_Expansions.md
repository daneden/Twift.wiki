# Tweet.Expansions

Available fields that can be expanded on Tweet objects

``` swift
public enum Expansions: String, CaseIterable, MappedKeyPath 
```

## Inheritance

`CaseIterable`, [`MappedKeyPath`](./MappedKeyPath), `String`

## Enumeration Cases

### `pollIds`

``` swift
case pollIds = "attachments.poll_ids"
```

### `mediaKeys`

``` swift
case mediaKeys = "attachments.media_keys"
```

### `authorId`

``` swift
case authorId = "author_id"
```

### `mentionedUsernames`

``` swift
case mentionedUsernames = "entities.mentions.username"
```

### `geoPlaceId`

``` swift
case geoPlaceId = "geo.place_id"
```

### `inReplyToUserId`

``` swift
case inReplyToUserId = "in_reply_to_user_id"
```

### `referencedTweetsId`

``` swift
case referencedTweetsId = "referenced_tweets.id"
```

### `referencedTweetsAuthorId`

``` swift
case referencedTweetsAuthorId = "referenced_tweets.id.author_id"
```
