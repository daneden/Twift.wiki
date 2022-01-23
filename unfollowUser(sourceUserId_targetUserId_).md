# unfollowUser(sourceUserId:targetUserId:)

Allows a user ID to unfollow another user.

``` swift
public func unfollowUser(sourceUserId: User.ID? = nil,
                           targetUserId: User.ID
  )
```

Equivalent to `DELETE /2/user/:source_user_id/following/:target_user_id`.

The request succeeds with no action when the authenticated user sends a request to a user they're not following or have already unfollowed.

## Parameters

  - sourceUserId: The authenticated user ID who you would like to initiate the unfollow on behalf of. When set to `nil`, this method will try to use the currently-authenticated user's ID.
  - targetUserId: The user ID of the user that you would like the `sourceUserId` to unfollow.

## Returns

A `FollowResponse` indicating whether the source user is now following the target user
