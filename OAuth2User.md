# OAuth2User

An OAuth 2.0 user authentication object

``` swift
public struct OAuth2User: Decodable 
```

## Inheritance

`Decodable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

### `init(accessToken:refreshToken:expiresIn:scope:)`

``` swift
public init(accessToken: String, refreshToken: String? = nil, expiresIn: TimeInterval = 7200, scope: Set<OAuth2Scope>) 
```

## Properties

### `clientId`

The client ID for which this OAuth token is valid

``` swift
public var clientId: String?
```

### `accessToken`

The current access token, valid until `expiresAt`

``` swift
public var accessToken: String
```

### `refreshToken`

The refresh token, used to renew authentication once the `accessToken` has expired. Only available when `scope` includes `offlineAccess`.

``` swift
public var refreshToken: String?
```

### `expiresAt`

The date at which the `accessToken` expires.

``` swift
public var expiresAt: Date
```

### `scope`

The scope of permissions for this access token.

``` swift
public var scope: Set<OAuth2Scope>
```

### `expired`

Whether or not the access token has expired (i.e. whether `expiresAt` is in the past).

``` swift
public var expired: Bool 
```
