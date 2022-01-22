# Twift.AuthenticationType

The available authentication types for initializing new `Twift` client instances

``` swift
public enum AuthenticationType 
```

## Enumeration Cases

### `userAccessTokens`

OAuth 1.0a User Access Token authentication.

``` swift
case userAccessTokens(clientCredentials: OAuthCredentials,
                          userCredentials: OAuthCredentials)
```

User credentials can be obtained by calling `Twift.Authentication().requestUserCredentials()`

### `appOnly`

App-only authentication

``` swift
case appOnly(bearerToken: String)
```
