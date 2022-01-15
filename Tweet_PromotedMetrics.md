# Tweet.PromotedMetrics

Tweet engagement metrics only visible to the Tweet author/promoter

``` swift
public struct PromotedMetrics: PrivateMetrics, PublicFacingMetrics 
```

## Inheritance

[`PrivateMetrics`](./PrivateMetrics), [`PublicFacingMetrics`](./PublicFacingMetrics)

## Properties

### `impressionCount`

The number of impressions for this Tweet

``` swift
public let impressionCount: Int
```

### `urlLinkClicks`

The number of clicks on URLs contained in this Tweet

``` swift
public let urlLinkClicks: Int?
```

### `userProfileClicks`

The number of profile visits originating from this Tweet

``` swift
public let userProfileClicks: Int
```

### `likeCount`

The number of likes for this Tweet

``` swift
public let likeCount: Int
```

### `replyCount`

The number of replies for this Tweet

``` swift
public let replyCount: Int
```

### `retweetCount`

The number of Retweets for this Tweet

``` swift
public let retweetCount: Int
```
