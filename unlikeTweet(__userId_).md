# unlikeTweet(\_:userId:)

Causes the user ID to unlike the target Tweet.

``` swift
public func unlikeTweet(_ tweetId: Tweet.ID, userId: User.ID? = nil)
```

Equivalent to `DELETE /2/users/:user_id/likes/:tweet_id`

## Parameters

  - tweetId: The ID of the Tweet that you would like the `userId` to unlike.
  - userId: The user ID who you are removing Like of a Tweet on behalf of. It must match your own user ID or that of an authenticating user. When set to `nil`, this method will try to use the currently-authenticated user's ID.

## Returns

A response object containing a `LikeResponse`
