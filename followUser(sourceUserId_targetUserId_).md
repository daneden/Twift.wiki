# followUser(sourceUserId:targetUserId:)

Allows a user ID to follow another user.

``` swift
public func followUser(
    sourceUserId: User.ID? = nil,
    targetUserId: User.ID
  )
```

Equivalent to `POST /2/user/:user_id/following`.

If the target user does not have public Tweets, this endpoint will send a follow request.

The request succeeds with no action when the authenticated user sends a request to a user they're already following, or if they're sending a follower request to a user that does not have public Tweets.

## Parameters

  - sourceUserId: The authenticated user ID who you would like to initiate the follow on behalf of. When set to `nil`, this method will try to use the currently-authenticated user's ID.
  - targetUserId: The user ID of the user that you would like the `sourceUserId` to follow.

## Returns

A `FollowResponse` indicating whether the source user is now following the target user, and whether the follow request is pending
