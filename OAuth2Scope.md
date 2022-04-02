# OAuth2Scope

The available access scopes for Twitter's OAuth 2.0 user authentication.

``` swift
public enum OAuth2Scope: String, CaseIterable, RawRepresentable 
```

## Inheritance

`CaseIterable`, `RawRepresentable`, `String`

## Enumeration Cases

### `tweetRead`

All the Tweets you can view, including Tweets from protected accounts.

``` swift
case tweetRead = "tweet.read"
```

### `tweetWrite`

Tweet and Retweet for you.

``` swift
case tweetWrite = "tweet.write"
```

### `tweetModerateWrite`

Hide and unhide replies to your Tweets.

``` swift
case tweetModerateWrite = "tweet.moderate.write"
```

### `usersRead`

Any account you can view, including protected accounts.

``` swift
case usersRead = "users.read"
```

### `followsRead`

People who follow you and people who you follow.

``` swift
case followsRead = "follows.read"
```

### `followsWrite`

Follow and unfollow people for you.

``` swift
case followsWrite = "follows.write"
```

### `offlineAccess`

Stay connected to your account until you revoke access.

``` swift
case offlineAccess = "offline.access"
```

### `spaceRead`

All the Spaces you can view.

``` swift
case spaceRead = "space.read"
```

### `muteRead`

Accounts you’ve muted.

``` swift
case muteRead = "mute.read"
```

### `muteWrite`

Mute and unmute accounts for you.

``` swift
case muteWrite = "mute.write"
```

### `likeRead`

Tweets you’ve liked and likes you can view.

``` swift
case likeRead = "like.read"
```

### `likeWrite`

Like and un-like Tweets for you.

``` swift
case likeWrite = "like.write"
```

### `listRead`

Lists, list members, and list followers of lists you’ve created or are a member of, including private lists.

``` swift
case listRead = "list.read"
```

### `listWrite`

Create and manage Lists for you.

``` swift
case listWrite = "list.write"
```

### `blockRead`

Accounts you’ve blocked.

``` swift
case blockRead = "block.read"
```

### `blockWrite`

Block and unblock accounts for you.

``` swift
case blockWrite = "block.write"
```

### `bookmarkRead`

Get Bookmarked Tweets from an authenticated user.

``` swift
case bookmarkRead = "bookmark.read"
```

### `bookmarkWrite`

Bookmark and remove Bookmarks from Tweets

``` swift
case bookmarkWrite = "bookmark.write"
```
