# Tweet.NonPublicMetrics

Tweet engagement metrics only visible to the Tweet author/promoter

``` swift
public struct NonPublicMetrics: PrivateMetrics 
```

## Inheritance

[`PrivateMetrics`](./PrivateMetrics)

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
