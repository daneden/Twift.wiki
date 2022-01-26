# MutableTweet.Reply

An object describing how to form a reply to a Tweet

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

An array of User IDs to exclude from the replying Tweet

``` swift
public var excludeReplyUserIds: [User.ID]?
```

### `inReplyToTweetId`

The ID of the Tweet that this Tweet is replying to

``` swift
public var inReplyToTweetId: Tweet.ID
```
