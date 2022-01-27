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

### `key`

The public OAuth key (also referred to as the OAuth application key or access token)

``` swift
public let key: String
```

### `secret`

The private OAuth secrey (also referred to as the OAuth application secret or access token secret)

``` swift
public let secret: String
```

### `userId`

An optional User ID

``` swift
public let userId: User.ID?
```
