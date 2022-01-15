# Twift.APIRoute

``` swift
public enum APIRoute 
```

## Enumeration Cases

### `tweets`

``` swift
case tweets, me
```

### `me`

``` swift
case tweets, me
```

### `users`

``` swift
case users(_ userIds: [User.ID])
```

### `usersByUsernames`

``` swift
case usersByUsernames(_ usernames: [String])
```

### `singleUserById`

``` swift
case singleUserById(_ userId: User.ID)
```

### `singleUserByUsername`

``` swift
case singleUserByUsername(_ username: String)
```

### `following`

``` swift
case following(_ userId: User.ID)
```

### `followers`

``` swift
case followers(_ userId: User.ID)
```

### `deleteFollow`

``` swift
case deleteFollow(sourceUserId: User.ID, targetUserId: User.ID)
```

### `blocking`

``` swift
case blocking(_ userId: User.ID)
```

### `deleteBlock`

``` swift
case deleteBlock(sourceUserId: User.ID, targetUserId: User.ID)
```
