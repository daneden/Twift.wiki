# MutableTweet.Reply

``` swift
public struct Reply: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(inReplyToTweetId:excludeReplyUserIds:)`

``` swift
public init(inReplyToTweetId: Tweet.ID, excludeReplyUserIds: [User.ID]? = nil) 
```

## Properties

### `excludeReplyUserIds`

``` swift
public var excludeReplyUserIds: [User.ID]?
```

### `inReplyToTweetId`

``` swift
public var inReplyToTweetId: Tweet.ID
```
