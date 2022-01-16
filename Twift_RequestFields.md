# Twift.RequestFields

A set of fields to request values for on Twitter API objects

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

The fields to request for Users

``` swift
public var userFields: Set<User.Fields>?
```

### `tweetFields`

The fields to request for Tweets

``` swift
public var tweetFields: Set<Tweet.Fields>?
```

### `pollFields`

The fields to request for Polls

``` swift
public var pollFields: Set<Poll.Fields>?
```

### `mediaFields`

The fields to request for Media

``` swift
public var mediaFields: Set<Media.Fields>?
```

### `placeFields`

The fields to request for place information

``` swift
public var placeFields: Set<Place.Fields>?
```
