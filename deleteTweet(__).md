# deleteTweet(\_:)

Allows a user or authenticated user ID to delete a Tweet.

``` swift
public func deleteTweet(_ tweetId: Tweet.ID)
```

Equivalent to `DELETE /2/tweets/:tweet_id`

## Parameters

  - tweetId: The Tweet ID you are deleting.

## Returns

A response object representing the result of this request
