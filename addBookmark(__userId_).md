# addBookmark(\_:userId:)

Causes the user ID of an authenticated user identified in the path parameter to Bookmark the target Tweet

``` swift
public func addBookmark(_ tweetId: Tweet.ID, userId: User.ID)
```

Equivalent to `POST /2/users/:id/bookmarks`

## Parameters

  - tweetId: The ID of the Tweet that you would like the `userId` to Bookmark.
  - userId: The user ID who you are liking a Tweet on behalf of. It must match your own user ID or that of an authenticating user. When set to `nil`, this method will try to use the currently-authenticated user's ID.

## Returns

A response object containing a `BookmarkResponse`
