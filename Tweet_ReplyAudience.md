# Tweet.ReplyAudience

The audience that can reply to an associated Tweet

``` swift
public enum ReplyAudience: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `everyone`

Everyone on Twitter can reply to the associated Tweet

``` swift
case everyone
```

### `followers`

Only users who follow the Tweet author can reply

``` swift
case followers
```

### `mentionedUsers`

Only users mentioned in the Tweet can reply

``` swift
case mentionedUsers = "mentioned_users"
```
