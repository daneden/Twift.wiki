# Twift.RequestFields

``` swift
struct RequestFields 
```

## Nested Type Aliases

### `T`

``` swift
typealias T = User
```

## Initializers

### `init(userFields:tweetFields:pollFields:mediaFields:placeFields:)`

``` swift
public init(userFields: Set<User.Fields>? = nil,
                tweetFields: Set<Tweet.Fields>? = nil,
                pollFields: Set<Poll.Fields>? = nil,
                mediaFields: Set<Media.Fields>? = nil,
                placeFields: Set<Place.Fields>? = nil) 
```

## Properties

### `userFields`

``` swift
public var userFields: Set<User.Fields>?
```

### `tweetFields`

``` swift
public var tweetFields: Set<Tweet.Fields>?
```

### `pollFields`

``` swift
public var pollFields: Set<Poll.Fields>?
```

### `mediaFields`

``` swift
public var mediaFields: Set<Media.Fields>?
```

### `placeFields`

``` swift
public var placeFields: Set<Place.Fields>?
```

### `queryItems`

``` swift
public var queryItems: [URLQueryItem] 
```
