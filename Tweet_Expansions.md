# Tweet.Expansions

Available fields that can be expanded on Tweet objects

``` swift
public enum Expansions: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `pollIds`

``` swift
case pollIds = "attachments.poll_ids"
```

### `mediaKeys`

``` swift
case mediaKeys = "attachments.media_keys"
```

### `author_id`

``` swift
case author_id
```

### `mentionedUsers`

``` swift
case mentionedUsers = "entities.mentions.username"
```

### `placeId`

``` swift
case placeId = "geo.place_id"
```

### `in_reply_to_user_id`

``` swift
case in_reply_to_user_id
```

### `referencedTweetIds`

``` swift
case referencedTweetIds = "referenced_tweets.id"
```

### `referencedTweetAuthorIds`

``` swift
case referencedTweetAuthorIds = "referenced_tweets.id.author_id"
```
