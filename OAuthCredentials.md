# OAuthCredentials

A structure containing OAuth key and secret tokens

``` swift
public struct OAuthCredentials: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(key:secret:userId:)`

Initialise an OAuth token from a known key, secret, and optional user ID

``` swift
public init(key: String, secret: String, userId: String? = nil) 
```

## Properties

### `userId`

An optional User ID

``` swift
public var userId: User.ID?
```
